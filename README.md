# Bitboard Checkers

A two-player, command-line checkers game written in Java for a Computer Organization and Architecture (CS 3503) course project. The game stores each player's pieces in 32-bit integers and uses bit operations to move pieces, capture, and track kings.

## Features

- 8×8 checkers board with the 32 playable squares represented by bit positions.
- Two local players who take turns entering moves in the console.
- Move validation, captures, and king promotion when a piece reaches the opposite back row.
- Board display includes the player and king bitboards in binary, making the underlying representation visible.
- Utility methods for reading and changing bits, shifts, and bitwise addition and subtraction.

## Requirements

- Java Development Kit (JDK) installed and available on your `PATH` (`javac` and `java`).

## Build and run

From the project root, compile the source files and start the game:

```sh
mkdir -p out
javac -d out src/*.java
java -cp out Application
```

On Windows Command Prompt, use `mkdir out` if the folder does not already exist. PowerShell also accepts the commands above.

## How to play

At each turn, enter the square containing the piece, then its destination. Squares use a row letter (`A`–`H`) followed by a column number (`0`–`7`), for example:

```text
Player 1, which piece would you like to move?
A0
Where would you like to move that piece?
B1
```

Player 1 moves first. The program prints the board and all three bitboards before each turn. Occupied playable squares are shown as `1`, empty playable squares as `0`, and unplayable squares as blanks. Use the player bitboards to tell which player owns a piece. The game ends when one player's pieces have all been captured.

## Project files

- `src/Application.java` — console input and game loop.
- `src/Board.java` — board state, move and capture handling, king promotion, and display.
- `src/Utility.java` — bit manipulation and conversion helpers.
