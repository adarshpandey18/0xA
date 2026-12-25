**Level:** Easy · **Main idea:** turn queue + jumps in a map

## **1. Requirements**

- Board of 100 cells, many players.
- Snake moves down, ladder moves up.
- First to reach 100 exactly wins. If a roll goes past 100, stay.

## **2. Classes**

```mermaid
classDiagram
    Game *-- Board
    Game o-- Dice
    Game o-- "2..*" Player
    class Board {
        -int size
        -Map~Integer, Integer~ jumps
        +next(int from, int roll) int
    }
    class Dice {
        <<interface>>
        +roll() int
    }
    Dice <|.. RandomDice
```

- A snake and a ladder are both a **jump** from one cell to another. So one `Map<Integer, Integer>` is enough.
- `Dice` is an interface, so tests can use fixed numbers.

## **3. Implementation**

```java
import java.util.*;
import java.util.concurrent.ThreadLocalRandom;

interface Dice { int roll(); }

class RandomDice implements Dice {
    public int roll() { return ThreadLocalRandom.current().nextInt(1, 7); }
}

class Board {
    private final int size;
    private final Map<Integer, Integer> jumps = new HashMap<>();
    Board(int size) { this.size = size; }

    void addSnake(int head, int tail) {
        if (tail >= head) throw new IllegalArgumentException("Snake must go down");
        addJump(head, tail);
    }
    void addLadder(int bottom, int top) {
        if (top <= bottom) throw new IllegalArgumentException("Ladder must go up");
        addJump(bottom, top);
    }
    private void addJump(int from, int to) {
        if (from <= 0 || to <= 0 || from >= size || to > size) throw new IllegalArgumentException("Bad cell");
        if (jumps.putIfAbsent(from, to) != null) throw new IllegalArgumentException("Cell already used");
    }
    int next(int from, int roll) {
        int to = from + roll;
        if (to > size) return from;
        return jumps.getOrDefault(to, to);
    }
    boolean isLast(int cell) { return cell == size; }
}

class Player {
    final String name;
    int position = 0;
    Player(String name) { this.name = name; }
}

class Game {
    private final Board board;
    private final Dice dice;
    private final Queue<Player> turns = new ArrayDeque<>();

    Game(Board board, Dice dice, List<Player> players) {
        this.board = board; this.dice = dice; turns.addAll(players);
    }
    Player play() {
        while (true) {
            Player p = turns.remove();
            int roll = dice.roll();
            int before = p.position;
            p.position = board.next(before, roll);
            System.out.printf("%s rolled %d: %d -> %d%n", p.name, roll, before, p.position);
            if (board.isLast(p.position)) return p;
            turns.add(p);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Board board = new Board(20);
        board.addLadder(3, 15);
        board.addSnake(18, 5);
        Iterator<Integer> fixed = List.of(3, 6, 3, 3, 6, 6, 6, 6, 3).iterator();
        Game game = new Game(board, fixed::next, List.of(new Player("Asha"), new Player("Ravi")));
        System.out.println("Winner: " + game.play().name);
    }
}
```

**Output**

```text
Asha rolled 3: 0 -> 15
Ravi rolled 6: 0 -> 6
Asha rolled 3: 15 -> 5
Ravi rolled 3: 6 -> 9
Asha rolled 6: 5 -> 11
Ravi rolled 6: 9 -> 15
Asha rolled 6: 11 -> 17
Ravi rolled 6: 15 -> 15
Asha rolled 3: 17 -> 20
Winner: Asha
```

## **4. Follow-up Questions**

- **Two dice?** New `Dice` class that adds two rolls. No other change.
- **Extra turn on 6?** Put it in a `TurnRule` interface.
- **Snake end is a ladder start?** Decide first: one jump only (this code), or keep jumping. If you keep jumping, check for loops.
