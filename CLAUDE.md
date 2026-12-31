# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla HTML5 Canvas Tetris with no dependencies, build step, linter or tests. Open `index.html` directly (`start index.html` on Windows) or serve it statically (`python -m http.server 8000`). Verify changes by playing in the browser.

## Architecture

All logic lives in `game.js`, a classic script (not a module) that uses global mutable state and calls `init()` on load.

- **Color indices are piece identity:** board cells and piece shapes store `0` or `1`–`7`, which index both `COLORS` and `PIECES`. Adding a piece means updating both arrays and the hardcoded `7` in `randomPiece()`.
- **All movement is validated by `collide(shape, x, y)`**, including wall kicks (`tryRotate`), the ghost piece (`ghostY`) and game-over detection (`spawn`).
- **Lock chain:** gravity (`loop`), `softDrop` and `hardDrop` all end in `lockPiece` → `merge` → `clearLines` → `spawn` → possibly `endGame`. So `endGame` can run from inside a `requestAnimationFrame` callback or a key handler.
- **Rendering and HUD are separate:** the canvas is redrawn every frame by `draw()`, while the DOM score/lines/level only change on `updateHUD()`, and the next-piece canvas on `drawNext()`.
- **Pause and Game Over share one `#overlay`** element in `index.html`.

## Conventions

- The UI and `README.md` are in Spanish (HUD labels are in English).
- Changing `COLS`, `ROWS` or `BLOCK` requires matching the `#board` canvas `width`/`height` in `index.html` (`COLS × BLOCK` by `ROWS × BLOCK`). `drawNext()` has its own cell size and 4×4 grid tied to `#next-canvas`.
