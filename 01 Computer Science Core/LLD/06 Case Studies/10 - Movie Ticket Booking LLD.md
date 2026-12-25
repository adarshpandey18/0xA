**Level:** Hard · **Very common in interviews** · **Main idea:** seat hold with time limit

## **1. Requirements**

- User sees a show, picks seats, pays.
- Two users must **never** get the same seat.
- Seats are held for some minutes during payment. If payment fails or time ends, they become free.

## **2. Seat States**

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD : select seats
    HELD --> BOOKED : payment ok in time
    HELD --> AVAILABLE : payment failed / time over
```

## **3. Classes**

```mermaid
classDiagram
    Movie "1" <-- "*" Show
    Show "1" *-- "*" Seat
    BookingService --> Show
    BookingService o-- PaymentGateway
    BookingService ..> Hold : creates
    class Show {
        +hold(List~String~ seats, String user) Hold
        +confirm(Hold h) void
        +release(Hold h) void
    }
    class PaymentGateway {
        <<interface>>
        +charge(String user, long amount) boolean
    }
```

## **4. Hard Parts**

- **All or nothing:** if one seat of three is taken, hold none.
- **Lock per show**, not for the whole app. Users of other shows don't wait.
- **Never call payment while holding the lock.** Payment is slow.
- **Hold time ends during payment:** money taken but seats gone → refund.

## **5. Implementation**

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.LongSupplier;

record Hold(String id, String user, List<String> seats, long expiresAt) {}
class SeatUnavailableException extends RuntimeException {
    SeatUnavailableException(String seat) { super("Seat " + seat + " is not available"); }
}

class Show {
    private static final long HOLD_MILLIS = 5 * 60 * 1000;
    private static class Seat { boolean booked; Hold hold; }

    private final Map<String, Seat> seats = new TreeMap<>();
    private final LongSupplier clock;
    final long price;

    Show(List<String> seatNumbers, long price, LongSupplier clock) {
        seatNumbers.forEach(n -> seats.put(n, new Seat()));
        this.price = price; this.clock = clock;
    }

    synchronized Hold hold(List<String> wanted, String user) {
        Set<String> unique = new LinkedHashSet<>(wanted);
        if (unique.isEmpty()) throw new IllegalArgumentException("Pick a seat");
        for (String n : unique) {                                  // 1. check all
            Seat s = seats.get(n);
            if (s == null || !isFree(s)) throw new SeatUnavailableException(n);
        }
        Hold hold = new Hold(UUID.randomUUID().toString(), user, List.copyOf(unique), clock.getAsLong() + HOLD_MILLIS);
        unique.forEach(n -> seats.get(n).hold = hold);             // 2. then hold all
        return hold;
    }

    synchronized boolean confirm(Hold hold) {
        if (clock.getAsLong() >= hold.expiresAt()) return false;
        for (String n : hold.seats()) if (seats.get(n).hold != hold) return false;
        for (String n : hold.seats()) { seats.get(n).booked = true; seats.get(n).hold = null; }
        return true;
    }

    synchronized void release(Hold hold) {
        for (String n : hold.seats()) if (seats.get(n).hold == hold) seats.get(n).hold = null;
    }

    private boolean isFree(Seat s) { // an old hold counts as free
        return !s.booked && (s.hold == null || clock.getAsLong() >= s.hold.expiresAt());
    }
}

interface PaymentGateway { boolean charge(String user, long amount); void refund(String user, long amount); }

class BookingService {
    private final PaymentGateway payment;
    BookingService(PaymentGateway payment) { this.payment = payment; }

    String book(Show show, List<String> seats, String user) {
        Hold hold = show.hold(seats, user);
        long amount = show.price * hold.seats().size();
        if (!payment.charge(user, amount)) { // no lock held here
            show.release(hold);
            return "PAYMENT_FAILED";
        }
        if (!show.confirm(hold)) {
            payment.refund(user, amount);
            return "EXPIRED_REFUNDED";
        }
        return "BOOKED " + hold.seats();
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        long[] now = {0};
        PaymentGateway gateway = new PaymentGateway() {
            public boolean charge(String user, long amount) {
                if (user.equals("slow")) now[0] += 10 * 60 * 1000; // takes 10 minutes
                return !user.equals("poor");
            }
            public void refund(String user, long amount) { System.out.println("Refund " + amount + " to " + user); }
        };
        BookingService service = new BookingService(gateway);
        Show show = new Show(List.of("A1", "A2", "A3"), 200, () -> now[0]);

        System.out.println(service.book(show, List.of("A1"), "poor"));
        System.out.println(service.book(show, List.of("A1"), "slow"));
        System.out.println(service.book(show, List.of("A1", "A2"), "asha"));
        try { service.book(show, List.of("A3", "A2"), "ravi"); }
        catch (SeatUnavailableException e) { System.out.println(e.getMessage()); }

        // 100 users try the last seat together
        ExecutorService pool = Executors.newFixedThreadPool(20);
        List<Future<String>> results = new ArrayList<>();
        for (int i = 0; i < 100; i++) {
            String user = "u" + i;
            results.add(pool.submit(() -> service.book(show, List.of("A3"), user)));
        }
        int won = 0;
        for (Future<String> r : results) {
            try { r.get(); won++; } catch (ExecutionException e) { /* seat was taken */ }
        }
        pool.shutdown();
        System.out.println("Winners for A3: " + won);
    }
}
```

**Output**

```text
PAYMENT_FAILED
Refund 200 to slow
EXPIRED_REFUNDED
BOOKED [A1, A2]
Seat A2 is not available
Winners for A3: 1
```

## **6. Follow-up Questions**

- **Many servers?** `synchronized` is not enough. Use a unique key `(show_id, seat_id)`, or a row lock, or a Redis key with expiry for the hold. The database stays the final truth. See [[05 - Concurrency in the Database]].
- **User clicks Pay twice?** Use an idempotency key ([[05 - Resilience Patterns]]).
- **Seat prices differ?** `PricingStrategy` by seat type, day, or demand.
- **Tell users when a sold-out show has free seats?** [[Observer Design Pattern]].
