**Definition:** Memento is a behavioural pattern that **saves an object's state** so it can be restored later, without showing its private data.

- **Originator:** the object with state (`Game`)
- **Memento:** the saved copy (immutable)
- **Caretaker:** keeps the saved copies (`SaveSlots`)

```mermaid
classDiagram
    class Game {
        -int level
        -int score
        +save() Save
        +restore(Save s) void
    }
    class Save {
        -int level
        -int score
    }
    class SaveSlots {
        -Deque~Save~ saves
    }
    Game ..> Save : creates
    SaveSlots o-- Save
```

## **Implementation**

```java
import java.util.*;

class Game {
    private int level = 1, score = 0;

    // Fields are private to Game, so others can hold a Save but not read it
    static final class Save {
        private final int level, score;
        private Save(int level, int score) { this.level = level; this.score = score; }
    }

    void play(int points) { score += points; level++; }
    Save save() { return new Save(level, score); }
    void restore(Save s) { level = s.level; score = s.score; }
    @Override public String toString() { return "Level " + level + ", score " + score; }
}

class SaveSlots {
    private final Deque<Game.Save> saves = new ArrayDeque<>();
    void push(Game.Save s) { saves.push(s); }
    Game.Save pop() { return saves.pop(); }
}

public class Main {
    public static void main(String[] args) {
        Game game = new Game();
        SaveSlots slots = new SaveSlots();
        game.play(100);
        slots.push(game.save());
        game.play(-80);
        System.out.println("Now:      " + game);
        game.restore(slots.pop());
        System.out.println("Restored: " + game);
    }
}
```

**Output**

```text
Now:      Level 3, score 20
Restored: Level 2, score 100
```

## **Memento vs Command for Undo**

- **Command:** stores how to reverse the action. Uses less memory.
- **Memento:** stores the full state. Simple, but uses more memory.

## **Real-World Examples**

- Game saves, editor history, database savepoints (similar idea)

**Remember:** Snapshot and restore → Memento.
