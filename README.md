# Minesweeper

A graphical Minesweeper game built with Python and Pygame. The game includes an AI player that uses logic-based deductions to identify safe cells and mines.

## Features

- 8 x 8 game board with 8 mines
- Graphical Pygame interface
- Left-click to reveal a cell
- Right-click to add or remove a flag
- AI move button to make a safe or random move
- Reset button to start a new game
- Win and loss detection
- Mine, flag, and empty-cell number images

## AI

The AI represents revealed information as logical sentences:

- A sentence contains a set of unknown cells and the number of mines in that set.
- If every cell in a sentence is a mine, it marks each cell as a mine.
- If a sentence has zero mines, it marks every cell as safe.
- Subset relationships between sentences are used to infer additional mine and safe cells.

The AI prefers a known-safe move. If no safe move is known, it chooses a random unrevealed, unmarked cell.

## Requirements

- Python 3
- Pygame

## Installation

Clone or download the project, then install the dependency:

```powershell
pip install -r minesweeper\requirements.txt
```

## Running the Game

Run the game from the project directory so that asset paths resolve correctly:

```powershell
cd minesweeper
python runner.py
```

If the game window opens, click **Play Game** to begin.

## Controls

| Action | Control |
| --- | --- |
| Reveal a cell | Left-click |
| Flag or unflag a cell | Right-click |
| Ask the AI to make a move | Click **AI Move** |
| Start a new game | Click **Reset** |

## Project Structure

```text
minesweeper/
├── minesweeper.py
│   ├── Minesweeper
│   ├── Sentence
│   └── MinesweeperAI
├── runner.py
├── requirements.txt
└── assets/
    ├── fonts/
    │   └── OpenSans-Regular.ttf
    └── images/
        ├── flag.png
        └── mine.png
```
