**Level:** Hard · **Main idea:** direction rule + dispatcher Strategy

## **1. Requirements**

- Many elevators, many floors.
- Outside call: floor + direction. Inside call: target floor.
- Don't serve calls in arrival order; that wastes movement.

## **2. Movement Rule (LOOK)**

Keep going in one direction while there are stops ahead. Then turn around. It is like a bus: finish one side, then come back.

## **3. Classes**

|Class|Job|
|---|---|
|`Elevator`|Own position, direction, stops; `step()` moves one floor|
|`Dispatcher`|Picks an elevator for an outside call|
|`ElevatorSystem`|Takes calls and moves time forward|

```mermaid
classDiagram
    ElevatorSystem *-- "1..*" Elevator
    ElevatorSystem o-- Dispatcher
    Dispatcher <|.. NearestDispatcher
    class Elevator {
        -int floor
        -Direction direction
        -TreeSet~Integer~ stops
        +addStop(int floor) void
        +step() void
    }
    class Dispatcher {
        <<interface>>
        +choose(List~Elevator~ all, int floor, Direction d) Elevator
    }
```

## **4. Implementation**

```java
import java.util.*;

enum Direction { UP, DOWN, IDLE }

class Elevator {
    final int id;
    private int floor;
    private Direction direction = Direction.IDLE;
    private final TreeSet<Integer> stops = new TreeSet<>();
    Elevator(int id, int floor) { this.id = id; this.floor = floor; }

    int floor() { return floor; }
    Direction direction() { return direction; }
    boolean busy() { return !stops.isEmpty(); }

    synchronized void addStop(int target) {
        stops.add(target);
        if (direction == Direction.IDLE && target != floor)
            direction = target > floor ? Direction.UP : Direction.DOWN;
    }

    /** One unit of time: open the door here, or move one floor. */
    synchronized void step() {
        if (stops.remove(floor)) {
            System.out.println("  E" + id + " opens at " + floor);
            updateDirection();
            return;
        }
        updateDirection();
        if (direction == Direction.UP) floor++;
        else if (direction == Direction.DOWN) floor--;
    }

    private void updateDirection() { // LOOK rule
        boolean above = stops.higher(floor) != null, below = stops.lower(floor) != null;
        if (!above && !below) direction = Direction.IDLE;
        else if (direction == Direction.DOWN) direction = below ? Direction.DOWN : Direction.UP;
        else direction = above ? Direction.UP : Direction.DOWN;
    }
}

interface Dispatcher { Elevator choose(List<Elevator> all, int floor, Direction wanted); }

class NearestDispatcher implements Dispatcher {
    public Elevator choose(List<Elevator> all, int floor, Direction wanted) {
        return all.stream().min(Comparator.comparingInt(e -> cost(e, floor, wanted))).orElseThrow();
    }
    private int cost(Elevator e, int floor, Direction wanted) {
        int distance = Math.abs(e.floor() - floor);
        boolean onTheWay = e.direction() == wanted
                && (wanted == Direction.UP ? floor >= e.floor() : floor <= e.floor());
        if (e.direction() == Direction.IDLE || onTheWay) return distance;
        return distance + 1000; // busy going another way: last choice
    }
}

class ElevatorSystem {
    private final List<Elevator> elevators;
    private final Dispatcher dispatcher;
    ElevatorSystem(List<Elevator> elevators, Dispatcher dispatcher) {
        this.elevators = elevators; this.dispatcher = dispatcher;
    }
    Elevator callFrom(int floor, Direction wanted) {
        Elevator e = dispatcher.choose(elevators, floor, wanted);
        e.addStop(floor);
        System.out.println("Call at " + floor + " " + wanted + " -> E" + e.id);
        return e;
    }
    void runUntilIdle() { while (elevators.stream().anyMatch(Elevator::busy)) elevators.forEach(Elevator::step); }
}

public class Main {
    public static void main(String[] args) {
        ElevatorSystem system = new ElevatorSystem(
                List.of(new Elevator(1, 0), new Elevator(2, 10)), new NearestDispatcher());
        Elevator first = system.callFrom(3, Direction.UP);
        system.callFrom(8, Direction.DOWN);
        first.addStop(7);  // inside button
        first.addStop(5);  // served before 7, on the way
        system.runUntilIdle();
    }
}
```

**Output**

```text
Call at 3 UP -> E1
Call at 8 DOWN -> E2
  E2 opens at 8
  E1 opens at 3
  E1 opens at 5
  E1 opens at 7
```

## **5. Limits of This Version (say this in the interview)**

- Outside calls are saved without their direction after dispatch. So an elevator may stop on its way in the wrong direction. Fix: keep two sets, up-stops and down-stops.
- It uses time steps, not real threads.

## **6. Follow-up Questions**

- **Too much weight?** Add an `OVERLOADED` state: the door stays open.
- **Broken elevator?** Add a `MAINTENANCE` state; the dispatcher skips it and gives its outside calls to others.
- **Rush hour?** New `Dispatcher`: send idle elevators to the ground floor.
- **Door open, moving, idle?** Use [[State Design Pattern]].
