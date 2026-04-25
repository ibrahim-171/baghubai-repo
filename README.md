# Mastermind-Variant Deduction Puzzle — Development Plan

## Overview

A browser-based Mastermind puzzle with algorithmically correct two-pass peg feedback, parametric difficulty tiers, staggered CSS peg reveals, an animated SVG countdown arc, localStorage leaderboard, and dark/light theme toggling. Built as a single-page app using **vanilla HTML + CSS + JS** (no frameworks).

---

## Review Notes

> [!IMPORTANT]
> **Input Method**: The spec mentions both click-to-cycle and drag-to-place. The recommended primary method is **click-to-cycle** (simpler, touch-friendly) with an optional color palette sidebar for direct selection. Drag-and-drop is deferred to a later phase.

> [!IMPORTANT]
> **Bonus Features**: Hints, async challenge mode (URL hash), and accessibility symbol overlays are deferred to a Phase 5 stretch goal.

## Open Questions

1. **Timer Duration**: Should each difficulty tier have a distinct timer (e.g., Easy: 5 min, Medium: 3 min, Hard: 2 min), or a single universal timer?
2. **Color Palette**: Any preferred color set, or use a curated accessible palette (colorblind-friendly)?
3. **Sound Effects**: Should the win/loss ceremonies include audio, or be purely visual?

---

## Project Structure

```
baghubai-hack/
├── index.html            # Single page shell
├── css/
│   ├── variables.css     # Design tokens, theme variables
│   ├── layout.css        # Grid, responsive layout
│   ├── components.css    # Board, pegs, slots, timer
│   └── animations.css    # Keyframes, staggered reveals, ceremonies
├── js/
│   ├── main.js           # Entry point, event wiring
│   ├── engine.js         # Two-pass algorithm, game logic
│   ├── config.js         # GameConfig interface, difficulty tiers
│   ├── ui.js             # DOM rendering, board management
│   ├── timer.js          # SVG arc timer logic
│   ├── leaderboard.js    # localStorage persistence
│   └── theme.js          # Dark/light toggle
└── assets/
    └── favicon.svg
```

---

## Phase 1 — Core Engine

### 1A. GameConfig Interface (`config.js`)

Defines a parametric difficulty system that controls slots, color count, guess limit, and timer duration.

```js
/** @typedef {'easy'|'medium'|'hard'} Difficulty */

const DIFFICULTY_PRESETS = {
  easy:   { slots: 4, colorCount: 4, maxGuesses: 8,  timerSeconds: 300 },
  medium: { slots: 5, colorCount: 6, maxGuesses: 10, timerSeconds: 180 },
  hard:   { slots: 6, colorCount: 8, maxGuesses: 12, timerSeconds: 120 },
};

const COLOR_POOL = [
  '#E74C3C', '#3498DB', '#2ECC71', '#F1C40F',
  '#9B59B6', '#E67E22', '#1ABC9C', '#E84393',
];

function createConfig(difficulty) {
  const preset = DIFFICULTY_PRESETS[difficulty];
  return {
    ...preset,
    difficulty,
    colors: COLOR_POOLgit.slice(0, preset.colorCount),
  };
}
```

### 1B. Two-Pass Peg Feedback Algorithm (`engine.js`)

The algorithm prevents over-counting duplicates by consuming indices in two sequential passes:

**Pass 1 — Exact matches (black pegs):**
Iterate once. If `guess[i] === secret[i]`, increment `black`, mark both indices as "used."

**Pass 2 — Color-present matches (white pegs):**
For each *unused* guess index, scan *unused* secret indices for the first color match. On match, increment `white` and mark both as used.

```js
function evaluateGuess(secret, guess) {
  const len = secret.length;
  let black = 0, white = 0;
  const secretUsed = new Uint8Array(len);  // 0 = available
  const guessUsed  = new Uint8Array(len);

  // Pass 1: exact position + color
  for (let i = 0; i < len; i++) {
    if (guess[i] === secret[i]) {
      black++;
      secretUsed[i] = 1;
      guessUsed[i]  = 1;
    }
  }

  // Pass 2: correct color, wrong position
  for (let i = 0; i < len; i++) {
    if (guessUsed[i]) continue;
    for (let j = 0; j < len; j++) {
      if (secretUsed[j]) continue;
      if (guess[i] === secret[j]) {
        white++;
        secretUsed[j] = 1;
        break;  // consume one secret slot per guess slot
      }
    }
  }

  return { black, white };
}
```

**Why Uint8Array?** Avoids object allocation; on hot paths this keeps GC pressure minimal on low-power devices.

**Edge case handled:**

| Secret | Guess | Expected | Explanation |
|--------|-------|----------|-------------|
| `[R,R,G,B]` | `[R,G,R,R]` | `{black:1, white:1}` | Only one R consumed per pass; naive approach over-counts |
| `[R,R,R,R]` | `[R,R,R,R]` | `{black:4, white:0}` | All exact, no residual |
| `[R,G,B,Y]` | `[Y,B,G,R]` | `{black:0, white:4}` | All present, none exact |

#### Files

| File | Action | Purpose |
|------|--------|---------|
| `js/config.js` | **NEW** | Difficulty presets, color pool, `createConfig()` |
| `js/engine.js` | **NEW** | `evaluateGuess()`, `generateSecret()`, game state transitions |

---

## Phase 2 — Frontend Architecture

### 2A. Board Layout

The game board is a CSS Grid: rows = `maxGuesses`, columns = `slots + 1` (extra column for peg feedback). Each row is built once at game start and reused — no DOM teardown between guesses.

```html
<!-- One guess row (repeated per maxGuesses) -->
<div class="guess-row" data-row="0">
  <div class="slot" data-col="0"></div>
  <div class="slot" data-col="1"></div>
  <!-- ... slots ... -->
  <div class="feedback">
    <span class="peg" style="--delay: 0"></span>
    <span class="peg" style="--delay: 1"></span>
    <!-- ... pegs ... -->
  </div>
</div>
```

### 2B. Staggered CSS Peg Reveal (`animations.css`)

Each feedback peg receives a `--delay` custom property (0, 1, 2…). The reveal animation triggers via a **single class toggle** — zero JS timeouts involved.

```css
@keyframes peg-reveal {
  0%   { transform: scale(0) rotate(-180deg); opacity: 0; }
  60%  { transform: scale(1.2) rotate(10deg);  opacity: 1; }
  100% { transform: scale(1) rotate(0deg);     opacity: 1; }
}

.peg {
  opacity: 0;
  transform: scale(0);
}

.peg.revealed {
  animation: peg-reveal 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
  animation-delay: calc(var(--delay) * 120ms);
}
```

**Why CSS over JS `setTimeout`?**
- `animation-fill-mode: forwards` retains the final state without JS bookkeeping.
- CSS animation scheduling is handled by the compositor thread, not the main thread — critical for low-power hardware.
- One `.revealed` class toggle on the parent triggers all children simultaneously; the stagger is purely declarative.

**JS trigger (one line):**
```js
feedbackEl.classList.add('revealed');
```

### 2C. Animated SVG Arc Timer (`timer.js`)

A single `<circle>` element with `stroke-dasharray` equal to its circumference. The `stroke-dashoffset` is driven by a CSS custom property (`--progress`) updated once per `requestAnimationFrame`.

```html
<svg class="timer-ring" viewBox="0 0 120 120">
  <circle class="timer-track" cx="60" cy="60" r="54" />
  <circle class="timer-arc" cx="60" cy="60" r="54"
    stroke-dasharray="339.292"
    stroke-dashoffset="0"
    style="--progress: 1" />
  <text class="timer-text" x="60" y="65" text-anchor="middle">3:00</text>
</svg>
```

**CSS — single custom property drives both arc length and color:**
```css
.timer-arc {
  stroke: hsl(calc(120 * var(--progress)), 80%, 50%);
  stroke-dashoffset: calc(339.292 * (1 - var(--progress)));
  transition: stroke 0.5s ease;
  transform: rotate(-90deg);
  transform-origin: center;
}
```

**JS — minimal per-frame work:**
```js
function startTimer(durationSec, onTick, onExpire) {
  const start = performance.now();
  const arcEl = document.querySelector('.timer-arc');
  const textEl = document.querySelector('.timer-text');
  let rafId;

  function tick(now) {
    const elapsed = (now - start) / 1000;
    const remaining = Math.max(0, durationSec - elapsed);
    const progress = remaining / durationSec;  // 1 → 0

    // Single style mutation per frame — minimal reflow
    arcEl.style.setProperty('--progress', progress);
    textEl.textContent = formatTime(remaining);

    if (remaining <= 0) { onExpire(); return; }
    onTick(remaining);
    rafId = requestAnimationFrame(tick);
  }

  rafId = requestAnimationFrame(tick);
  return () => cancelAnimationFrame(rafId);
}
```

**Color shift:** `hsl(120 * progress, 80%, 50%)` transitions **green → yellow → red** as `progress` moves from 1 → 0. Entirely CSS-driven via the custom property.

**Low-power optimization:** Only `--progress` is mutated per frame (one `setProperty` call). `stroke-dashoffset` and `stroke` color are recalculated by the CSS engine without triggering layout reflow. `textContent` also avoids layout (text-only update).

#### Files

| File | Action | Purpose |
|------|--------|---------|
| `index.html` | **NEW** | Page shell, SVG timer, board container |
| `css/variables.css` | **NEW** | Design tokens, theme custom properties |
| `css/layout.css` | **NEW** | Grid layout, responsive breakpoints |
| `css/components.css` | **NEW** | Slots, pegs, buttons, timer ring |
| `css/animations.css` | **NEW** | Keyframes for peg reveal, win/loss ceremonies |
| `js/ui.js` | **NEW** | Board rendering, slot interaction, color cycling |
| `js/timer.js` | **NEW** | SVG arc timer with rAF loop |

---

## Phase 3 — State & Persistence

### 3A. localStorage Leaderboard Schema

```js
// localStorage key: "mastermind_leaderboard"
// Value: JSON string of the following shape:

/**
 * @typedef {Object} LeaderboardEntry
 * @property {string} name       - Player name (max 20 chars, sanitized)
 * @property {'easy'|'medium'|'hard'} difficulty
 * @property {number} timeMs     - Completion time in milliseconds
 * @property {number} guesses    - Number of guesses used
 * @property {number} timestamp  - Date.now() for tie-breaking / display
 */

/**
 * @typedef {Object} LeaderboardStore
 * @property {number} version    - Schema version (currently 1)
 * @property {Record<string, LeaderboardEntry[]>} tiers
 *   Keys: "easy", "medium", "hard"
 *   Values: sorted arrays, max 10 entries each
 */
```

**Example stored value:**
```json
{
  "version": 1,
  "tiers": {
    "easy":   [],
    "medium": [
      { "name": "Isha", "difficulty": "medium", "timeMs": 134000, "guesses": 5, "timestamp": 1735000000000 }
    ],
    "hard":   []
  }
}
```

**Sorting logic:** Primary sort by `guesses` ascending, secondary by `timeMs` ascending. Top 10 per tier.

```js
function addEntry(entry) {
  const store = loadStore();
  const list = store.tiers[entry.difficulty];
  list.push(entry);
  list.sort((a, b) => a.guesses - b.guesses || a.timeMs - b.timeMs);
  store.tiers[entry.difficulty] = list.slice(0, 10);
  saveStore(store);
  return list.indexOf(entry); // -1 if bumped out of top 10
}
```

### 3B. Win/Loss Ceremonies

| Event | Visual | Trigger |
|-------|--------|---------|
| **Win** | Confetti burst (CSS particles) + board flash + "You Won!" overlay | `black === config.slots` |
| **Loss (guesses)** | Secret code reveal + fade-to-red overlay + shake animation | `guessCount >= config.maxGuesses` |
| **Loss (timer)** | Secret code reveal + clock-shatter SVG animation | `remaining <= 0` |

Both ceremonies display a modal with:
- Result text and stats (guesses used, time elapsed)
- Leaderboard rank (if applicable)
- Name input field (if top-10 eligible)
- "Play Again" button

**Confetti implementation — pure CSS particles:**
```css
@keyframes confetti-fall {
  0%   { transform: translateY(-100vh) rotate(0deg); opacity: 1; }
  100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
}

.confetti-particle {
  position: fixed;
  width: 8px;
  height: 8px;
  animation: confetti-fall 2.5s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
  animation-delay: calc(var(--i) * 40ms);
}
```

50 `<div>` elements are pre-created in a hidden pool at page load. On win, they are repositioned with random `left` values and class-toggled — no DOM creation/destruction during the ceremony.

### 3C. Theme Toggle (`theme.js`)

Uses a `data-theme` attribute on `<html>` and CSS custom properties. Theme preference is persisted in localStorage.

```css
/* variables.css */
:root, [data-theme="light"] {
  --bg-primary: #FAFAFA;
  --bg-surface: #FFFFFF;
  --text-primary: #1A1A2E;
  --text-secondary: #555;
  --accent: #6C5CE7;
  --slot-bg: #E8E8E8;
}

[data-theme="dark"] {
  --bg-primary: #0F0F1A;
  --bg-surface: #1A1A2E;
  --text-primary: #E8E8E8;
  --text-secondary: #AAA;
  --accent: #A29BFE;
  --slot-bg: #2D2D44;
}
```

```js
function initTheme() {
  const saved = localStorage.getItem('mastermind_theme') || 'dark';
  document.documentElement.dataset.theme = saved;
}

function toggleTheme() {
  const current = document.documentElement.dataset.theme;
  const next = current === 'dark' ? 'light' : 'dark';
  document.documentElement.dataset.theme = next;
  localStorage.setItem('mastermind_theme', next);
}
```

#### Files

| File | Action | Purpose |
|------|--------|---------|
| `js/leaderboard.js` | **NEW** | CRUD operations for localStorage leaderboard |
| `js/theme.js` | **NEW** | Theme toggle with localStorage persistence |

---

## Phase 4 — Optimization & Polish

### 4A. Low-Power Hardware Considerations

| Concern | Mitigation |
|---------|-----------|
| DOM reflows during countdown | Only mutate one CSS custom property (`--progress`) per rAF frame. Text update uses `textContent` (no layout trigger). |
| Confetti particle count | Cap at 50 particles; reuse from pool instead of creating/destroying DOM nodes. |
| Peg reveal animations | CSS-only with `will-change: transform, opacity` on `.peg` elements. GPU-composited, no main-thread layout. |
| Board rendering | Pre-build all rows at game start. Hide future rows with `visibility: hidden` (reserves layout space, avoids reflow on reveal). |
| Timer precision | Use `performance.now()` instead of `Date.now()` for sub-ms accuracy without drift. |

### 4B. Accessibility & Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  .peg.revealed {
    animation: none;
    opacity: 1;
    transform: scale(1);
  }
  .confetti-particle { display: none; }
  .timer-arc { transition: none; }
}
```

### 4C. Additional Polish

- **`will-change` cleanup:** Remove `will-change` after animation completes via `animationend` listener to free GPU memory.
- **Responsive design:** Mobile-first grid that adapts from 1-column (phone) to centered board (desktop). Touch targets ≥ 44px.
- **Keyboard navigation:** Arrow keys to select slots, Enter to cycle colors, Space to submit guess.

---

## Verification Plan

### Automated Tests

1. **Algorithm correctness** — Test harness in `js/engine.test.js` (run via Node.js):
   - Standard case, all-black, all-white, duplicates, no matches
   - Edge: secret `[R,R,G,B]` guess `[R,G,R,R]` → expected `{black:1, white:1}`
   - Edge: secret `[R,R,R,R]` guess `[R,R,R,R]` → expected `{black:4, white:0}`

2. **Leaderboard CRUD** — Unit tests for add, sort, cap-at-10, schema versioning.

### Manual / Browser Verification

1. Open in browser → verify difficulty selection screen renders correctly.
2. Play through a full Easy game → confirm peg stagger animation, timer arc, win ceremony.
3. Intentionally lose → confirm loss ceremony and secret reveal.
4. Toggle theme → verify all elements respect custom properties.
5. Check leaderboard persistence across page reloads.
6. Test on throttled CPU (Chrome DevTools → Performance → 4x slowdown) to verify smooth animations.

---

## Implementation Order

| Step | Phase | Deliverable | Description |
|------|-------|-------------|-------------|
| 1 | Phase 1 | `config.js` + `engine.js` + unit tests | Core game logic and algorithm |
| 2 | Phase 2A | `index.html` + CSS files + static board | Layout shell and design system |
| 3 | Phase 2B | `ui.js` — interactive board + color cycling | User interaction layer |
| 4 | Phase 2C | `timer.js` — SVG arc timer | Countdown timer |
| 5 | Phase 2D | `animations.css` — peg stagger reveal | Feedback animations |
| 6 | Phase 3A | `leaderboard.js` + modal UI | Score persistence |
| 7 | Phase 3B | Win/loss ceremonies + confetti | End-game celebrations |
| 8 | Phase 3C | `theme.js` + toggle button | Dark/light theming |
| 9 | Phase 4 | Perf audit, reduced-motion, responsive | Final polish |
