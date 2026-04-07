# Dev Command Defense Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a typing defense game where terminal commands fall from the screen and the player types them to destroy them.

**Architecture:** Single `index.html` file with inline CSS and JS. Game loop via `requestAnimationFrame` with delta-time. DOM-based rendering (no canvas). All game state in a single object.

**Tech Stack:** Vanilla HTML, CSS, JavaScript. No dependencies. No build tools.

**Spec:** `docs/superpowers/specs/2026-04-07-dev-command-defense-design.md`

---

## File Structure

- `index.html` — the entire game (HTML structure, CSS styles, JS game logic)

That's it. One file.

---

### Task 1: HTML skeleton + retro terminal CSS

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the HTML structure**

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dev Command Defense</title>
</head>
<body>
  <div id="game">
    <div id="start-screen">
      <pre id="title-art">DEV COMMAND DEFENSE</pre>
      <p class="blink">Press Enter to Start</p>
    </div>
    <div id="game-screen" class="hidden">
      <div id="hud">
        <span id="score">SCORE: 0</span>
        <span id="wpm">WPM: 0</span>
        <span id="lives">♥♥♥</span>
      </div>
      <div id="play-area"></div>
      <div id="input-line">
        <span class="prompt">$</span>
        <span id="user-input"></span>
        <span class="cursor">_</span>
      </div>
    </div>
    <div id="gameover-screen" class="hidden">
      <h1>GAME OVER</h1>
      <div id="final-stats"></div>
      <p class="blink">Press Enter to Restart</p>
    </div>
  </div>
</body>
</html>
```

- [ ] **Step 2: Add retro terminal CSS**

Add `<style>` in `<head>` with:
- Black background, green monospace text (`'Courier New', monospace`)
- CRT scanline overlay effect (repeating-linear-gradient on `::after` pseudo-element)
- `.blink` animation (opacity toggle)
- `.hidden { display: none; }`
- `#play-area` takes up full height minus HUD and input line (use `calc(100vh - 80px)`, `position: relative`, `overflow: hidden`)
- `#hud` fixed at top: flex row, space-between
- `#input-line` fixed at bottom: flex row with prompt, input text, blinking cursor
- Falling command styling: `position: absolute`, green text, monospace

- [ ] **Step 3: Verify in browser**

Open `index.html` in Chrome. Should see:
- Black screen with green "DEV COMMAND DEFENSE" title
- Blinking "Press Enter to Start" text
- CRT scanline effect visible

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add HTML skeleton with retro terminal CSS"
```

---

### Task 2: Command data + game state object

**Files:**
- Modify: `index.html` (add `<script>` before `</body>`)

- [ ] **Step 1: Add command data arrays**

```javascript
const COMMANDS = {
  easy: ['ls', 'cd', 'pwd', 'cat', 'rm', 'cp', 'mv', 'ps', 'df', 'du'],
  medium: [
    'mkdir -p', 'git push', 'git pull', 'npm run', 'git add', 'git log',
    'git diff', 'npm init', 'yarn add', 'docker ps', 'touch file', 'head -n',
    'tail -f', 'chmod 755', 'echo hello'
  ],
  hard: [
    'git commit -m', 'npm install', 'git checkout', 'docker build',
    'pip install', 'brew install', 'git branch -d', 'git merge main',
    'docker run -d', 'scp file user@host', 'curl -X POST', 'tar -xzf'
  ],
  extreme: [
    'docker-compose up -d', 'git rebase -i HEAD~3', 'ssh -i key.pem user@host',
    'find . -name "*.js"', 'grep -rn "TODO" src/', 'chmod +x script.sh',
    'git stash pop', 'npm run dev -- --port 3000', 'docker-compose down -v',
    'git log --oneline --graph'
  ]
};
```

- [ ] **Step 2: Add game state object**

```javascript
const state = {
  screen: 'start',        // 'start' | 'playing' | 'gameover'
  score: 0,
  lives: 3,
  commands: [],            // active falling commands [{text, x, y, speed, spawnTime}]
  input: '',               // current user input
  startTime: 0,            // game start timestamp
  lastSpawn: 0,            // last command spawn timestamp
  totalCharsTyped: 0,      // for WPM calculation
  commandsDestroyed: 0,
  lastFrameTime: 0,        // for delta-time
};
```

- [ ] **Step 3: Add difficulty config**

```javascript
function getDifficulty(elapsedSec) {
  if (elapsedSec < 30)  return { speed: 30, interval: 3000, pool: COMMANDS.easy };
  if (elapsedSec < 60)  return { speed: 50, interval: 2500, pool: [...COMMANDS.easy, ...COMMANDS.medium] };
  if (elapsedSec < 120) return { speed: 75, interval: 2000, pool: [...COMMANDS.medium, ...COMMANDS.hard] };
  return { speed: 100, interval: 1500, pool: [...COMMANDS.hard, ...COMMANDS.extreme] };
}
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add command data, game state, and difficulty config"
```

---

### Task 3: Game loop + falling commands

**Files:**
- Modify: `index.html` (add to `<script>`)

- [ ] **Step 1: Add spawn function**

```javascript
function spawnCommand() {
  const elapsed = (Date.now() - state.startTime) / 1000;
  const diff = getDifficulty(elapsed);
  const pool = diff.pool;
  const text = pool[Math.floor(Math.random() * pool.length)];
  const playArea = document.getElementById('play-area');
  const maxX = playArea.clientWidth - (text.length * 10); // approx char width
  const x = Math.max(10, Math.random() * Math.max(10, maxX));

  state.commands.push({
    text,
    x,
    y: 0,
    speed: diff.speed,
    spawnTime: Date.now(),
    el: null // DOM element, created in render
  });
  state.lastSpawn = Date.now();
}
```

- [ ] **Step 2: Add update function (delta-time based)**

```javascript
function update(timestamp) {
  if (state.lastFrameTime === 0) state.lastFrameTime = timestamp;
  const dt = (timestamp - state.lastFrameTime) / 1000; // seconds
  state.lastFrameTime = timestamp;

  const playArea = document.getElementById('play-area');
  const bottomY = playArea.clientHeight;

  // Move commands down
  for (let i = state.commands.length - 1; i >= 0; i--) {
    const cmd = state.commands[i];
    cmd.y += cmd.speed * dt;

    // Hit bottom
    if (cmd.y >= bottomY) {
      state.lives--;
      if (cmd.el) cmd.el.remove();
      state.commands.splice(i, 1);
      flashScreen();
      if (state.lives <= 0) {
        endGame();
        return;
      }
    }
  }

  // Spawn new commands
  const elapsed = (Date.now() - state.startTime) / 1000;
  const diff = getDifficulty(elapsed);
  if (Date.now() - state.lastSpawn >= diff.interval) {
    spawnCommand();
  }
}
```

- [ ] **Step 3: Add render function**

```javascript
function render() {
  const playArea = document.getElementById('play-area');

  state.commands.forEach(cmd => {
    if (!cmd.el) {
      cmd.el = document.createElement('div');
      cmd.el.className = 'falling-command';
      cmd.el.textContent = cmd.text;
      playArea.appendChild(cmd.el);
    }
    cmd.el.style.left = cmd.x + 'px';
    cmd.el.style.top = cmd.y + 'px';

    // Highlight matching
    if (state.input && cmd.text.startsWith(state.input)) {
      cmd.el.innerHTML =
        '<span class="matched">' + cmd.text.slice(0, state.input.length) + '</span>' +
        cmd.text.slice(state.input.length);
    } else {
      cmd.el.textContent = cmd.text;
    }
  });

  // HUD
  document.getElementById('score').textContent = 'SCORE: ' + state.score;
  document.getElementById('lives').textContent = '♥'.repeat(state.lives) + '♡'.repeat(3 - state.lives);

  const elapsedMin = (Date.now() - state.startTime) / 60000;
  const wpm = elapsedMin > 0.05 ? Math.round((state.totalCharsTyped / 5) / elapsedMin) : 0;
  document.getElementById('wpm').textContent = 'WPM: ' + wpm;

  // Input display
  document.getElementById('user-input').textContent = state.input;
}
```

- [ ] **Step 4: Add game loop**

```javascript
function gameLoop(timestamp) {
  if (state.screen !== 'playing') return;
  update(timestamp);
  render();
  requestAnimationFrame(gameLoop);
}
```

- [ ] **Step 5: Verify in browser**

Temporarily call `startGame()` on load. Commands should fall from top to bottom at a steady speed regardless of monitor refresh rate.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add game loop with falling commands and delta-time movement"
```

---

### Task 4: Input handling + matching + destruction

**Files:**
- Modify: `index.html` (add to `<script>`)

- [ ] **Step 1: Add keyboard input handler**

```javascript
document.addEventListener('keydown', (e) => {
  if (state.screen === 'start' || state.screen === 'gameover') {
    if (e.key === 'Enter') startGame();
    return;
  }

  if (state.screen !== 'playing') return;

  if (e.key === 'Escape') {
    state.input = '';
    return;
  }

  if (e.key === 'Backspace') {
    state.input = state.input.slice(0, -1);
    return;
  }

  // Only printable characters
  if (e.key.length === 1) {
    state.input += e.key;
    state.totalCharsTyped++;
    checkMatch();
  }
});
```

- [ ] **Step 2: Add match checking logic**

```javascript
function checkMatch() {
  // Find exact match
  const matchIndex = state.commands.findIndex(cmd => cmd.text === state.input);
  if (matchIndex === -1) return;

  const cmd = state.commands[matchIndex];

  // Score calculation
  const timeTaken = (Date.now() - cmd.spawnTime) / 1000;
  let multiplier = 1.0;
  if (timeTaken <= 3) multiplier = 2.0;
  else if (timeTaken <= 5) multiplier = 1.5;

  state.score += Math.round(cmd.text.length * 10 * multiplier);
  state.commandsDestroyed++;

  // Destroy effect
  destroyCommand(cmd, matchIndex);

  // Clear input
  state.input = '';
}
```

- [ ] **Step 3: Add destroy effect**

```javascript
function destroyCommand(cmd, index) {
  if (cmd.el) {
    cmd.el.classList.add('destroyed');
    setTimeout(() => cmd.el.remove(), 300);
  }
  state.commands.splice(index, 1);
}
```

Add CSS for `.destroyed`:
```css
.destroyed {
  color: #00ff00 !important;
  text-shadow: 0 0 10px #00ff00, 0 0 20px #00ff00;
  animation: explode 0.3s forwards;
}
@keyframes explode {
  to { opacity: 0; transform: scale(1.5); }
}
```

- [ ] **Step 4: Add prefix highlight (closest-to-bottom priority)**

Update render to highlight the best match (highest Y among prefix matches):

```javascript
// In render(), before the forEach:
let bestMatch = null;
if (state.input) {
  const matches = state.commands.filter(c => c.text.startsWith(state.input));
  if (matches.length > 0) {
    bestMatch = matches.reduce((a, b) => a.y > b.y ? a : b);
  }
}
// In the forEach, only highlight bestMatch
```

- [ ] **Step 5: Verify in browser**

Type a falling command. Should see:
- Letters highlight as you type
- Command explodes on full match
- Score increases
- Backspace deletes, Escape clears

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add typing input, matching, scoring, and destroy effects"
```

---

### Task 5: Screen transitions + game flow

**Files:**
- Modify: `index.html` (add to `<script>`)

- [ ] **Step 1: Add startGame function**

```javascript
function startGame() {
  state.screen = 'playing';
  state.score = 0;
  state.lives = 3;
  state.commands = [];
  state.input = '';
  state.startTime = Date.now();
  state.lastSpawn = 0;
  state.totalCharsTyped = 0;
  state.commandsDestroyed = 0;
  state.lastFrameTime = 0;

  // Clear play area
  document.getElementById('play-area').innerHTML = '';

  // Show/hide screens
  document.getElementById('start-screen').classList.add('hidden');
  document.getElementById('gameover-screen').classList.add('hidden');
  document.getElementById('game-screen').classList.remove('hidden');

  requestAnimationFrame(gameLoop);
}
```

- [ ] **Step 2: Add endGame function**

```javascript
function endGame() {
  state.screen = 'gameover';

  // Clean up falling commands
  state.commands.forEach(cmd => { if (cmd.el) cmd.el.remove(); });
  state.commands = [];

  const elapsedMin = (Date.now() - state.startTime) / 60000;
  const wpm = elapsedMin > 0.05 ? Math.round((state.totalCharsTyped / 5) / elapsedMin) : 0;

  document.getElementById('game-screen').classList.add('hidden');
  document.getElementById('gameover-screen').classList.remove('hidden');
  document.getElementById('final-stats').innerHTML =
    `SCORE: ${state.score}<br>` +
    `WPM: ${wpm}<br>` +
    `COMMANDS DESTROYED: ${state.commandsDestroyed}<br>` +
    `TIME: ${Math.round((Date.now() - state.startTime) / 1000)}s`;
}
```

- [ ] **Step 3: Add flashScreen for life loss**

```javascript
function flashScreen() {
  const game = document.getElementById('game');
  game.classList.add('flash-red');
  setTimeout(() => game.classList.remove('flash-red'), 200);
}
```

CSS:
```css
.flash-red { box-shadow: inset 0 0 50px rgba(255, 0, 0, 0.5); }
```

- [ ] **Step 4: Verify full game flow**

1. Open in Chrome — see start screen
2. Press Enter — game starts, commands fall
3. Type commands to destroy them
4. Let 3 commands hit bottom — game over screen
5. Press Enter — restart works

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add screen transitions, game flow, and life loss flash"
```

---

### Task 6: Polish + final touches

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add CRT scanline overlay**

```css
#game::after {
  content: '';
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0.15) 0px,
    rgba(0, 0, 0, 0.15) 1px,
    transparent 1px,
    transparent 2px
  );
  pointer-events: none;
  z-index: 999;
}
```

- [ ] **Step 2: Add start screen ASCII art / boot effect**

Replace plain title with styled ASCII-ish text or add a boot sequence animation (typing out lines one by one with delays).

- [ ] **Step 3: Prevent default browser behavior on game keys**

In the keydown handler, add `e.preventDefault()` for Backspace, Space, and Escape to prevent browser default actions (back navigation, scroll, etc.).

- [ ] **Step 4: Final play-test**

Play through a full game checking:
- Commands don't spawn off-screen (bounds check works)
- Difficulty ramps up noticeably
- WPM displays correctly
- Score multiplier works (fast typing = higher score)
- Game over displays correct stats
- Restart works cleanly (no leftover DOM elements)

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add CRT effect, polish, and browser key handling"
```

---

## Summary

| Task | Description | Estimated Steps |
|------|-------------|----------------|
| 1 | HTML skeleton + retro CSS | 4 |
| 2 | Command data + game state | 4 |
| 3 | Game loop + falling commands | 6 |
| 4 | Input + matching + destruction | 6 |
| 5 | Screen transitions + game flow | 5 |
| 6 | Polish + final touches | 5 |
| **Total** | | **30 steps** |
