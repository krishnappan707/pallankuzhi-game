# Pallankuzhi

A two-page browser implementation of **Pallankuzhi**, the traditional South Indian mancala-style board game, modeled around a **14-pit circular linked list** with *sozhi* (cowrie shell) visuals and rule validation.

## Features & Game Modes
- **2 Players:** Pass-and-play on one device — Player 1 (bottom pits `1–7`) vs. Player 2 (top pits `8–14`).
- **Normal Mode CPU:** Plays against a CPU opponent that selects randomly from valid active pits.
- **Smart CPU:** Plays against a tactical CPU opponent that simulates candidate moves and evaluates **Pasu** (4-seed) and empty-pit captures.
- **Traditional Mechanics:**
  - Counter-clockwise sowing across active pits (`1 → 2 → ... → 14 → 1`).
  - **Pasu Rule:** Any pit hitting **4** seeds is captured by its owner.
  - **Empty-Pit Capture:** Landing in an empty pit captures seeds from the next active pit.
  - **Round Redistribution:** Leftover seeds go to each player's oval store bank, active pits refill to 6 seeds, and the match ends when a side cannot fill at least one pit (`< 6` seeds).

## How to Play
1. Open `index.html` to pick a game mode (**2 Players**, **Normal Mode CPU**, or **Smart CPU**).
2. Click an active pit on your row during your turn to sow *sozhi* shells.
3. Use the bottom bar in `game.html` to switch modes, start a new game, end early, check stats, or view rules.

## Project Structure
- `index.html` — Mode selection menu and rules overview.
- `game.html` — Rosewood board, twin oval storage banks, *sozhi* canvas rendering, circular linked list logic, move validation, and CPU opponents.
