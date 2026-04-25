# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git Workflow

After completing any meaningful unit of work, commit and push to GitHub so progress is never lost:

```
git add <files>
git commit -m "short, descriptive present-tense message"
git push
```

Commit granularly — one logical change per commit. Never batch unrelated changes into a single commit. Push at the end of every working session or after any commit that would be painful to lose.

## Running the Game

Open `tictactoe.html` directly in any browser — no server, build step, or dependencies required.

```
open tictactoe.html        # macOS
start tictactoe.html       # Windows
xdg-open tictactoe.html    # Linux
```

## Architecture

Everything lives in a single file: `tictactoe.html`.

### Structure
The file has three sections in order: HTML markup → `<style>` block → `<script>` block.

### State (JS globals)
| Variable | Purpose |
|----------|---------|
| `board` | `Array(9)` of `'X'`, `'O'`, or `null` — index 0–8 left-to-right, top-to-bottom |
| `current` | `'X'` or `'O'` — whose turn it is |
| `gameOver` | `boolean` — blocks further moves after a result |
| `cpuMode` | `boolean` — whether the O player is the CPU |
| `scores` | `{ X, O, Draw }` — persists across restarts |

### Key Functions
- **`init()`** — resets `board`, `current`, `gameOver`, and cell DOM state; called on page load and restart
- **`place(i, player)`** — writes to `board[i]`, updates the cell's text and CSS classes
- **`checkResult(b)`** — tests all 8 win lines; returns `{ winner, line }` or `{ winner: 'Draw' }` or `null`
- **`settle(result)`** — marks `gameOver`, highlights winning cells, updates `scores` and the score display
- **`minimax(b, isMax)`** — recursive minimax; returns +10 (O wins), -10 (X wins), 0 (draw)
- **`cpuMove()`** — iterates empty squares, runs `minimax` on each, returns the index with the highest score
- **`handleClick(i)`** — main entry point for a move; handles guard conditions, calls `place`, then either `settle` or switches `current`; triggers a delayed `cpuMove` when it's the CPU's turn

### Event Wiring
- Each `.cell` → `handleClick(i)` on click
- `#restart` button → `init()`
- `#mode-toggle` button → flips `cpuMode`, updates button label, calls `init()`
