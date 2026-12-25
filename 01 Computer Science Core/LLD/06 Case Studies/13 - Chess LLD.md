**Level:** Hard · **Main idea:** polymorphism for pieces + checking for "king in check"

## **1. Requirements**

- 8 × 8 board, 2 players, legal moves only.
- A player cannot leave their own king in check.
- **Left out for time:** castling, en passant, promotion, checkmate, draw rules. Say this clearly in the interview.

## **2. Classes**

```mermaid
classDiagram
    Game *-- Board
    Board o-- Piece
    Piece <|-- King
    Piece <|-- Queen
    Piece <|-- Rook
    Piece <|-- Bishop
    Piece <|-- Knight
    Piece <|-- Pawn
    class Piece {
        <<abstract>>
        +Color color
        +canMove(Board b, Pos from, Pos to)* boolean
    }
    class Board {
        +at(Pos p) Piece
        +pathClear(Pos from, Pos to) boolean
        +inCheck(Color c) boolean
    }
    class Game {
        +move(String from, String to) void
    }
```

- **Piece** knows its own move shape.
- **Board** knows where pieces are and if the path is free.
- **Game** knows turns and check rules.

## **3. Implementation**

```java
import java.util.*;

enum Color { WHITE, BLACK; Color other() { return this == WHITE ? BLACK : WHITE; } }

record Pos(int row, int col) {
    static Pos of(String s) { // "e2"
        if (!s.matches("[a-h][1-8]")) throw new IllegalArgumentException("Bad square " + s);
        return new Pos(s.charAt(1) - '1', s.charAt(0) - 'a');
    }
}

abstract class Piece {
    final Color color;
    Piece(Color color) { this.color = color; }
    abstract boolean canMove(Board b, Pos from, Pos to);
    static int dr(Pos a, Pos b) { return Math.abs(a.row() - b.row()); }
    static int dc(Pos a, Pos b) { return Math.abs(a.col() - b.col()); }
}

class King extends Piece {
    King(Color c) { super(c); }
    boolean canMove(Board b, Pos f, Pos t) { return Math.max(dr(f, t), dc(f, t)) == 1; }
}
class Rook extends Piece {
    Rook(Color c) { super(c); }
    boolean canMove(Board b, Pos f, Pos t) { return (dr(f, t) == 0 || dc(f, t) == 0) && b.pathClear(f, t); }
}
class Bishop extends Piece {
    Bishop(Color c) { super(c); }
    boolean canMove(Board b, Pos f, Pos t) { return dr(f, t) == dc(f, t) && b.pathClear(f, t); }
}
class Queen extends Piece {
    Queen(Color c) { super(c); }
    boolean canMove(Board b, Pos f, Pos t) {
        return (dr(f, t) == 0 || dc(f, t) == 0 || dr(f, t) == dc(f, t)) && b.pathClear(f, t);
    }
}
class Knight extends Piece {
    Knight(Color c) { super(c); }
    boolean canMove(Board b, Pos f, Pos t) { return dr(f, t) * dc(f, t) == 2; }
}
class Pawn extends Piece {
    Pawn(Color c) { super(c); }
    boolean canMove(Board b, Pos f, Pos t) {
        int step = color == Color.WHITE ? 1 : -1, start = color == Color.WHITE ? 1 : 6;
        int rows = t.row() - f.row();
        if (dc(f, t) == 1) return rows == step && b.at(t) != null; // capture
        if (dc(f, t) != 0 || b.at(t) != null) return false;
        return rows == step || (rows == 2 * step && f.row() == start && b.pathClear(f, t));
    }
}

class Board {
    private final Piece[][] cells = new Piece[8][8];
    Piece at(Pos p) { return cells[p.row()][p.col()]; }
    void put(Pos p, Piece piece) { cells[p.row()][p.col()] = piece; }

    boolean pathClear(Pos f, Pos t) { // squares between from and to
        int r = Integer.signum(t.row() - f.row()), c = Integer.signum(t.col() - f.col());
        for (int i = f.row() + r, j = f.col() + c; i != t.row() || j != t.col(); i += r, j += c)
            if (cells[i][j] != null) return false;
        return true;
    }
    boolean canReach(Pos f, Pos t) {
        Piece p = at(f), target = at(t);
        return !f.equals(t) && (target == null || target.color != p.color) && p.canMove(this, f, t);
    }
    boolean inCheck(Color color) {
        Pos king = null;
        List<Pos> enemies = new ArrayList<>();
        for (int r = 0; r < 8; r++) for (int c = 0; c < 8; c++) {
            Piece p = cells[r][c];
            if (p == null) continue;
            if (p.color != color) enemies.add(new Pos(r, c));
            else if (p instanceof King) king = new Pos(r, c);
        }
        for (Pos e : enemies) if (canReach(e, king)) return true;
        return false;
    }
    static Board standard() {
        Board b = new Board();
        for (Color c : Color.values()) {
            int back = c == Color.WHITE ? 0 : 7, front = c == Color.WHITE ? 1 : 6;
            Piece[] row = {new Rook(c), new Knight(c), new Bishop(c), new Queen(c), new King(c), new Bishop(c), new Knight(c), new Rook(c)};
            for (int i = 0; i < 8; i++) { b.put(new Pos(back, i), row[i]); b.put(new Pos(front, i), new Pawn(c)); }
        }
        return b;
    }
}

class Game {
    private final Board board = Board.standard();
    private Color turn = Color.WHITE;

    void move(String from, String to) {
        Pos f = Pos.of(from), t = Pos.of(to);
        Piece piece = board.at(f), captured = board.at(t);
        if (piece == null || piece.color != turn) throw new IllegalArgumentException("Not your piece");
        if (!board.canReach(f, t)) throw new IllegalArgumentException("Illegal move");
        board.put(t, piece);
        board.put(f, null);
        if (board.inCheck(turn)) { // take the move back
            board.put(f, piece);
            board.put(t, captured);
            throw new IllegalArgumentException("Your king would be in check");
        }
        turn = turn.other();
        System.out.println(from + "-" + to + (board.inCheck(turn) ? " check!" : ""));
    }
}

public class Main {
    public static void main(String[] args) {
        Game game = new Game();
        String[][] moves = {{"e2", "e4"}, {"e4", "e5"}, {"f7", "f5"}, {"a1", "a3"}, {"d1", "h5"}, {"a7", "a6"}, {"g7", "g6"}};
        for (String[] m : moves) {
            try { game.move(m[0], m[1]); }
            catch (IllegalArgumentException e) { System.out.println(m[0] + "-" + m[1] + " no: " + e.getMessage()); }
        }
    }
}
```

**Output**

```text
e2-e4
e4-e5 no: Not your piece
f7-f5
a1-a3 no: Illegal move
d1-h5 check!
a7-a6 no: Your king would be in check
g7-g6
```

## **4. Follow-up Questions**

- **Find checkmate?** The player is in check, and no legal move removes the check. Try every move with the same "make and take back" check.
- **Undo?** Save each move (from, to, captured piece) in a stack ([[Command Design Pattern]]).
- **Castling, en passant?** Needs history: "has the king moved?", "what was the last move?".
- **Why is `canMove` in `Piece`?** To avoid a big `switch` on piece type. This is polymorphism (OCP).
