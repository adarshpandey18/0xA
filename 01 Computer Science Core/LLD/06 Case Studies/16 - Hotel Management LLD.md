**Level:** Medium · **Main idea:** date overlap + status rules

## **1. Requirements**

- Search free rooms by type and dates.
- Book, cancel, check in, check out.
- No double booking for the same night.

**Ask first:** Is check-out day free for the next guest? (Yes here.) Book a room type or an exact room? (Exact room here.)

## **2. Key Idea: Date Overlap**

Two stays overlap if:

`startA < endB AND startB < endA`

The check-out date is not counted as a night. So 1–3 Jan and 3–5 Jan do **not** overlap.

## **3. Classes**

```mermaid
classDiagram
    Hotel "1" *-- "*" Room
    Hotel "1" *-- "*" Booking
    Booking --> Room
    Booking --> Stay
    Booking --> BookingStatus
    class Stay {
        +LocalDate from
        +LocalDate to
        +overlaps(Stay other) boolean
        +nights() long
    }
    class BookingStatus {
        <<enumeration>>
        CONFIRMED
        CHECKED_IN
        CHECKED_OUT
        CANCELLED
    }
```

## **4. Implementation**

```java
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.*;

enum RoomType { SINGLE, DOUBLE }
record Room(int number, RoomType type, long pricePerNight) {}

record Stay(LocalDate from, LocalDate to) { // "to" = check-out day
    Stay { if (!from.isBefore(to)) throw new IllegalArgumentException("Check-out must be after check-in"); }
    boolean overlaps(Stay o) { return from.isBefore(o.to) && o.from.isBefore(to); }
    long nights() { return ChronoUnit.DAYS.between(from, to); }
}

enum BookingStatus {
    CONFIRMED, CHECKED_IN, CHECKED_OUT, CANCELLED;
    boolean canMoveTo(BookingStatus next) {
        return switch (this) {
            case CONFIRMED -> next == CHECKED_IN || next == CANCELLED;
            case CHECKED_IN -> next == CHECKED_OUT;
            default -> false;
        };
    }
}

class Booking {
    final int id; final String guest; final Room room; final Stay stay;
    private BookingStatus status = BookingStatus.CONFIRMED;
    Booking(int id, String guest, Room room, Stay stay) {
        this.id = id; this.guest = guest; this.room = room; this.stay = stay;
    }
    void moveTo(BookingStatus next) {
        if (!status.canMoveTo(next)) throw new IllegalStateException(status + " -> " + next + " not allowed");
        status = next;
    }
    boolean blocks(Room r, Stay s) {
        return status != BookingStatus.CANCELLED && status != BookingStatus.CHECKED_OUT
                && room.equals(r) && stay.overlaps(s);
    }
    long bill() { return room.pricePerNight() * stay.nights(); }
}

class Hotel {
    private final List<Room> rooms;
    private final Map<Integer, Booking> bookings = new LinkedHashMap<>();
    private int nextId = 1;
    Hotel(List<Room> rooms) { this.rooms = List.copyOf(rooms); }

    synchronized List<Room> search(RoomType type, Stay stay) {
        return rooms.stream().filter(r -> r.type() == type && isFree(r, stay)).toList();
    }
    synchronized Booking book(String guest, int roomNumber, Stay stay) {
        Room room = rooms.stream().filter(r -> r.number() == roomNumber).findFirst()
                .orElseThrow(() -> new IllegalArgumentException("No such room"));
        if (!isFree(room, stay)) throw new IllegalStateException("Room " + roomNumber + " is not free");
        Booking b = new Booking(nextId++, guest, room, stay); // check + save under one lock
        bookings.put(b.id, b);
        return b;
    }
    synchronized void change(int bookingId, BookingStatus next) {
        Booking b = bookings.get(bookingId);
        if (b == null) throw new IllegalArgumentException("No such booking");
        b.moveTo(next);
    }
    private boolean isFree(Room r, Stay s) { return bookings.values().stream().noneMatch(b -> b.blocks(r, s)); }
}

public class Main {
    static Stay jan(int from, int to) { return new Stay(LocalDate.of(2027, 1, from), LocalDate.of(2027, 1, to)); }

    public static void main(String[] args) {
        Hotel hotel = new Hotel(List.of(new Room(101, RoomType.SINGLE, 2000), new Room(201, RoomType.DOUBLE, 3500)));
        Booking a = hotel.book("Asha", 101, jan(1, 3));
        System.out.println("Bill: " + a.bill());
        System.out.println("Next guest, 3-5 Jan: " + hotel.book("Ravi", 101, jan(3, 5)).id);
        try { hotel.book("Meera", 101, jan(2, 4)); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
        hotel.change(a.id, BookingStatus.CANCELLED);
        System.out.println("Free 1-3 Jan: " + hotel.search(RoomType.SINGLE, jan(1, 3)).size());
        try { hotel.change(a.id, BookingStatus.CHECKED_IN); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
    }
}
```

**Output**

```text
Bill: 4000
Next guest, 3-5 Jan: 2
Room 101 is not free
Free 1-3 Jan: 1
CANCELLED -> CHECKED_IN not allowed
```

## **5. Follow-up Questions**

- **Many servers?** Lock the room row in the database, then check overlap and insert. PostgreSQL can also refuse overlaps by itself with an exclusion constraint.
- **Weekend price?** `PricingStrategy` that adds the price of each night.
- **Food, laundry bill?** Save extra charges in the booking and add them at check-out.
- **Cancel fee?** `CancellationPolicy` interface.
- **Library or car rental problem?** Same date-overlap idea.
