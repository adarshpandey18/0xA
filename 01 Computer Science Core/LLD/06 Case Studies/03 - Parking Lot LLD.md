**Level:** Medium · **Very common in interviews** · **Main idea:** Strategy + safe spot assignment

## **1. Requirements**

- Many floors; spots for bike, car and truck.
- Give a ticket at entry. Free the spot and charge at exit.
- Many gates work at the same time.

**Ask first:** Can a bike use a car spot? How is the fee calculated? Is there online payment?
**Taken here:** a vehicle may use a bigger spot; fee is per started hour.

## **2. Classes**

|Class|Job|
|---|---|
|`ParkingLot`|Entry and exit flow|
|`ParkingSpot`|Size, id, floor|
|`SpotFinder`|How to choose a spot (Strategy)|
|`FeeRule`|How to charge (Strategy)|
|`Ticket`|Vehicle, spot, entry time|

```mermaid
classDiagram
    ParkingLot *-- ParkingSpot
    ParkingLot o-- SpotFinder
    ParkingLot o-- FeeRule
    ParkingLot ..> Ticket : creates
    Ticket --> ParkingSpot
    Ticket --> Vehicle
    class ParkingLot {
        +enter(Vehicle v) Ticket
        +exit(String ticketId) long
    }
    class SpotFinder {
        <<interface>>
        +order(List~ParkingSpot~ spots, Size need) List~ParkingSpot~
    }
    class FeeRule {
        <<interface>>
        +fee(Size size, Duration time) long
    }
    SpotFinder <|.. SmallestFit
    FeeRule <|.. HourlyFee
```

## **3. Hard Part: Two Cars, One Spot**

Each spot has an atomic `tryTake()`. Only one thread can change it from free to taken. The other tries the next spot.

## **4. Implementation**

```java
import java.time.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;

enum Size { BIKE, CAR, TRUCK } // small to big
record Vehicle(String number, Size size) {}
record Ticket(String id, Vehicle vehicle, ParkingSpot spot, Instant entry) {}

class ParkingSpot {
    final String id; final int floor; final Size size;
    private final AtomicBoolean taken = new AtomicBoolean();
    ParkingSpot(String id, int floor, Size size) { this.id = id; this.floor = floor; this.size = size; }
    boolean fits(Size need) { return size.ordinal() >= need.ordinal(); }
    boolean tryTake() { return taken.compareAndSet(false, true); }
    void free() { taken.set(false); }
}

interface SpotFinder { List<ParkingSpot> order(List<ParkingSpot> spots, Size need); }
class SmallestFit implements SpotFinder { // smallest spot first, then lowest floor
    public List<ParkingSpot> order(List<ParkingSpot> spots, Size need) {
        return spots.stream().filter(s -> s.fits(need))
                .sorted(Comparator.comparing((ParkingSpot s) -> s.size).thenComparing(s -> s.floor)).toList();
    }
}

interface FeeRule { long fee(Size size, Duration time); }
class HourlyFee implements FeeRule {
    private final Map<Size, Long> rate = Map.of(Size.BIKE, 20L, Size.CAR, 50L, Size.TRUCK, 100L);
    public long fee(Size size, Duration time) {
        long hours = Math.max(1, (time.toSeconds() + 3599) / 3600); // round up
        return hours * rate.get(size);
    }
}

class ParkingLot {
    private final List<ParkingSpot> spots;
    private final SpotFinder finder;
    private final FeeRule feeRule;
    private final Clock clock;
    private final Map<String, Ticket> active = new ConcurrentHashMap<>();
    private final Set<String> inside = ConcurrentHashMap.newKeySet();

    ParkingLot(List<ParkingSpot> spots, SpotFinder finder, FeeRule feeRule, Clock clock) {
        this.spots = List.copyOf(spots); this.finder = finder; this.feeRule = feeRule; this.clock = clock;
    }

    Optional<Ticket> enter(Vehicle v) {
        if (!inside.add(v.number())) throw new IllegalStateException("Vehicle already inside");
        for (ParkingSpot s : finder.order(spots, v.size())) {
            if (s.tryTake()) { // atomic: one winner only
                Ticket t = new Ticket(UUID.randomUUID().toString(), v, s, clock.instant());
                active.put(t.id(), t);
                return Optional.of(t);
            }
        }
        inside.remove(v.number());
        return Optional.empty(); // full
    }

    long exit(String ticketId) {
        Ticket t = active.remove(ticketId); // atomic: a ticket works once
        if (t == null) throw new IllegalArgumentException("Invalid ticket");
        long fee = feeRule.fee(t.vehicle().size(), Duration.between(t.entry(), clock.instant()));
        inside.remove(t.vehicle().number());
        t.spot().free();
        return fee;
    }
}

class TestClock extends Clock {
    private Instant now = Instant.parse("2026-01-01T10:00:00Z");
    void add(Duration d) { now = now.plus(d); }
    public Instant instant() { return now; }
    public ZoneId getZone() { return ZoneOffset.UTC; }
    public Clock withZone(ZoneId z) { return this; }
}

public class Main {
    public static void main(String[] args) throws Exception {
        List<ParkingSpot> spots = List.of(new ParkingSpot("B1", 0, Size.BIKE),
                new ParkingSpot("C1", 0, Size.CAR), new ParkingSpot("C2", 1, Size.CAR));
        TestClock clock = new TestClock();
        ParkingLot lot = new ParkingLot(spots, new SmallestFit(), new HourlyFee(), clock);

        Ticket car = lot.enter(new Vehicle("MH01", Size.CAR)).orElseThrow();
        System.out.println("Car got " + car.spot().id);
        System.out.println("Truck fits? " + lot.enter(new Vehicle("MH02", Size.TRUCK)).isPresent());
        clock.add(Duration.ofMinutes(130));
        System.out.println("Fee for 2h10m: " + lot.exit(car.id()));

        // 50 cars come together for 2 car spots
        ExecutorService pool = Executors.newFixedThreadPool(10);
        List<Future<Boolean>> results = new ArrayList<>();
        for (int i = 0; i < 50; i++) {
            Vehicle v = new Vehicle("CAR" + i, Size.CAR);
            results.add(pool.submit(() -> lot.enter(v).isPresent()));
        }
        int parked = 0;
        for (Future<Boolean> r : results) if (r.get()) parked++;
        pool.shutdown();
        System.out.println("Parked: " + parked);
    }
}
```

**Output**

```text
Car got C1
Truck fits? false
Fee for 2h10m: 150
Parked: 2
```

## **5. Follow-up Questions**

- **Payment fails at exit?** Take payment first, then free the spot. Add ticket states: `ACTIVE → PAID → CLOSED`.
- **Very big lot, search is slow?** Keep a queue of free spots per size.
- **Show free spots on a screen?** Use [[Observer Design Pattern]].
- **Many servers?** Keep spots in a database with an atomic update. See [[05 - Concurrency in the Database]].
- **EV charging spots?** Add a spot feature (set of features), not a subclass for each mix.
