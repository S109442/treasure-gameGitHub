# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install        # Install dependencies
npm run dev        # Start dev server at http://localhost:3000 (auto-opens browser)
npm run build      # Build for production (output: /build directory)
```

No test framework is configured.

## Architecture

**React + Vite** single-page web game. All game logic lives in `src/App.tsx`.

### Game Logic (`src/App.tsx`)
- State: `boxes[]` (3 boxes, one randomly has treasure), `score`, `gameEnded`
- `initializeGame()` — randomly assigns treasure to one of 3 boxes
- `openBox()` — handles clicks: +$100 for treasure, -$50 for skeleton; plays audio, ends game when treasure found or all boxes opened
- `resetGame()` — restarts the game

### Animations
Uses the **Motion** library (not Framer Motion). Boxes have hover scale (1.05x), tap scale (0.95x), and a 3D chest flip (rotateY: 180°) on open. Score display is color-coded green (positive) / red (negative).

### Audio
Sound files in `src/audios/`. Played via `new Audio()` in `openBox()`.

### UI Components (`src/components/ui/`)
51 Radix UI + Tailwind components. Most are unused in the current game — they are part of the bundled design system template, available for future features.

### Styling
- Tailwind CSS v4 — configured in `src/index.css`
- Design tokens (colors, spacing) defined in `src/styles/globals.css`
- Color palette: amber (primary), red, green, gray

### Assets
Images in `src/assets/`: `treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png`.
