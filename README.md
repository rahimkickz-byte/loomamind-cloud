# Snake
snake game begins with 1 player at a time. Snake must eat the red square s without getting out by running into square end of the board.
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>NEON SNAKE — Arcade Edition</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Press+Start+2P&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-cabinet: #090d16;
      --bg-panel: #111827;
      --neon-green: #39ff14;
      --neon-cyan: #22d3ee;
      --neon-amber: #fbbf24;
      --neon-pink: #f43f5e;
    }
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at 50% 15%, #172033 0%, #090d16 70%);
      color: #f8fafc;
      min-height: 100vh;
      margin: 0;
      overflow-x: hidden;
      touch-action: manipulation;
    }
    .arcade-font {
      font-family: 'Press Start 2P', monospace;
    }
    .crt-bezel {
      box-shadow:
        0 0 0 2px #1f2937,
        0 0 28px rgba(34, 211, 238, 0.14),
        inset 0 0 24px rgba(0, 0, 0, 0.85);
    }
    .scanlines {
      background: repeating-linear-gradient(
        to bottom,
        rgba(255, 255, 255, 0) 0px,
        rgba(255, 255, 255, 0) 2px,
        rgba(0, 0, 0, 0.14) 3px,
        rgba(0, 0, 0, 0.14) 4px
      );
      pointer-events: none;
    }
    .dpad-btn {
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }
    .dpad-btn:active {
      transform: scale(0.94);
    }
  </style>
</head>
<body class="flex flex-col items-center justify-center p-3 sm:p-5">
  <main class="w-full max-w-xl bg-slate-900/90 border border-slate-700/80 rounded-2xl p-3 sm:p-5 shadow-2xl">
    <!-- Top Marquee & Action Bar -->
    <header class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-800">
      <div class="flex items-center gap-2.5">
        <span class="inline-flex h-3 w-3 rounded-full bg-emerald-400 shadow-[0_0_10px_#34d399]"></span>
        <h1 class="arcade-font text-sm sm:text-base tracking-wider text-emerald-400">NEON SNAKE</h1>
      </div>
      <div class="flex items-center gap-2">
        <button
          id="coinBtn"
          type="button"
          class="px-2.5 py-1.5 rounded-lg bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/50 text-amber-300 text-xs font-semibold transition flex items-center gap-1.5 cursor-pointer"
          title="Insert Coin (C)"
        >
          <span>+1 CREDIT</span>
        </button>
        <button
          id="muteBtn"
          type="button"
          class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/70 text-slate-200 text-xs font-semibold transition cursor-pointer"
          aria-pressed="false"
        >
          SFX: ON
        </button>
        <button
          id="creditsModalBtn"
          type="button"
          class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/70 text-cyan-300 text-xs font-semibold transition cursor-pointer"
        >
          CREDITS
        </button>
      </div>
    </header>

    <!-- Arcade HUD -->
    <section class="grid grid-cols-4 gap-2 my-3 text-center">
      <div class="bg-slate-950/80 border border-slate-800 rounded-xl py-2 px-1.5">
        <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Score</div>
        <div id="scoreVal" class="arcade-font text-xs sm:text-sm text-emerald-400 mt-1">0000</div>
      </div>
      <div class="bg-slate-950/80 border border-slate-800 rounded-xl py-2 px-1.5">
        <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">High</div>
        <div id="highScoreVal" class="arcade-font text-xs sm:text-sm text-cyan-300 mt-1">0000</div>
      </div>
      <div class="bg-slate-950/80 border border-slate-800 rounded-xl py-2 px-1.5">
        <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Level</div>
        <div id="levelVal" class="arcade-font text-xs sm:text-sm text-purple-300 mt-1">01</div>
      </div>
      <div class="bg-slate-950/80 border border-amber-500/30 rounded-xl py-2 px-1.5">
        <div class="text-[10px] uppercase tracking-wider text-amber-300/80 font-semibold">Credits</div>
        <div id="creditsVal" class="arcade-font text-xs sm:text-sm text-amber-400 mt-1">03</div>
      </div>
    </section>

    <!-- Game Screen Container -->
    <section class="relative w-full aspect-square max-h-[62vh] mx-auto bg-slate-950 rounded-xl overflow-hidden crt-bezel">
      <canvas id="gameCanvas" class="block w-full h-full"></canvas>
      <div class="scanlines absolute inset-0"></div>

      <!-- Start / Pause / Game Over Overlay -->
      <div
        id="overlay"
        class="absolute inset-0 bg-slate-950/82 backdrop-blur-[2px] flex flex-col items-center justify-center p-5 text-center transition-opacity duration-200"
      >
        <p id="overlayTag" class="arcade-font text-[10px] text-cyan-400 tracking-widest mb-2">ARCADE EDITION</p>
        <h2 id="overlayTitle" class="arcade-font text-lg sm:text-2xl text-emerald-400 mb-3 leading-relaxed">
          READY PLAYER 1
        </h2>
        <p id="overlaySubtitle" class="text-xs sm:text-sm text-slate-300 max-w-xs mb-5 leading-relaxed">
          Use Arrow Keys, WASD, or the D-Pad below. Eat glowing fruit to grow and level up.
        </p>
        <div class="flex flex-wrap items-center justify-center gap-2.5">
          <button
            id="startBtn"
            type="button"
            class="arcade-font text-xs px-5 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 shadow-[0_0_18px_rgba(16,185,129,0.45)] transition cursor-pointer"
          >
            START (1 CREDIT)
          </button>
          <button
            id="overlayCoinBtn"
            type="button"
            class="hidden arcade-font text-xs px-4 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 shadow-[0_0_18px_rgba(251,191,36,0.4)] transition cursor-pointer"
          >
            INSERT COIN
          </button>
        </div>
        <p id="overlayHint" class="text-[11px] text-slate-400 mt-4">
          Press <kbd class="px-1.5 py-0.5 bg-slate-800 rounded border border-slate-700 text-slate-200">Enter</kbd> to start &bull;
          <kbd class="px-1.5 py-0.5 bg-slate-800 rounded border border-slate-700 text-slate-200">C</kbd> for coin
        </p>
      </div>
    </section>

    <!-- Bottom Controls: Action Buttons + Touch D-Pad -->
    <footer class="mt-3.5 flex flex-col sm:flex-row items-center justify-between gap-3">
      <div class="flex items-center gap-2 w-full sm:w-auto justify-center">
        <button
          id="pauseBtn"
          type="button"
          class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600/80 text-xs font-semibold text-slate-100 transition disabled:opacity-40 disabled:cursor-not-allowed cursor-pointer"
          disabled
        >
          PAUSE (P)
        </button>
        <button
          id="restartBtn"
          type="button"
          class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600/80 text-xs font-semibold text-slate-100 transition cursor-pointer"
        >
          NEW GAME
        </button>
      </div>

      <!-- On-Screen D-Pad for Mobile / Mouse -->
      <div class="grid grid-cols-3 gap-1.5 w-36 select-none" aria-label="Directional controls">
        <div></div>
        <button
          type="button"
          data-dir="UP"
          class="dpad-btn h-10 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/70 text-slate-100 font-bold text-sm flex items-center justify-center cursor-pointer"
          aria-label="Move Up"
        >&#9650;</button>
        <div></div>
        <button
          type="button"
          data-dir="LEFT"
          class="dpad-btn h-10 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/70 text-slate-100 font-bold text-sm flex items-center justify-center cursor-pointer"
          aria-label="Move Left"
        >&#9664;</button>
        <button
          type="button"
          data-dir="DOWN"
          class="dpad-btn h-10 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/70 text-slate-100 font-bold text-sm flex items-center justify-center cursor-pointer"
          aria-label="Move Down"
        >&#9660;</button>
        <button
          type="button"
          data-dir="RIGHT"
          class="dpad-btn h-10 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/70 text-slate-100 font-bold text-sm flex items-center justify-center cursor-pointer"
          aria-label="Move Right"
        >&#9654;</button>
      </div>
    </footer>
  </main>

  <!-- Credits & Controls Modal -->
  <div
    id="creditsModal"
    class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4"
    role="dialog"
    aria-modal="true"
    aria-labelledby="creditsModalTitle"
  >
    <div class="w-full max-w-md bg-slate-900 border border-slate-700 rounded-2xl p-5 shadow-2xl">
      <div class="flex items-center justify-between pb-3 border-b border-slate-800">
        <h3 id="creditsModalTitle" class="arcade-font text-xs sm:text-sm text-cyan-300">ARCADE CREDITS</h3>
        <button
          id="closeCreditsBtn"
          type="button"
          class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-semibold cursor-pointer"
        >
          CLOSE
        </button>
      </div>
      <div class="mt-4 space-y-3 text-xs sm:text-sm text-slate-300 leading-relaxed">
        <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-3">
          <div class="text-emerald-400 font-semibold mb-1">Game Info</div>
          <p><strong>NEON SNAKE — Arcade Edition</strong></p>
          <p class="text-slate-400 text-xs mt-1">Built with HTML5 Canvas, Tailwind CSS, and Web Audio API synthesized arcade sound effects.</p>
        </div>
        <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-3">
          <div class="text-amber-300 font-semibold mb-1">Coin &amp; Scoring Rules</div>
          <ul class="list-disc list-inside space-y-1 text-xs text-slate-300">
            <li>Each game costs <strong>1 Credit</strong> (starts with 3 credits).</li>
            <li>Press <strong>+1 CREDIT</strong> or <kbd class="px-1 bg-slate-800 rounded">C</kbd> anytime to add coins.</li>
            <li>Each fruit scores <strong>+10 pts</strong> (&times; level bonus every 50 pts).</li>
            <li>Speed increases automatically as your level climbs.</li>
          </ul>
        </div>
        <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-3">
          <div class="text-cyan-300 font-semibold mb-1">Controls</div>
          <p class="text-xs text-slate-300">
            <strong>Move:</strong> Arrow Keys, WASD, Swipe, or D-Pad &bull;
            <strong>Pause:</strong> P or Space &bull;
            <strong>Mute:</strong> M &bull;
            <strong>Coin:</strong> C
          </p>
        </div>
      </div>
    </div>
  </div>

  <script>
    (function () {
      const GRID_SIZE = 20;
      const BASE_TICK_MS = 140;
      const MIN_TICK_MS = 62;
      const STORAGE_HIGH_KEY = 'neon_snake_high_score_v1';
      const STORAGE_CREDITS_KEY = 'neon_snake_credits_v1';

      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');

      const scoreEl = document.getElementById('scoreVal');
      const highScoreEl = document.getElementById('highScoreVal');
      const levelEl = document.getElementById('levelVal');
      const creditsEl = document.getElementById('creditsVal');

      const overlay = document.getElementById('overlay');
      const overlayTag = document.getElementById('overlayTag');
      const overlayTitle = document.getElementById('overlayTitle');
      const overlaySubtitle = document.getElementById('overlaySubtitle');
      const startBtn = document.getElementById('startBtn');
      const overlayCoinBtn = document.getElementById('overlayCoinBtn');

      const coinBtn = document.getElementById('coinBtn');
      const muteBtn = document.getElementById('muteBtn');
      const pauseBtn = document.getElementById('pauseBtn');
      const restartBtn = document.getElementById('restartBtn');
      const creditsModalBtn = document.getElementById('creditsModalBtn');
      const creditsModal = document.getElementById('creditsModal');
      const closeCreditsBtn = document.getElementById('closeCreditsBtn');

      // Game State
      let snake = [];
      let direction = { x: 1, y: 0 };
      let inputQueue = [];
      let food = { x: 14, y: 10 };
      let score = 0;
      let highScore = 0;
      let credits = 3;
      let level = 1;
      let status = 'IDLE'; // IDLE | PLAYING | PAUSED | GAMEOVER
      let tickTimer = null;
      let muted = false;
      let audioCtx = null;
      let touchStart = null;

      // Safe localStorage helpers
      function loadStorage(key, fallback) {
        try {
          const v = localStorage.getItem(key);
          if (v !== null) {
            const parsed = parseInt(v, 10);
            if (!Number.isNaN(parsed) && parsed >= 0) return parsed;
          }
        } catch (e) {}
        return fallback;
      }

      function saveStorage(key, value) {
        try {
          localStorage.setItem(key, String(value));
        } catch (e) {}
      }

      // Web Audio API Arcade Synthesizer
      function ensureAudio() {
        if (muted) return null;
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (AudioContextClass) {
            audioCtx = new AudioContextClass();
          }
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume().catch(function () {});
        }
        return audioCtx;
      }

      function playTone(freq, duration, type, delay, gainVal) {
        const ac = ensureAudio();
        if (!ac || muted) return;
        const now = ac.currentTime + (delay || 0);
        const osc = ac.createOscillator();
        const gain = ac.createGain();
        osc.type = type || 'square';
        osc.frequency.setValueAtTime(freq, now);
        gain.gain.setValueAtTime(gainVal || 0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
        osc.connect(gain);
        gain.connect(ac.destination);
        osc.start(now);
        osc.stop(now + duration);
      }

      function sfxCoin() {
        playTone(987.77, 0.07, 'square', 0, 0.08);
        playTone(1318.51, 0.18, 'square', 0.07, 0.08);
      }

      function sfxEat() {
        playTone(523.25, 0.06, 'square', 0, 0.07);
        playTone(783.99, 0.08, 'square', 0.05, 0.07);
      }

      function sfxLevelUp() {
        playTone(523.25, 0.07, 'triangle', 0, 0.1);
        playTone(659.25, 0.07, 'triangle', 0.07, 0.1);
        playTone(783.99, 0.07, 'triangle', 0.14, 0.1);
        playTone(1046.5, 0.16, 'triangle', 0.21, 0.1);
      }

      function sfxGameOver() {
        playTone(392.0, 0.12, 'sawtooth', 0, 0.08);
        playTone(329.63, 0.12, 'sawtooth', 0.12, 0.08);
        playTone(261.63, 0.14, 'sawtooth', 0.24, 0.08);
        playTone(196.0, 0.28, 'sawtooth', 0.38, 0.08);
      }

      function padNum(n, digits) {
        return String(Math.max(0, n)).padStart(digits, '0');
      }

      function updateHUD() {
        scoreEl.textContent = padNum(score, 4);
        highScoreEl.textContent = padNum(highScore, 4);
        levelEl.textContent = padNum(level, 2);
        creditsEl.textContent = padNum(credits, 2);
        pauseBtn.disabled = status !== 'PLAYING' && status !== 'PAUSED';
        pauseBtn.textContent = status === 'PAUSED' ? 'RESUME (P)' : 'PAUSE (P)';
      }

      function resetBoardState() {
        snake = [
          { x: 8, y: 10 },
          { x: 7, y: 10 },
          { x: 6, y: 10 }
        ];
        direction = { x: 1, y: 0 };
        inputQueue = [];
        score = 0;
        level = 1;
        spawnFood();
        updateHUD();
        draw();
      }

      function spawnFood() {
        const occupied = new Set(snake.map(function (seg) {
          return seg.x + ',' + seg.y;
        }));
        const freeCells = [];
        for (let y = 0; y < GRID_SIZE; y++) {
          for (let x = 0; x < GRID_SIZE; x++) {
            if (!occupied.has(x + ',' + y)) {
              freeCells.push({ x: x, y: y });
            }
          }
        }
        if (freeCells.length > 0) {
          food = freeCells[Math.floor(Math.random() * freeCells.length)];
        }
      }

      function getTickMs() {
        return Math.max(MIN_TICK_MS, BASE_TICK_MS - (level - 1) * 10);
      }

      function clearLoop() {
        if (tickTimer !== null) {
          clearInterval(tickTimer);
          tickTimer = null;
        }
      }

      function startLoop() {
        clearLoop();
        tickTimer = setInterval(step, getTickMs());
      }

      function showOverlay(mode) {
        overlay.classList.remove('hidden');
        if (mode === 'IDLE') {
          overlayTag.textContent = 'ARCADE EDITION';
          overlayTitle.textContent = 'READY PLAYER 1';
          overlayTitle.className = 'arcade-font text-lg sm:text-2xl text-emerald-400 mb-3 leading-relaxed';
          overlaySubtitle.textContent = 'Use Arrow Keys, WASD, or the D-Pad below. Eat glowing fruit to grow and level up.';
          updateStartOverlayButtons();
        } else if (mode === 'PAUSED') {
          overlayTag.textContent = 'GAME PAUSED';
          overlayTitle.textContent = 'PAUSED';
          overlayTitle.className = 'arcade-font text-lg sm:text-2xl text-cyan-300 mb-3 leading-relaxed';
          overlaySubtitle.textContent = 'Take a breather. Press Resume or P when you are ready to jump back in.';
          startBtn.textContent = 'RESUME';
          startBtn.classList.remove('hidden');
          overlayCoinBtn.classList.add('hidden');
        } else if (mode === 'GAMEOVER') {
          overlayTag.textContent = credits > 0 ? 'CONTINUE?' : 'NO CREDITS LEFT';
          overlayTitle.textContent = 'GAME OVER';
          overlayTitle.className = 'arcade-font text-lg sm:text-2xl text-rose-400 mb-3 leading-relaxed';
          overlaySubtitle.textContent =
            'Final Score: ' + score + (score >= highScore && score > 0 ? ' (NEW HIGH SCORE!)' : '') +
            (credits === 0 ? ' — Insert a coin to play again.' : '');
          updateStartOverlayButtons();
        }
      }

      function updateStartOverlayButtons() {
        if (credits > 0) {
          startBtn.textContent = status === 'GAMEOVER' ? 'PLAY AGAIN (1 CREDIT)' : 'START (1 CREDIT)';
          startBtn.classList.remove('hidden');
          overlayCoinBtn.classList.add('hidden');
        } else {
          startBtn.classList.add('hidden');
          overlayCoinBtn.classList.remove('hidden');
        }
      }

      function hideOverlay() {
        overlay.classList.add('hidden');
      }

      function insertCoin() {
        ensureAudio();
        credits += 1;
        saveStorage(STORAGE_CREDITS_KEY, credits);
        sfxCoin();
        updateHUD();
        if (status === 'IDLE' || status === 'GAMEOVER') {
          updateStartOverlayButtons();
          if (status === 'GAMEOVER') {
            overlayTag.textContent = 'CREDIT ADDED!';
            overlaySubtitle.textContent = 'Final Score: ' + score + ' — Ready for another run.';
          }
        }
      }

      function startGame() {
        ensureAudio();
        if (status === 'PAUSED') {
          status = 'PLAYING';
          hideOverlay();
          updateHUD();
          startLoop();
          return;
        }
        if (credits <= 0) {
          showOverlay(status === 'GAMEOVER' ? 'GAMEOVER' : 'IDLE');
          return;
        }
        credits -= 1;
        saveStorage(STORAGE_CREDITS_KEY, credits);
        resetBoardState();
        status = 'PLAYING';
        hideOverlay();
        updateHUD();
        sfxCoin();
        startLoop();
      }

      function togglePause() {
        if (status === 'PLAYING') {
          status = 'PAUSED';
          clearLoop();
          updateHUD();
          showOverlay('PAUSED');
        } else if (status === 'PAUSED') {
          status = 'PLAYING';
          hideOverlay();
          updateHUD();
          startLoop();
        }
      }

      function endGame() {
        clearLoop();
        status = 'GAMEOVER';
        sfxGameOver();
        if (score > highScore) {
          highScore = score;
          saveStorage(STORAGE_HIGH_KEY, highScore);
        }
        updateHUD();
        showOverlay('GAMEOVER');
      }

      function queueDirection(dirName) {
        if (status !== 'PLAYING') return;
        const map = {
          UP: { x: 0, y: -1 },
          DOWN: { x: 0, y: 1 },
          LEFT: { x: -1, y: 0 },
          RIGHT: { x: 1, y: 0 }
        };
        const next = map[dirName];
        if (!next) return;
        const lastPlanned = inputQueue.length > 0 ? inputQueue[inputQueue.length - 1] : direction;
        // Prevent 180-degree reversal or duplicate direction
        if (lastPlanned.x + next.x === 0 && lastPlanned.y + next.y === 0) return;
        if (lastPlanned.x === next.x && lastPlanned.y === next.y) return;
        if (inputQueue.length < 2) {
          inputQueue.push(next);
        }
      }

      function step() {
        if (status !== 'PLAYING') return;

        if (inputQueue.length > 0) {
          direction = inputQueue.shift();
        }

        const head = snake[0];
        const nextHead = { x: head.x + direction.x, y: head.y + direction.y };

        // Wall collision
        if (
          nextHead.x < 0 ||
          nextHead.x >= GRID_SIZE ||
          nextHead.y < 0 ||
          nextHead.y >= GRID_SIZE
        ) {
          endGame();
          return;
        }

        const willEat = nextHead.x === food.x && nextHead.y === food.y;
        const bodyToCheck = willEat ? snake : snake.slice(0, snake.length - 1);

        // Self collision
        for (let i = 0; i < bodyToCheck.length; i++) {
          if (bodyToCheck[i].x === nextHead.x && bodyToCheck[i].y === nextHead.y) {
            endGame();
            return;
          }
        }

        snake.unshift(nextHead);

        if (willEat) {
          score += 10 * level;
          if (score > highScore) {
            highScore = score;
            saveStorage(STORAGE_HIGH_KEY, highScore);
          }
          const newLevel = Math.floor(snake.length / 5) + 1;
          if (newLevel > level) {
            level = newLevel;
            sfxLevelUp();
            startLoop();
          } else {
            sfxEat();
          }
          spawnFood();
          updateHUD();
        } else {
          snake.pop();
        }

        draw();
      }

      function resizeCanvas() {
        const rect = canvas.parentElement.getBoundingClientRect();
        const size = Math.max(200, Math.floor(Math.min(rect.width, rect.height)));
        const dpr = window.devicePixelRatio || 1;
        canvas.width = size * dpr;
        canvas.height = size * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        draw();
      }

      function draw() {
        const size = canvas.clientWidth || 300;
        const cell = size / GRID_SIZE;

        // Background
        ctx.fillStyle = '#070b14';
        ctx.fillRect(0, 0, size, size);

        // Subtle grid
        ctx.strokeStyle = 'rgba(30, 41, 59, 0.55)';
        ctx.lineWidth = 1;
        for (let i = 1; i < GRID_SIZE; i++) {
          const p = Math.floor(i * cell) + 0.5;
          ctx.beginPath();
          ctx.moveTo(p, 0);
          ctx.lineTo(p, size);
          ctx.stroke();

          ctx.beginPath();
          ctx.moveTo(0, p);
          ctx.lineTo(size, p);
          ctx.stroke();
        }

        // Draw Food (glowing arcade fruit)
        const fx = food.x * cell + cell / 2;
        const fy = food.y * cell + cell / 2;
        const fr = cell * 0.34;
        ctx.save();
        ctx.shadowColor = '#f43f5e';
        ctx.shadowBlur = 12;
        ctx.fillStyle = '#fb7185';
        ctx.beginPath();
        ctx.arc(fx, fy, fr, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#ffe4e6';
        ctx.beginPath();
        ctx.arc(fx - fr * 0.28, fy - fr * 0.28, fr * 0.28, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();

        // Draw Snake
        for (let i = snake.length - 1; i >= 0; i--) {
          const seg = snake[i];
          const x = seg.x * cell + 1.5;
          const y = seg.y * cell + 1.5;
          const w = Math.max(4, cell - 3);
          const isHead = i === 0;

          ctx.save();
          if (isHead) {
            ctx.shadowColor = '#39ff14';
            ctx.shadowBlur = 10;
            ctx.fillStyle = '#4ade80';
          } else {
            const fade = Math.max(0.45, 1 - i / (snake.length + 6));
            ctx.fillStyle = 'rgba(34, 197, 94, ' + fade.toFixed(2) + ')';
          }

          const radius = Math.min(6, w * 0.28);
          ctx.beginPath();
          ctx.roundRect(x, y, w, w, radius);
          ctx.fill();

          // Eyes on head
          if (isHead) {
            ctx.shadowBlur = 0;
            ctx.fillStyle = '#052e16';
            const eyeR = Math.max(1.4, w * 0.11);
            let ex1 = x + w * 0.68;
            let ey1 = y + w * 0.28;
            let ex2 = x + w * 0.68;
            let ey2 = y + w * 0.72;
            if (direction.x === -1) {
              ex1 = x + w * 0.32;
              ex2 = x + w * 0.32;
            } else if (direction.y === -1) {
              ex1 = x + w * 0.28;
              ey1 = y + w * 0.32;
              ex2 = x + w * 0.72;
              ey2 = y + w * 0.32;
            } else if (direction.y === 1) {
              ex1 = x + w * 0.28;
              ey1 = y + w * 0.68;
              ex2 = x + w * 0.72;
              ey2 = y + w * 0.68;
            }
            ctx.beginPath();
            ctx.arc(ex1, ey1, eyeR, 0, Math.PI * 2);
            ctx.arc(ex2, ey2, eyeR, 0, Math.PI * 2);
            ctx.fill();
          }
          ctx.restore();
        }
      }

      function toggleMute() {
        muted = !muted;
        muteBtn.textContent = muted ? 'SFX: OFF' : 'SFX: ON';
        muteBtn.setAttribute('aria-pressed', String(muted));
        if (!muted) {
          ensureAudio();
          playTone(660, 0.06, 'square', 0, 0.05);
        }
      }

      // Event Listeners
      startBtn.addEventListener('click', startGame);
      overlayCoinBtn.addEventListener('click', insertCoin);
      coinBtn.addEventListener('click', insertCoin);
      pauseBtn.addEventListener('click', togglePause);
      muteBtn.addEventListener('click', toggleMute);

      restartBtn.addEventListener('click', function () {
        if (status === 'PLAYING' || status === 'PAUSED') {
          clearLoop();
        }
        status = 'IDLE';
        startGame();
      });

      creditsModalBtn.addEventListener('click', function () {
        creditsModal.classList.remove('hidden');
      });

      closeCreditsBtn.addEventListener('click', function () {
        creditsModal.classList.add('hidden');
      });

      creditsModal.addEventListener('click', function (e) {
        if (e.target === creditsModal) {
          creditsModal.classList.add('hidden');
        }
      });

      document.querySelectorAll('.dpad-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          queueDirection(btn.getAttribute('data-dir'));
        });
      });

      // Touch swipe on canvas
      canvas.addEventListener('touchstart', function (e) {
        if (e.touches.length > 0) {
          touchStart = { x: e.touches[0].clientX, y: e.touches[0].clientY };
        }
      }, { passive: true });

      canvas.addEventListener('touchend', function (e) {
        if (!touchStart || e.changedTouches.length === 0) return;
        const dx = e.changedTouches[0].clientX - touchStart.x;
        const dy = e.changedTouches[0].clientY - touchStart.y;
        touchStart = null;
        if (Math.abs(dx) < 18 && Math.abs(dy) < 18) return;
        if (Math.abs(dx) > Math.abs(dy)) {
          queueDirection(dx > 0 ? 'RIGHT' : 'LEFT');
        } else {
          queueDirection(dy > 0 ? 'DOWN' : 'UP');
        }
      }, { passive: true });

      // Keyboard controls
      window.addEventListener('keydown', function (e) {
        const key = e.key;
        if (!creditsModal.classList.contains('hidden')) {
          if (key === 'Escape') creditsModal.classList.add('hidden');
          return;
        }
        if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(key)) {
          e.preventDefault();
        }
        if (key === 'ArrowUp' || key === 'w' || key === 'W') {
          queueDirection('UP');
        } else if (key === 'ArrowDown' || key === 's' || key === 'S') {
          queueDirection('DOWN');
        } else if (key === 'ArrowLeft' || key === 'a' || key === 'A') {
          queueDirection('LEFT');
        } else if (key === 'ArrowRight' || key === 'd' || key === 'D') {
          queueDirection('RIGHT');
        } else if (key === 'p' || key === 'P' || key === ' ') {
          if (status === 'PLAYING' || status === 'PAUSED') togglePause();
        } else if (key === 'Enter') {
          if (status === 'IDLE' || status === 'GAMEOVER' || status === 'PAUSED') startGame();
        } else if (key === 'c' || key === 'C') {
          insertCoin();
        } else if (key === 'm' || key === 'M') {
          toggleMute();
        }
      });

      window.addEventListener('resize', resizeCanvas);

      window.onload = function () {
        highScore = loadStorage(STORAGE_HIGH_KEY, 0);
        credits = loadStorage(STORAGE_CREDITS_KEY, 3);
        resetBoardState();
        resizeCanvas();
        showOverlay('IDLE');
      };
    })();
  </script>
</body>
</html>
```