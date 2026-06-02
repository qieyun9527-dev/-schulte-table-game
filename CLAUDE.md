# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Schulte Table (舒尔特表) attention training game** — a single-page browser game where players click numbers 1–25 in a 5×5 grid in sequential order within a 30-second time limit. The project targets Chinese-speaking users (zh-CN).

## Running the Game

No build system, no dependencies, no server needed. Simply open `index.html` in a browser. There are no tests or linting commands.

## Architecture

The entire game is a **single self-contained `index.html`** (507 lines) with all CSS and JS inline. The planned multi-file structure (`css/style.css`, `js/utils.js`, `js/game.js`, `js/ui.js`) described in the implementation plan has not been adopted — everything remains consolidated in one file.

### Key sections within `index.html`

- **CSS** (lines 7–238): Dark theme styling, responsive grid, animation keyframes (`shake`, `popCorrect`), modal overlays
- **HTML** (lines 240–287): Header with timer bar, grid container, start button, success/fail modals
- **JS** (lines 288–504): IIFE-wrapped game logic

### Game state machine

`unstarted → playing → success | failed`

### Core JS functions

- `buildGrid()` — creates 5×5 grid with Fisher-Yates shuffle
- `startGame()` / `resetGame()` — game lifecycle
- `handleCellClick()` — validates sequential clicks, triggers animations
- `startTimer()` / `stopTimer()` — `setInterval` at 100ms with `Date.now()` elapsed calculation
- `onTimeout()` / `onSuccess()` — end-state handlers

## Patterns & Conventions

- **IIFE pattern**: All JS wrapped in `(function() { 'use strict'; ... })()` — no global scope pollution
- **Event delegation**: Single listener on grid container via `e.target.closest('.cell')`
- **CSS animation toggling**: JS adds/removes classes (`shake`, `popCorrect`) to trigger CSS keyframe animations
- **Timer bar color**: green (>50% time) → yellow (25–50%) → red (<25%)
- **Chinese UI**: All user-facing text is in Chinese
- **Conventional commits**: Existing commit uses `chore:`, `feat:`, `fix:` style

## Deviations from PRD

The PRD (in `docs/superpowers/specs/`) specifies a **light theme** (#f5f5f5 background), but the current implementation uses a **dark theme** (#18181b background, #27272a cards). The PRD also planned a dynamic `randomPastelColor()` HSL generator, but the code uses a hardcoded `CELL_COLORS` array of 25 hex colors.

## Documentation

- `docs/superpowers/specs/2026-06-02-attention-game-prd.md` — Product Requirements Document (Chinese)
- `docs/superpowers/plans/2026-06-02-attention-game.md` — Implementation plan with task checkboxes and code snippets