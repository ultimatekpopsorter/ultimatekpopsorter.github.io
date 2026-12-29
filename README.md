<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bias Sorter</title>
  <style>
    :root {
      --bg: #0f1115;
      --card: #181b22;
      --card-hover: #222630;
      --border: #2c313d;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --accent: #8b5cf6;
      --accent-hover: #7c3aed;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2rem 1rem;
    }

    h1 { font-size: 1.8rem; margin-bottom: 0.4rem; }
    .subtitle { color: var(--muted); font-size: 0.95rem; margin-bottom: 1.5rem; }

    /* Progress Bar */
    .progress-wrap {
      width: 100%;
      max-width: 640px;
      margin-bottom: 1.5rem;
    }
    .progress-info {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 0.4rem;
    }
    .progress-bar {
      width: 100%;
      height: 10px;
      background: var(--card);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border);
    }
    .progress-fill {
      height: 100%;
      width: 0%;
      background: var(--accent);
      transition: width 0.25s ease;
    }

    /* Battle Arena */
    .arena {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 1rem;
      align-items: center;
      width: 100%;
      max-width: 680px;
    }

    .card {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 16px;
      padding: 1rem;
      text-align: center;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease;
      user-select: none;
    }
    .card:hover {
      transform: translateY(-4px);
      border-color: var(--accent);
      background: var(--card-hover);
    }
    .card img {
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      border-radius: 10px;
      background: #252934;
      margin-bottom: 0.75rem;
    }
    .card .name {
      font-size: 1.1rem;
      font-weight: 700;
    }
    .card .group {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 0.2rem;
    }

    .mid-controls {
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    button {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 0.65rem 1rem;
      border-radius: 10px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease, border-color 0.15s ease;
    }
    button:hover:not(:disabled) {
      background: var(--card-hover);
      border-color: var(--accent);
    }
    button:disabled {
      opacity: 0.4;
      cursor: not-allowed;
    }
    button.primary {
      background: var(--accent);
      border-color: var(--accent);
    }
    button.primary:hover {
      background: var(--accent-hover);
    }

    /* Results */
    #results {
      display: none;
      width: 100%;
      max-width: 640px;
      flex-direction: column;
      gap: 1rem;
    }
    .podium {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0.75rem;
      margin-bottom: 0.5rem;
    }
    .podium-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 0.75rem;
      text-align: center;
    }
    .podium-item.rank-1 { border-color: #fbbf24; }
    .podium-item.rank-2 { border-color: #9ca3af; }
    .podium-item.rank-3 { border-color: #d97706; }
    .podium-item img {
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      border-radius: 8px;
      margin: 0.4rem 0;
    }
    .rank-badge {
      font-weight: 800;
      font-size: 0.9rem;
      color: var(--accent);
    }

    .result-table {
      width: 100%;
      border-collapse: collapse;
      background: var(--card);
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--border);
    }
    .result-table th, .result-table td {
      padding: 0.75rem 1rem;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }
    .result-table th {
      background: #14171d;
      color: var(--muted);
      font-size: 0.85rem;
    }
    .result-row-info {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }
    .result-row-info img {
      width: 40px;
      height: 40px;
      border-radius: 6px;
      object-fit: cover;
    }
    .actions {
      display: flex;
      gap: 0.75rem;
      justify-content: center;
      margin-top: 0.5rem;
    }

    @media (max-width: 600px) {
      .arena {
        grid-template-columns: 1fr 1fr;
      }
      .mid-controls {
        grid-column: span 2;
        flex-direction: row;
        justify-content: center;
      }
    }
  </style>
</head>
<body>

  <h1>Bias Sorter</h1>
  <p class="subtitle">Pick who you prefer in each matchup (or use Left/Right arrow keys)</p>

  <div class="progress-wrap" id="progress-wrap">
    <div class="progress-info">
      <span id="battle-num">Battle #1</span>
      <span id="progress-pct">0% sorted</span>
    </div>
    <div class="progress-bar">
      <div class="progress-fill" id="progress-fill"></div>
    </div>
  </div>

  <div class="arena" id="arena">
    <div class="card" id="left-card" onclick="choose('left')">
      <img id="left-img" src="" alt="" />
      <div class="name" id="left-name"></div>
      <div class="group" id="left-group"></div>
    </div>

    <div class="mid-controls">
      <button onclick="choose('tie')">Tie</button>
      <button id="undo-btn" onclick="undo()" disabled>Undo</button>
    </div>

    <div class="card" id="right-card" onclick="choose('right')">
      <img id="right-img" src="" alt="" />
      <div class="name" id="right-name"></div>
      <div class="group" id="right-group"></div>
    </div>
  </div>

  <div id="results">
    <div class="podium" id="podium"></div>
    <table class="result-table">
      <thead>
        <tr>
          <th style="width: 70px;">Rank</th>
          <th>Character</th>
        </tr>
      </thead>
      <tbody id="result-body"></tbody>
    </table>
    <div class="actions">
      <button class="primary" onclick="copyResults()">Copy Text Ranking</button>
      <button onclick="initSorter()">Restart</button>
    </div>
  </div>

  <script>
    // =========================================================
    // 1. ADD YOUR CHARACTERS & IMAGES HERE
    // =========================================================
    const characters = [
      { name: "Karina", group: "Aespa", img: "https://placehold.co" },
      { name: "Giselle", group: "Aespa", img: "https://placehold.co" },
      { name: "Character 3", group: "Series / Group B", img: "https://placehold.co" },
      { name: "Character 4", group: "Series / Group B", img: "https://placehold.co" },
      { name: "Character 5", group: "Series / Group C", img: "https://placehold.co" },
      { name: "Character 6", group: "Series / Group C", img: "https://placehold.co" }
    ];

    // =========================================================
    // 2. MERGE-SORT ENGINE (No edits needed below)
    // =========================================================
    let state = null;
    let history = [];

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function initSorter() {
      const shuffled = shuffle(characters.map((c, idx) => ({ ...c, id: idx })));
      // Each item starts as a sorted list of 1 item (ties are grouped inside sub-arrays)
      const queue = shuffled.map(item => [[item]]);
      const totalEstimated = Math.max(1, Math.ceil(characters.length * Math.log2(characters.length)));

      state = {
        queue,
        leftList: null,
        rightList: null,
        merged: [],
        battleCount: 0,
        totalEstimated,
        finished: false
      };
      history = [];

      document.getElementById("arena").style.display = "grid";
      document.getElementById("progress-wrap").style.display = "block";
      document.getElementById("results").style.display = "none";
      advancePair();
    }

    function advancePair() {
      while (true) {
        if (state.leftList && state.rightList) {
          if (state.leftList.length === 0) {
            state.merged.push(...state.rightList);
            state.queue.push(state.merged);
            state.leftList = null;
            state.rightList = null;
            state.merged = [];
          } else if (state.rightList.length === 0) {
            state.merged.push(...state.leftList);
            state.queue.push(state.merged);
            state.leftList = null;
            state.rightList = null;
            state.merged = [];
          } else {
            renderBattle();
            return;
          }
        }

        if (state.queue.length <= 1) {
          state.finished = true;
          renderResults();
          return;
        }

        state.leftList = state.queue.shift();
        state.rightList = state.queue.shift();
        state.merged = [];
      }
    }

    function choose(choice) {
      if (state.finished) return;
      history.push(JSON.stringify(state));

      if (choice === "left") {
        state.merged.push(state.leftList.shift());
        
} else if (choice === "right") {
state.merged.push(state.rightList.shift());
        
} else if (choice === "tie") {
const lGroup = state.leftList.shift();
const rGroup = state.rightList.shift();
state.merged.push([...lGroup, ...rGroup]);
}
state.battleCount++;
advancePair();
}
function undo() {
if (history.length === 0) return;
state = JSON.parse(history.pop());
renderBattle();
}
function renderBattle() {
const leftChar = state.leftList[0][0];
const rightChar = state.rightList[0][0];
document.getElementById("left-img").src = leftChar.img;
document.getElementById("left-name").textContent = leftChar.name;
document.getElementById("left-group").textContent = leftChar.group || "";
document.getElementById("right-img").src = rightChar.img;
document.getElementById("right-name").textContent = rightChar.name;
document.getElementById("right-group").textContent = rightChar.group || "";
const pct = Math.min(99, Math.round((state.battleCount / state.totalEstimated) * 100));
document.getElementById("battle-num").textContent = Battle #${state.battleCount + 1};
document.getElementById("progress-pct").textContent = ${pct}% sorted;
document.getElementById("progress-fill").style.width = ${pct}%;
document.getElementById("undo-btn").disabled = history.length === 0;
}
function renderResults() {
document.getElementById("arena").style.display = "none";
document.getElementById("progress-wrap").style.display = "none";
const resultsEl = document.getElementById("results");
resultsEl.style.display = "flex";
const rankedGroups = state.queue[0] || [];
const flatRanked = [];
let currentRank = 1;
rankedGroups.forEach(group => {
group.forEach(char => {
flatRanked.push({ rank: currentRank, ...char });
});
currentRank += group.length;
});
// Top 3 Podium
const podiumEl = document.getElementById("podium");
podiumEl.innerHTML = "";
flatRanked.slice(0, 3).forEach((item, idx) => {
podiumEl.innerHTML += <div class="podium-item rank-${idx + 1}"> <div class="rank-badge">#${item.rank}</div> <img src="${item.img}" alt="${item.name}" /> <div class="name">${item.name}</div> </div>;
});
// Full Table
const tbody = document.getElementById("result-body");
tbody.innerHTML = "";
flatRanked.forEach(item => {
tbody.innerHTML += `
#${item.rank}
`;
});
window._latestRanking = flatRanked;
}
function copyResults() {
if (!window._latestRanking) return;
const text = window._latestRanking
.map(item => ${item.rank}. ${item.name}${item.group ?  (${item.group}) : ""})
.join("\n");
navigator.clipboard.writeText(text).then(() => alert("Ranking copied to clipboard!"));
}
// Keyboard shortcuts: Left Arrow, Right Arrow, Down Arrow (Tie)
document.addEventListener("keydown", (e) => {
if (state.finished) return;
if (e.key === "ArrowLeft") choose("left");
if (e.key === "ArrowRight") choose("right");
if (e.key === "ArrowDown") choose("tie");
});
initSorter();
