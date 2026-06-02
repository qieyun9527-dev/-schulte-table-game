# 舒尔特表注意力游戏 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page Schulte Table attention training game with 5×5 grid, 30s strict timer, and success/failure feedback.

**Architecture:** Single-page vanilla HTML/CSS/JS application. Game state machine (unstarted → playing → success/failed) in a dedicated module, separated from UI rendering logic. Fisher-Yates shuffle for number distribution. Timer updates via setInterval at 100ms intervals.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript (no frameworks)

---

## File Structure

| File | Responsibility |
|------|----------------|
| `index.html` | Page structure: header, timer bar, grid container, target hint, buttons, modals |
| `css/style.css` | All visual styles, animations (shake, fade-in, pop), responsive layout |
| `js/utils.js` | Fisher-Yates shuffle, random color generator |
| `js/game.js` | Game state machine, timer logic, click validation, elapsed time tracking |
| `js/ui.js` | DOM rendering, event binding, grid creation, modal display |

---

### Task 1: HTML Structure

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create HTML page with game layout**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>舒尔特表注意力训练</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>舒尔特表注意力训练</h1>
        </header>

        <div class="timer-bar-container">
            <div class="timer-bar" id="timerBar"></div>
        </div>

        <div class="target-hint" id="targetHint">请点击 "开始游戏" 开始</div>

        <div class="grid" id="grid"></div>

        <button class="btn btn-primary" id="startBtn">开始游戏</button>
    </div>

    <div class="modal-overlay" id="modalOverlay" hidden>
        <div class="modal">
            <h2 id="modalTitle"></h2>
            <p id="modalMessage"></p>
            <button class="btn btn-primary" id="modalBtn">再玩一次</button>
        </div>
    </div>

    <script src="js/utils.js"></script>
    <script src="js/game.js"></script>
    <script src="js/ui.js"></script>
</body>
</html>
```

- [ ] **Step 2: Verify HTML renders correctly**

Open `index.html` in browser. Expected: page title, empty grid area, "开始游戏" button visible, modal hidden.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add HTML structure for Schulte Table game"
```

---

### Task 2: CSS Styles & Animations

**Files:**
- Create: `css/style.css`

- [ ] **Step 1: Write all CSS styles**

```css
*,
*::before,
*::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: #f5f5f5;
    color: #1f2937;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    width: 100%;
    max-width: 480px;
    padding: 24px;
    text-align: center;
}

header h1 {
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 16px;
    color: #1f2937;
}

/* Timer Bar */
.timer-bar-container {
    width: 100%;
    height: 8px;
    background: #e5e7eb;
    border-radius: 4px;
    margin-bottom: 16px;
    overflow: hidden;
}

.timer-bar {
    height: 100%;
    width: 100%;
    background: #22c55e;
    border-radius: 4px;
    transition: width 0.1s linear, background-color 0.3s;
}

/* Target Hint */
.target-hint {
    font-size: 16px;
    margin-bottom: 16px;
    color: #6b7280;
    min-height: 24px;
}

/* Grid */
.grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 8px;
    margin-bottom: 24px;
}

.cell {
    aspect-ratio: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #ffffff;
    border-radius: 10px;
    font-size: 28px;
    font-weight: 600;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    cursor: pointer;
    user-select: none;
    transition: transform 0.1s, background-color 0.2s;
}

.cell:hover {
    transform: scale(1.03);
}

.cell:active {
    transform: scale(0.98);
}

.cell.correct {
    background: #4ade80;
    color: #ffffff;
}

.cell.wrong {
    animation: shake 0.2s;
    background: #f87171;
    color: #ffffff;
}

.cell.disabled {
    opacity: 0.5;
    cursor: default;
    pointer-events: none;
}

/* Button */
.btn {
    padding: 12px 32px;
    font-size: 16px;
    font-weight: 500;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.2s;
}

.btn-primary {
    background: #3b82f6;
    color: #ffffff;
}

.btn-primary:hover {
    background: #2563eb;
}

.btn-primary:active {
    background: #1d4ed8;
}

/* Modal */
.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.4);
    display: flex;
    align-items: center;
    justify-content: center;
    animation: fadeIn 0.3s;
    z-index: 100;
}

.modal {
    background: #ffffff;
    border-radius: 16px;
    padding: 32px;
    text-align: center;
    max-width: 320px;
    width: 90%;
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.15);
}

.modal h2 {
    font-size: 24px;
    margin-bottom: 12px;
}

.modal p {
    font-size: 16px;
    color: #6b7280;
    margin-bottom: 24px;
}

/* Animations */
@keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-4px); }
    50% { transform: translateX(4px); }
    75% { transform: translateX(-4px); }
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* Responsive */
@media (max-width: 400px) {
    .cell {
        font-size: 22px;
        border-radius: 8px;
    }

    .container {
        padding: 16px;
    }
}
```

- [ ] **Step 2: Verify styles render correctly**

Open `index.html` in browser. Expected: styled header, timer bar at full width (green), empty grid area, blue "开始游戏" button. No visual glitches.

- [ ] **Step 3: Commit**

```bash
git add css/style.css
git commit -m "feat: add CSS styles and animations"
```

---

### Task 3: Utility Functions

**Files:**
- Create: `js/utils.js`

- [ ] **Step 1: Write Fisher-Yates shuffle and color generator**

```javascript
/**
 * Shuffle an array in place using Fisher-Yates algorithm.
 * @param {number[]} arr - The array to shuffle.
 * @returns {number[]} The shuffled array (same reference).
 */
function shuffle(arr) {
    for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
    }
    return arr;
}

/**
 * Generate a random pastel color for a number cell.
 * Uses low-saturation HSL values for a soft, readable appearance.
 * @returns {string} CSS color string.
 */
function randomPastelColor() {
    const hue = Math.floor(Math.random() * 360);
    const saturation = 50 + Math.floor(Math.random() * 20); // 50-70%
    const lightness = 45 + Math.floor(Math.random() * 15);  // 45-60%
    return `hsl(${hue}, ${saturation}%, ${lightness}%)`;
}

/**
 * Pre-generate 25 distinct pastel colors.
 * @returns {string[]} Array of 25 CSS color strings.
 */
function generateColors() {
    const colors = [];
    for (let i = 0; i < 25; i++) {
        colors.push(randomPastelColor());
    }
    return colors;
}
```

- [ ] **Step 2: Quick verification**

Create a temporary test file, open in browser console:

```javascript
// Test shuffle produces a permutation of 1-25
const arr = Array.from({ length: 25 }, (_, i) => i + 1);
shuffle(arr);
console.assert(arr.length === 25, "length should be 25");
console.assert(new Set(arr).size === 25, "all values should be unique");

// Test color generation
const colors = generateColors();
console.assert(colors.length === 25, "should have 25 colors");
colors.forEach(c => console.assert(c.startsWith("hsl("), "color should be HSL format"));
```

Expected: All assertions pass.

- [ ] **Step 3: Commit**

```bash
git add js/utils.js
git commit -m "feat: add Fisher-Yates shuffle and pastel color generator"
```

---

### Task 4: Game State Machine

**Files:**
- Create: `js/game.js`

- [ ] **Step 1: Implement game state machine, timer, and click handling**

```javascript
const GAME_DURATION = 30; // seconds

let gameState = "unstarted"; // "unstarted" | "playing" | "success" | "failed"
let numbers = [];           // shuffled 1-25
let colors = [];            // 25 pastel colors
let nextExpected = 1;       // next number to click (1-25)
let timerInterval = null;
let startTime = 0;
let elapsedTime = 0;

/**
 * Initialize a new game round.
 * Generates shuffled numbers and random colors.
 */
function initGame() {
    numbers = shuffle(Array.from({ length: 25 }, (_, i) => i + 1));
    colors = generateColors();
    nextExpected = 1;
    gameState = "unstarted";
    elapsedTime = 0;
}

/**
 * Start the game timer and transition to playing state.
 * @param {function} onTick - Called every 100ms with { elapsed, remaining, progress }.
 * @param {function} onTimeout - Called when 30s expires.
 */
function startGame(onTick, onTimeout) {
    if (gameState !== "unstarted") return;

    gameState = "playing";
    startTime = performance.now();

    timerInterval = setInterval(() => {
        const now = performance.now();
        elapsedTime = (now - startTime) / 1000;
        const remaining = Math.max(0, GAME_DURATION - elapsedTime);
        const progress = remaining / GAME_DURATION;

        onTick({ elapsed: elapsedTime, remaining, progress });

        if (remaining <= 0) {
            clearInterval(timerInterval);
            timerInterval = null;
            gameState = "failed";
            onTimeout();
        }
    }, 100);
}

/**
 * Handle a cell click. Returns the result of the click.
 * @param {number} clickedNumber - The number on the clicked cell.
 * @returns {"correct" | "wrong" | "success" | "ignored"}
 */
function handleClick(clickedNumber) {
    if (gameState !== "playing") return "ignored";

    if (clickedNumber === nextExpected) {
        nextExpected++;
        if (nextExpected > 25) {
            clearInterval(timerInterval);
            timerInterval = null;
            gameState = "success";
            return "success";
        }
        return "correct";
    }

    return "wrong";
}

/**
 * Reset the game to unstarted state. Stops any running timer.
 */
function resetGame() {
    if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
    }
    initGame();
}

/**
 * Get the next expected number.
 * @returns {number}
 */
function getNextExpected() {
    return nextExpected;
}

/**
 * Get the current elapsed time in seconds.
 * @returns {number}
 */
function getElapsedTime() {
    return elapsedTime;
}

/**
 * Get the current game state.
 * @returns {string}
 */
function getGameState() {
    return gameState;
}

/**
 * Get the numbers array (shuffled).
 * @returns {number[]}
 */
function getNumbers() {
    return numbers;
}

/**
 * Get the colors array.
 * @returns {string[]}
 */
function getColors() {
    return colors;
}
```

- [ ] **Step 2: Quick verification in browser console**

```javascript
// Test init
initGame();
console.assert(getGameState() === "unstarted", "should start as unstarted");
console.assert(getNextExpected() === 1, "next expected should be 1");

// Test click validation (manual simulation)
// After starting game, clicking correct number returns "correct"
// Clicking wrong number returns "wrong"
```

- [ ] **Step 3: Commit**

```bash
git add js/game.js
git commit -m "feat: add game state machine with timer and click handling"
```

---

### Task 5: UI Module - Rendering & Event Binding

**Files:**
- Create: `js/ui.js`

- [ ] **Step 1: Implement UI rendering, grid creation, and event binding**

```javascript
// DOM Elements
const gridEl = document.getElementById("grid");
const targetHintEl = document.getElementById("targetHint");
const startBtnEl = document.getElementById("startBtn");
const timerBarEl = document.getElementById("timerBar");
const modalOverlayEl = document.getElementById("modalOverlay");
const modalTitleEl = document.getElementById("modalTitle");
const modalMessageEl = document.getElementById("modalMessage");
const modalBtnEl = document.getElementById("modalBtn");

/**
 * Render the 5×5 grid with shuffled numbers and random colors.
 */
function renderGrid() {
    const numbers = getNumbers();
    const colors = getColors();

    gridEl.innerHTML = "";
    numbers.forEach((num, index) => {
        const cell = document.createElement("div");
        cell.className = "cell";
        cell.textContent = num;
        cell.dataset.number = num;
        cell.style.color = colors[index];
        gridEl.appendChild(cell);
    });
}

/**
 * Update the target hint text.
 */
function updateTargetHint(message) {
    targetHintEl.textContent = message;
}

/**
 * Update the timer bar width and color.
 * @param {number} progress - 0 to 1 (1 = full time remaining).
 */
function updateTimerBar(progress) {
    timerBarEl.style.width = `${progress * 100}%`;

    // Color transition: green (>50%) → yellow (20-50%) → red (<20%)
    if (progress > 0.5) {
        timerBarEl.style.backgroundColor = "#22c55e";
    } else if (progress > 0.2) {
        timerBarEl.style.backgroundColor = "#eab308";
    } else {
        timerBarEl.style.backgroundColor = "#ef4444";
    }
}

/**
 * Show the result modal.
 * @param {"success" | "failed"} type
 * @param {number} [elapsedTime] - Only for success.
 */
function showModal(type, elapsedTime) {
    modalOverlayEl.hidden = false;

    if (type === "success") {
        modalTitleEl.textContent = "🎉 挑战成功！";
        modalMessageEl.textContent = `用时 ${elapsedTime.toFixed(1)} 秒`;
        modalBtnEl.textContent = "再玩一次";
    } else {
        modalTitleEl.textContent = "⏰ 时间到！";
        modalMessageEl.textContent = "挑战失败，请重新开始";
        modalBtnEl.textContent = "重新开始";
    }
}

/**
 * Hide the result modal.
 */
function hideModal() {
    modalOverlayEl.hidden = true;
}

/**
 * Mark a cell as correct (green background).
 * @param {number} number
 */
function markCellCorrect(number) {
    const cell = gridEl.querySelector(`.cell[data-number="${number}"]`);
    if (cell) {
        cell.classList.add("correct");
        cell.classList.add("disabled");
    }
}

/**
 * Briefly mark a cell as wrong (shake + red), then remove.
 * @param {number} number
 */
function markCellWrong(number) {
    const cell = gridEl.querySelector(`.cell[data-number="${number}"]`);
    if (cell) {
        cell.classList.add("wrong");
        setTimeout(() => {
            cell.classList.remove("wrong");
        }, 200);
    }
}

/**
 * Disable all cells (for unstarted state).
 */
function disableGrid() {
    gridEl.querySelectorAll(".cell").forEach(cell => {
        cell.classList.add("disabled");
    });
}

/**
 * Enable all cells (for playing state).
 */
function enableGrid() {
    gridEl.querySelectorAll(".cell").forEach(cell => {
        cell.classList.remove("disabled");
    });
}

/**
 * Reset the timer bar to full green.
 */
function resetTimerBar() {
    timerBarEl.style.width = "100%";
    timerBarEl.style.backgroundColor = "#22c55e";
}

/**
 * Wire up all event listeners and initialize the game.
 */
function init() {
    initGame();
    renderGrid();
    disableGrid();

    // Start / Restart button
    startBtnEl.addEventListener("click", () => {
        resetGame();
        renderGrid();
        enableGrid();
        resetTimerBar();
        hideModal();
        updateTargetHint(`请点击 ${getNextExpected()}`);
        startBtnEl.hidden = true;

        startGame(
            ({ progress }) => {
                updateTimerBar(progress);
            },
            () => {
                showModal("failed");
                disableGrid();
                startBtnEl.hidden = false;
                startBtnEl.textContent = "重新开始";
                updateTargetHint("挑战失败");
            }
        );
    });

    // Grid click handler
    gridEl.addEventListener("click", (e) => {
        const cell = e.target.closest(".cell");
        if (!cell || cell.classList.contains("disabled")) return;

        const number = parseInt(cell.dataset.number, 10);
        const result = handleClick(number);

        if (result === "correct") {
            markCellCorrect(number);
            updateTargetHint(`请点击 ${getNextExpected()}`);
        } else if (result === "wrong") {
            markCellWrong(number);
        } else if (result === "success") {
            markCellCorrect(number);
            const elapsed = getElapsedTime();
            setTimeout(() => {
                showModal("success", elapsed);
                disableGrid();
                startBtnEl.hidden = false;
                startBtnEl.textContent = "再玩一次";
                updateTargetHint("挑战成功！");
            }, 200);
        }
    });

    // Modal button click
    modalBtnEl.addEventListener("click", () => {
        hideModal();
        resetGame();
        renderGrid();
        enableGrid();
        resetTimerBar();
        updateTargetHint(`请点击 ${getNextExpected()}`);
        startBtnEl.hidden = true;

        startGame(
            ({ progress }) => {
                updateTimerBar(progress);
            },
            () => {
                showModal("failed");
                disableGrid();
                startBtnEl.hidden = false;
                startBtnEl.textContent = "重新开始";
                updateTargetHint("挑战失败");
            }
        );
    });
}

// Auto-init when DOM is ready
document.addEventListener("DOMContentLoaded", init);
```

- [ ] **Step 2: Full integration test**

Open `index.html` in browser and verify:
1. Page loads with 5×5 grid showing random numbers in random colors
2. Grid cells are initially disabled, "开始游戏" button visible
3. Click "开始游戏" → timer bar starts, hint shows "请点击 1", grid becomes clickable
4. Click correct number in sequence → cell turns green, hint updates
5. Click wrong number → cell shakes red briefly, hint unchanged
6. Complete all 25 numbers within 30s → success modal shows elapsed time
7. Wait 30s without completing → failure modal shows
8. Click modal button → game resets, new round starts

- [ ] **Step 3: Commit**

```bash
git add js/ui.js
git commit -m "feat: add UI rendering, event binding, and game flow"
```

---

## Self-Review

**1. Spec coverage check:**

| PRD Requirement | Task |
|----------------|------|
| 5×5 grid with random 1-25 | Task 3 (shuffle), Task 5 (renderGrid) |
| Each number random color | Task 3 (generateColors), Task 5 (renderGrid) |
| 30s strict timer, timeout=fail | Task 4 (startGame, timerInterval) |
| Click correct → green highlight | Task 4 (handleClick), Task 5 (markCellCorrect) |
| Click wrong → shake + red | Task 5 (markCellWrong) |
| Success modal + elapsed time | Task 5 (showModal) |
| Failure modal + restart | Task 4 (onTimeout), Task 5 (showModal) |
| Timer bar green→yellow→red | Task 5 (updateTimerBar) |
| Minimalist design, specific colors | Task 2 (all CSS) |
| Responsive layout | Task 2 (media query) |
| Animations (shake, fade-in, pop) | Task 2 (CSS keyframes) |

**2. Placeholder scan:** No TBD/TODO/fill-in-later patterns found. All steps have complete code.

**3. Type/signature consistency:** 
- `startGame(onTick, onTimeout)` callbacks match usage in `ui.js`
- `getNumbers()`, `getColors()` return types match `renderGrid()` expectations
- `handleClick()` return values match `ui.js` click handler branches
- All consistent across tasks.

**4. Scope check:** Focused on single game feature. Well-scoped for one implementation plan.
