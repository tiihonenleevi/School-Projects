# School Projects

Programming course projects from Tampere University, in **Python** and **C++ / Qt**.

| Project | Course | Language | Highlights |
| --- | --- | --- | --- |
| [Hangman](#hangman-hirsipuupeli) | Programming 1 | Python, Tkinter | GUI, categories, score streaks |
| [Battleship](#battleship-laivanupotus) | Programming 1 | Python | Object-oriented design |
| [Path](#path-polku) | Programming 3 | C++ | Path-finding game logic, Qt Test unit tests |
| [Chess](#chess) | Programming 3 | C++, Qt | GUI, class hierarchy, move rules |

---

## Hangman (Hirsipuupeli)

📁 [`hirsipuupeli/`](hirsipuupeli/) · Python · Tkinter

A Hangman game with a graphical user interface, made as the GUI project of Programming 1.

- An on-screen keyboard: correct letters turn green, wrong ones red, and a letter can only be guessed once
- The gallows picture is drawn step by step over 8 wrong guesses
- Word categories chosen from a menu, or a random category
- A hint shown below the picture, a win-streak score and a best score

```bash
cd hirsipuupeli
python hirsipuupeli.py
```

## Battleship (Laivanupotus)

📄 [`laivanupotus.py`](laivanupotus.py) · Python

A one-player Battleship game played in the terminal: the player tries to sink the ships placed on a
10 × 10 board. The ships are read from a file, which the program validates (coordinates inside the
board, no overlapping ships). The main goal was to practise object-oriented programming: a `Ship`
class keeps track of the ship's coordinates and hits.

```bash
printf 'destroyer;A1;A2\nsubmarine;C5;D5;E5\n' > ships.txt   # one ship per line: name;coordinates
python laivanupotus.py                                     # enter ships.txt, then shoot e.g. A1
```

## Path (Polku)

📁 [`path/`](path/) · C++ · Qt Test · *pair project*

A text-based puzzle on a 5 × 4 board: the green and red pieces must swap places, moving along a
path without jumping over each other. The program checks whether a path exists between the start
and the destination before it moves a piece.

**Our part:** `gameboard.cpp`, the private part of `gameboard.hh`, `getPlayArea()` and the
**unit tests** in [`path_tests/`](path/path_tests/) (Qt Test, data-driven test cases for valid and
invalid moves). `main.cpp` and the public interface came from the course staff.

## Chess

📁 [`chess/`](chess/) · C++ · Qt Widgets · *pair project*

A simplified chess game with a graphical user interface. The game ends when a king is captured,
and there is no check, checkmate or draw.

The course gave us a template with the core `Chess`, `ChessBoard` and `Pawn` / `Knight` logic.
**Our part:**

- The `Rook`, `Bishop`, `Queen` and `King` classes with their movement rules
- Helper methods `check_moves_in_direction` and `check_moves_diagonally` in the `ChessPiece` base
  class, which the long-range pieces share
- The interactive 8 × 8 board GUI: piece graphics, highlighting of allowed moves, turn handling,
  and Restart / Quit buttons
- Connecting the GUI to the game logic

Build it by opening `chess/chess.pro` in **Qt Creator** (Qt 5 or 6) and running it.

---

**Skills practised:** object-oriented design · inheritance and polymorphism · GUI programming
(Tkinter, Qt) · unit testing (Qt Test) · teamwork with version control
