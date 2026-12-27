# Chess Game (C++)

A console-based Chess game written in C++ using object-oriented programming, featuring a polymorphic piece hierarchy, turn management, move validation, check/checkmate detection, and en passant tracking.

## Features

- Full 8×8 board state managed by `Board` with proper memory cleanup (`~Board()`)
- Separate piece classes inheriting from `Piece`:
  - `King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn`
- Turn-based game loop via `Game::start()`
- Move validation (`movePiece`, `isInsideBoard`)
- Check, escape-check, and checkmate detection (`isCheck`, `canEscapeCheck`, `isCheckmate`)
- En passant state tracking

## Project Structure

```text
chess-game/
├── main.cpp            # Entry point
├── Game.h / Game.cpp   # Game loop, board setup, and display
├── Board.h / Board.cpp # 8x8 grid, moves, check/checkmate logic
├── Piece.h / Piece.cpp # Base piece class
├── King / Queen / Rook / Bishop / Knight / Pawn (.h / .cpp)
└── chess.slnx / chess.vcxproj
```

## Build & Run

### Using g++

```bash
git clone https://github.com/Abdullah-PyDev/chess-game.git
cd chess-game
g++ -std=c++17 *.cpp -o chess
./chess
```

### Using Visual Studio

Open `chess.slnx` (or `chess.vcxproj`) in Visual Studio and build/run.
