**Level:** Medium · **Real-world problem** · **Main idea:** Adapter + Strategy + registry + parallel calls

## **1. Requirements**

- Get prices from many carriers for one parcel.
- Pick the best by a rule: cheapest or fastest.
- Create a label with the chosen carrier.
- A slow or broken carrier must not break the result.

## **2. Design**

```mermaid
classDiagram
    ShippingService --> CarrierRegistry
    ShippingService o-- SelectionRule
    CarrierRegistry o-- Carrier
    Carrier <|.. AlphaAdapter
    Carrier <|.. BetaAdapter
    AlphaAdapter --> AlphaApi : kg to lb
    BetaAdapter --> BetaApi : maps codes
    SelectionRule <|.. Cheapest
    SelectionRule <|.. FastestWithin
    class Carrier {
        <<interface>>
        +code() String
        +quote(Parcel p) Quote
        +createLabel(Parcel p) Label
    }
```

|Pattern|Where|Why|
|---|---|---|
|[[Adapter Design Pattern]]|`AlphaAdapter`|Each carrier API is different|
|[[Strategy Design Pattern]]|`SelectionRule`|Rule changes per customer|
|Registry (map of type → object)|`CarrierRegistry`|New carrier without `if-else`|
|[[Facade Design Pattern]]|`ShippingService`|One easy entry|

## **3. Implementation**

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.Function;
import java.util.stream.Collectors;

record Parcel(String orderId, double weightKg, String pin) {}
record Quote(String carrier, long paise, int days) {}
record Label(String carrier, String trackingNo) {}
class CarrierException extends RuntimeException {
    CarrierException(String m) { super(m); }
}

interface Carrier {
    String code();
    Quote quote(Parcel p);
    Label createLabel(Parcel p);
}

// --- Carrier APIs: different shapes, not under our control ---
class AlphaApi {
    double rateInRupees(double pounds) { return 40 + pounds * 10; }
    String book(String ref) { return "ALP" + ref; }
}
class BetaApi {
    Map<String, Object> call(String action, String ref) {
        return Map.of("status", "00", "amountPaise", 9500, "eta", 1, "awb", "BT-" + ref);
    }
}

// --- Adapters: carrier shape → our shape ---
class AlphaAdapter implements Carrier {
    private static final double LB_PER_KG = 2.20462;
    private final AlphaApi api = new AlphaApi();
    public String code() { return "ALPHA"; }
    public Quote quote(Parcel p) {
        return new Quote(code(), Math.round(api.rateInRupees(p.weightKg() * LB_PER_KG) * 100), 4);
    }
    public Label createLabel(Parcel p) { return new Label(code(), api.book(p.orderId())); }
}
class BetaAdapter implements Carrier {
    private final BetaApi api = new BetaApi();
    public String code() { return "BETA"; }
    public Quote quote(Parcel p) {
        var r = ok(api.call("RATE", p.orderId()));
        return new Quote(code(), ((Integer) r.get("amountPaise")).longValue(), (Integer) r.get("eta"));
    }
    public Label createLabel(Parcel p) {
        return new Label(code(), (String) ok(api.call("SHIP", p.orderId())).get("awb"));
    }
    private Map<String, Object> ok(Map<String, Object> r) {
        if (!"00".equals(r.get("status"))) throw new CarrierException("BETA error " + r.get("status"));
        return r;
    }
}
class BrokenCarrier implements Carrier {
    public String code() { return "GAMMA"; }
    public Quote quote(Parcel p) { throw new CarrierException("GAMMA is down"); }
    public Label createLabel(Parcel p) { throw new CarrierException("GAMMA is down"); }
}

class CarrierRegistry {
    private final Map<String, Carrier> byCode;
    CarrierRegistry(List<Carrier> carriers) {
        byCode = carriers.stream().collect(Collectors.toMap(Carrier::code, Function.identity(), (a, b) -> {
            throw new IllegalStateException("Same code twice: " + a.code());
        }, LinkedHashMap::new));
    }
    Collection<Carrier> all() { return byCode.values(); }
    Carrier get(String code) {
        return Optional.ofNullable(byCode.get(code)).orElseThrow(() -> new IllegalArgumentException("Unknown carrier " + code));
    }
}

interface SelectionRule { Optional<Quote> choose(List<Quote> quotes); }
class Cheapest implements SelectionRule {
    public Optional<Quote> choose(List<Quote> q) { return q.stream().min(Comparator.comparingLong(Quote::paise)); }
}
class FastestWithin implements SelectionRule {
    private final long maxPaise;
    FastestWithin(long maxPaise) { this.maxPaise = maxPaise; }
    public Optional<Quote> choose(List<Quote> q) {
        return q.stream().filter(x -> x.paise() <= maxPaise)
                .min(Comparator.comparingInt(Quote::days).thenComparingLong(Quote::paise));
    }
}

class ShippingService {
    private final CarrierRegistry registry;
    private final Executor pool;
    ShippingService(CarrierRegistry registry, Executor pool) { this.registry = registry; this.pool = pool; }

    List<Quote> quotes(Parcel p) {
        List<CompletableFuture<Optional<Quote>>> calls = registry.all().stream()
                .map(c -> CompletableFuture.supplyAsync(() -> Optional.of(c.quote(p)), pool)
                        .orTimeout(2, TimeUnit.SECONDS)
                        .exceptionally(e -> Optional.empty())) // real code: log it
                .toList();
        return calls.stream().map(CompletableFuture::join).flatMap(Optional::stream).toList();
    }
    Label ship(Parcel p, SelectionRule rule) {
        Quote best = rule.choose(quotes(p)).orElseThrow(() -> new CarrierException("No carrier available"));
        return registry.get(best.carrier()).createLabel(p);
    }
}

public class Main {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(4);
        try {
            CarrierRegistry registry = new CarrierRegistry(List.of(new AlphaAdapter(), new BetaAdapter(), new BrokenCarrier()));
            ShippingService service = new ShippingService(registry, pool);
            Parcel parcel = new Parcel("1001", 2.0, "400001");
            service.quotes(parcel).forEach(System.out::println);
            System.out.println(service.ship(parcel, new Cheapest()));
            System.out.println(service.ship(parcel, new FastestWithin(10000)));
        } finally { pool.shutdown(); }
    }
}
```

**Output**

```text
Quote[carrier=ALPHA, paise=8409, days=4]
Quote[carrier=BETA, paise=9500, days=1]
Label[carrier=ALPHA, trackingNo=ALP1001]
Label[carrier=BETA, trackingNo=BT-1001]
```

## **4. Follow-up Questions**

- **Label call times out?** The label may exist. Retry with the same order id as idempotency key, or check first. A blind retry can buy two labels.
- **A carrier is down for an hour?** Circuit breaker per carrier ([[05 - Resilience Patterns]]).
- **Prices change slowly?** Cache quotes for a short time ([[Proxy Design Pattern]]).
- **How to test?** Contract tests per adapter with saved carrier replies. Use a fake `Carrier` for the service.
- **Each carrier needs special steps?** [[Template Method Design Pattern]] for the common flow (validate → map → call → parse).
