<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bias Sorter with Undo</title>
  <style>
    :root {
      --bg: #f4f6fb;
      --card: #ffffff;
      --primary: #6366f1;
      --primary-hover: #4f46e5;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * { box-sizing: border-box; }

    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      margin: 0;
      padding: 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
    }

    h1 { margin-bottom: 8px; text-align: center; }
    p.subtitle { color: var(--muted); margin-top: 0; margin-bottom: 24px; text-align: center; }

    .container {
      width: 100%;
      max-width: 720px;
      background: var(--card);
      padding: 24px;
      border-radius: 16px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.06);
    }

    /* Progress Bar */
    .progress-wrap {
      width: 100%;
      background: var(--border);
      height: 10px;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 8px;
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: var(--primary);
      transition: width 0.25s ease;
    }
    .progress-text {
      font-size: 0.85rem;
      color: var(--muted);
      text-align: right;
      margin-bottom: 20px;
    }

    /* Battle Arena */
    .arena {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 16px;
      align-items: center;
    }

    .choice-card {
      border: 2px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      text-align: center;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
      background: #fff;
      user-select: none;
    }

    .choice-card:hover {
      border-color: var(--primary);
      transform: translateY(-3px);
      box-shadow: 0 8px 18px rgba(99, 102, 241, 0.15);
    }

    .choice-card img {
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      border-radius: 10px;
      background: #e2e8f0;
      margin-bottom: 12px;
      display: block;
    }

    .choice-name {
      font-weight: 700;
      font-size: 1.1rem;
    }

    .mid-controls {
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: center;
    }

    button {
      border: none;
      border-radius: 10px;
      padding: 10px 16px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease, opacity 0.15s ease;
    }

    .btn-secondary {
      background: #e2e8f0;
      color: var(--text);
    }
    .btn-secondary:hover:not(:disabled) { background: #cbd5e1; }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }
    .btn-primary:hover { background: var(--primary-hover); }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .bottom-bar {
      margin-top: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Results Table */
    .results-list {
      list-style: none;
      padding: 0;
      margin: 16px 0;
    }

    .result-item {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
    }

    .rank-badge {
      font-weight: 800;
      width: 32px;
      text-align: center;
      color: var(--primary);
      font-size: 1.1rem;
    }

    .result-item img {
      width: 48px;
      height: 48px;
      border-radius: 8px;
      object-fit: cover;
    }

    .hidden { display: none; }

    @media (max-width: 600px) {
      .arena { grid-template-columns: 1fr; }
      .mid-controls { flex-direction: row; justify-content: center; }
    }
  </style>
</head>
<body>

  <h1>Bias Sorter</h1>
  <p class="subtitle">Pick who you prefer in each matchup to generate your ranking.</p>

  <div class="container">
    <!-- SORTER VIEW -->
    <div id="sorter-view">
      <div class="progress-wrap">
        <div class="progress-bar" id="progress-bar"></div>
      </div>
      <div class="progress-text" id="progress-text">Battle #1 — 0% sorted</div>

      <div class="arena">
        <div class="choice-card" id="left-card" onclick="vote('left')">
          <img id="left-img" src="" alt="" />
          <div class="choice-name" id="left-name"></div>
        </div>

        <div class="mid-controls">
          <button class="btn-secondary" onclick="vote('tie')">Tie</button>
          <button class="btn-secondary" id="undo-btn" onclick="undo()" disabled>↩ Undo</button>
        </div>

        <div class="choice-card" id="right-card" onclick="vote('right')">
          <img id="right-img" src="" alt="" />
          <div class="choice-name" id="right-name"></div>
        </div>
      </div>

      <div class="bottom-bar">
        <small style="color: var(--muted);">Tip: Use ← / → arrow keys, ↓ for Tie, Z for Undo</small>
        <button class="btn-secondary" onclick="initSorter()">Restart</button>
      </div>
    </div>

    <!-- RESULTS VIEW -->
    <div id="results-view" class="hidden">
      <h2>Your Final Ranking</h2>
      <ul class="results-list" id="results-list"></ul>
      <div style="display: flex; gap: 10px; margin-top: 16px;">
        <button class="btn-secondary" onclick="undoFromResults()">↩ Undo Last Pick</button>
        <button class="btn-primary" onclick="initSorter()">Sort Again</button>
      </div>
    </div>
  </div>

  <script>
    // 1. CUSTOMIZE YOUR ITEMS & IMAGES HERE
    const ITEMS = [
      { id: 1, name: "Member A", img: "https://picsum.photos" },
      { id: 2, name: "Member B", img: "https://picsum.photos" },
      { id: 3, name: "Member C", img: "https://picsum.photos" },
      { id: 4, name: "Member D", img: "https://picsum.photos" },
      { id: 5, name: "Member E", img: "https://picsum.photos" },
      { id: 6, name: "Member F", img: "https://picsum.photos" },
      { id: 7, name: "Member G", img: "https://picsum.photos" }
    ];

    // State variables
    let state = null;
    let historyStack = []; // Stores deep snapshots for the Undo button

    // Deep clone helper so history snapshots never mutate
    function clone(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    // Shuffle array so matchups start in random order
    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function initSorter() {
      historyStack = [];

      // Each item starts as a 1-element sorted group (arrays handle ties)
      // Example group: [ [item1], [item2, item3] ] -> item1 > (item2 == item3)
      const shuffled = shuffle(ITEMS);
      const initialQueue = shuffled.map(item => [[item]]);

      // Estimate total comparisons for progress bar: ~ N * log2(N)
      const totalSize = ITEMS.reduce((acc, _, i) => acc, 0);
      let estimatedTotal = 0;
      let sim = initialQueue.map(g => g.length);
      while (sim.length > 1) {
        const a = sim.shift();
        const b = sim.shift();
        estimatedTotal += (a + b - 1);
        sim.push(a + b);
      }

      state = {
        queue: initialQueue,      // Remaining sorted sublists to merge
        leftList: null,           // Current left sublist being merged
        rightList: null,          // Current right sublist being merged
        merged: [],               // Accumulator for current merge step
        leftIdx: 0,
        rightIdx: 0,
        battleNum: 1,
        completedComparisons: 0,
        estimatedTotal: Math.max(1, estimatedTotal),
        finished: false
      };

      prepareNextPair();
      render();
    }

    function prepareNextPair() {
      // If we are not actively merging two lists, pop the next two from queue
      while (!state.finished) {
        if (!state.leftList || !state.rightList) {
          if (state.queue.length <= 1) {
            state.finished = true;
            return;
          }
          state.leftList = state.queue.shift();
          state.rightList = state.queue.shift();
          state.merged = [];
          state.leftIdx = 0;
          state.rightIdx = 0;
        }

        // Check if either sublist is exhausted
        if (state.leftIdx >= state.leftList.length) {
          while (state.rightIdx < state.rightList.length) {
            state.merged.push(state.rightList[state.rightIdx++]);
          }
          state.queue.push(state.merged);
          state.leftList = null;
          state.rightList = null;
        } else if (state.rightIdx >= state.rightList.length) {
          while (state.leftIdx < state.leftList.length) {
            state.merged.push(state.leftList[state.leftIdx++]);
          }
          state.queue.push(state.merged);
          state.leftList = null;
          state.rightList = null;
        } else {
          // Both lists have items ready to compare
          return;
        }
      }
    }

    function vote(choice) {
      if (state.finished) return;

      // Save current state BEFORE applying the vote
      historyStack.push(clone(state));

      if (choice === 'left') {
        state.merged.push(state.leftList[state.leftIdx++]);
      } else if (choice === 'right') {
        state.merged.push(state.rightList[state.rightIdx++]);
      } else if (choice === 'tie') {
        // Combine tied groups into one rank bucket
        const combinedGroup = [
          ...state.leftList[state.leftIdx++],
          ...state.rightList[state.rightIdx++]
        ];
