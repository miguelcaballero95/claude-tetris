# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Vanilla JS Tetris on HTML5 Canvas. No dependencies, no build, no package.json, no tests, no linter. The README and UI text are in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python3 -m http.server 8000`).

## Architecture

Three files: `index.html` (DOM + two canvases: `#board` 300x600, `#next-canvas` 120x120), `style.css`, and `game.js` (all logic, loaded as a classic script with `'use strict'`).

`game.js` is a single global-state module:

- State lives in top-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, ...), all reset in `init()`. Restart button calls `init()` again.
- `board` is a `ROWS x COLS` matrix of 0 or a color index (1-7). `PIECES` and `COLORS` are indexed by the same piece type number, so a shape's cell values double as its color index.
- Game loop: `loop(ts)` via `requestAnimationFrame` accumulates `dropAccum` and gravity-drops when it exceeds `dropInterval` (recomputed in `clearLines()` from level: `max(100, 1000 - (level-1)*90)`).
- Piece lifecycle: `lockPiece()` = `merge()` -> `clearLines()` -> `spawn()`. `spawn()` promotes `next` and ends the game if the new piece collides.
- Pause/game over stop the loop with `cancelAnimationFrame(animId)`; resume restarts it via `loop()`. Key handling is a single `keydown` listener using `e.code`.
- Rotation: `rotateCW` + `tryRotate` with horizontal wall kicks `[0, -1, 1, -2, 2]` (no SRS, no CCW).
- Scoring: `LINE_SCORES[cleared] * level`, +1 per soft-drop cell, +2 per hard-drop cell.
