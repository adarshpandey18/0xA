**Level:** Easy · **Main idea:** clean classes + fast win check

## **1. Requirements**

- N × N board, 2 players, turn by turn.
- Win = full row, column or diagonal.
- Detect a draw. Reject wrong moves.

## **2. Classes**

|Class|Job|
|---|---|
|`Board`|Keeps cells, checks moves, finds the winner|
|`Player`|Name and symbol|
|`Game`|Turns and game status|

```mermaid
classDiagram
    Game *-- Board
    Game o-- "2" Player
    Game --> Status
    class Game {
        +play(int row, int col) Status
    }
    class Board {
        +place(int row, int col, char symbol) boolean
        +isFull() boolean
    }
    class Status {
        <<enumeration>>
        IN_PROGRESS
        WIN
        DRAW
    }
```

## **3. Key Idea: O(1) Win Check**

Don't scan the board after each move. Keep a count per row, column and diagonal for each player. If a count reaches N, that player wins.

## **4. Implementation**

```java
import java.util.*;

record Player(String name, char symbol) {}
enum Status { IN_PROGRESS, WIN, DRAW }

class Board {
    private final int n;
    private final char[][] cells;
    private int filled;
    private final Map<Character, int[]> rows = new HashMap<>(), cols = new HashMap<>(), diags = new HashMap<>();

    Board(int n) { this.n = n; this.cells = new char[n][n]; }

    /** Returns true if this move wins. */
    boolean place(int r, int c, char s) {
        if (r < 0 || c < 0 || r >= n || c >= n) throw new IllegalArgumentException("Outside the board");
        if (cells[r][c] != 0) throw new IllegalArgumentException("Cell is taken");
        cells[r][c] = s;
        filled++;
        int[] row = rows.computeIfAbsent(s, k -> new int[n]);
        int[] col = cols.computeIfAbsent(s, k -> new int[n]);
        int[] diag = diags.computeIfAbsent(s, k -> new int[2]);
        row[r]++;
        col[c]++;
        if (r == c) diag[0]++;
        if (r + c == n - 1) diag[1]++;
        return row[r] == n || col[c] == n || diag[0] == n || diag[1] == n;
    }
    boolean isFull() { return filled == n * n; }
}

class Game {
    private final Board board;
    private final Player[] players;
    private int turn;
    private Status status = Status.IN_PROGRESS;

    Game(int n, Player a, Player b) { board = new Board(n); players = new Player[]{a, b}; }

    Player current() { return players[turn]; }

    Status play(int r, int c) {
        if (status != Status.IN_PROGRESS) throw new IllegalStateException("Game is over");
        boolean won = board.place(r, c, current().symbol());
        if (won) status = Status.WIN;
        else if (board.isFull()) status = Status.DRAW;
        else turn = 1 - turn;
        return status;
    }
}

public class Main {
    public static void main(String[] args) {
        Game game = new Game(3, new Player("Asha", 'X'), new Player("Ravi", 'O'));
        int[][] moves = {{0, 0}, {1, 0}, {1, 1}, {1, 1}, {2, 0}, {2, 2}};
        for (int[] m : moves) {
            String name = game.current().name();
            try {
                System.out.println(name + " " + Arrays.toString(m) + " -> " + game.play(m[0], m[1]));
            } catch (IllegalArgumentException e) {
                System.out.println(name + " " + Arrays.toString(m) + " -> " + e.getMessage());
            }
        }
    }
}
```

**Output**

```text
Asha [0, 0] -> IN_PROGRESS
Ravi [1, 0] -> IN_PROGRESS
Asha [1, 1] -> IN_PROGRESS
Ravi [1, 1] -> Cell is taken
Ravi [2, 0] -> IN_PROGRESS
Asha [2, 2] -> WIN
```

## **5. Follow-up Questions**

- **Undo a move?** Save moves in a stack and reduce the counts ([[Command Design Pattern]]).
- **Play against the computer?** Add a `MoveStrategy` interface: human or bot ([[Strategy Design Pattern]]).
- **Win with K in a row on a big board?** Counts are not enough. From the last move, count matching cells in 4 directions.
