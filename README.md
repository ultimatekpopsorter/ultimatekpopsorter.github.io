<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bias Sorter</title>
<style>
  :root {
    --bg: #f8f9fa;
    --card: #ffffff;
    --accent: #6c5ce7;
    --accent-hover: #5a4bd1;
    --text: #2d3436;
    --muted: #636e72;
    --border: #dfe6e9;
  }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: var(--bg);
    colour: var(--text);
    max-width: 720px;
    margin: 0 auto;
    padding: 20px;
    text-align: center;
  }
  h1 { margin-bottom: 5px; }
  p.subtitle { colour: var(--muted); margin-top: 0; margin-bottom: 24px; }

  /* Selection Screen */
  .filter-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 20px;
    text-align: left;
  }
  .filter-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    border-bottom: 1px solid var(--border);
    padding-bottom: 8px;
  }
  .filter-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 10px;
  }
  .filter-item {
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    font-size: 15px;
  }

  /* Buttons */
  button {
    background: var(--accent);
    colour: white;
    border: none;
    padding: 12px 24px;
    font-size: 16px;
    font-weight: 600;
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.15s;
  }
  button:hover { background: var(--accent-hover); }
  button.secondary {
    background: #e2e8f0;
    colour: var(--text);
    padding: 8px 14px;
    font-size: 14px;
  }
  button.secondary:hover { background: #cbd5e1; }

  /* Battle Arena */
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
    background: var(--accent);
    width: 0%;
    transition: width 0.2s;
  }
  .progress-text { font-size: 13px; colour: var(--muted); margin-bottom: 18px; }

  .battle-grid {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    gap: 14px;
    align-items: stretch;
  }
  .choice-card {
    background: var(--card);
    border: 2px solid var(--border);
    border-radius: 14px;
    padding: 14px;
    cursor: pointer;
    transition: transform 0.12s, border-colour 0.12s;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .choice-card:hover {
    transform: translateY(-3px);
    border-colour: var(--accent);
  }
  .choice-card img {
    width: 100%;
    max-width: 240px;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    border-radius: 10px;
    margin-bottom: 12px;
    background: #eee;
  }
  .choice-name { font-size: 18px; font-weight: 700; }
  .choice-group { font-size: 13px; colour: var(--muted); margin-top: 2px; }

  .mid-controls {
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 10px;
  }

  /* Results */
  .results-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 20px;
    text-align: left;
  }
  .result-row {
    display: flex;
    align-items: center;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px 14px;
    gap: 14px;
  }
  .rank-badge {
    font-weight: 800;
    font-size: 18px;
    min-width: 36px;
    colour: var(--accent);
  }
  .result-row img {
    width: 54px;
    height: 54px;
    border-radius: 8px;
    object-fit: cover;
  }
  .hidden { display: none; }

  @media (max-width: 600px) {
    .battle-grid { grid-template-columns: 1fr; }
    .mid-controls { flex-direction: row; }
  }
</style>
</head>
<body>

  <h1>Custom Bias Sorter</h1>
  <p class="subtitle">Select categories below, then pick your favorites head-to-head.</p>

  <!-- STEP 1: SELECTION SCREEN -->
  <div id="setup-screen">
    <div class="filter-box">
      <div class="filter-header">
        <strong>Filter by Group / Category</strong>
        <div>
          <button type="button" class="secondary" onclick="toggleAll(true)">Select All</button>
          <button type="button" class="secondary" onclick="toggleAll(false)">Clear</button>
        </div>
      </div>
      <div id="category-list" class="filter-grid"></div>
    </div>
    <button onclick="startSort()">Start Sorting</button>
  </div>

  <!-- STEP 2: BATTLE SCREEN -->
  <div id="battle-screen" class="hidden">
    <div class="progress-wrap"><div id="progress-bar" class="progress-bar"></div></div>
    <div id="progress-text" class="progress-text">Battle #1 — 0% sorted</div>

    <div class="battle-grid">
      <div class="choice-card" onclick="pick('left')">
        <img id="left-img" src="" alt="">
        <div id="left-name" class="choice-name"></div>
        <div id="left-group" class="choice-group"></div>
      </div>

      <div class="mid-controls">
        <button type="button" class="secondary" onclick="pick('tie')">Tie</button>
        <button type="button" class="secondary" id="undo-btn" onclick="undo()" disabled>Undo</button>
      </div>

      <div class="choice-card" onclick="pick('right')">
        <img id="right-img" src="" alt="">
        <div id="right-name" class="choice-name"></div>
        <div id="right-group" class="choice-group"></div>
      </div>
    </div>
  </div>

  <!-- STEP 3: RESULTS SCREEN -->
  <div id="result-screen" class="hidden">
    <h2>Your Final Ranking</h2>
    <button class="secondary" onclick="resetSorter()">Sort Again</button>
    <div id="results-list" class="results-list"></div>
  </div>

<script>
  // ==========================================
  // 1. EDIT YOUR ITEMS & IMAGE URLS HERE
  // ==========================================
  const ITEMS = [
    { name: "Option 1", group: "Group A", img: "https://picsum.photos" },
    { name: "Option 2", group: "Group A", img: "https://picsum.photos" },
    { name: "Option 3", group: "Group A", img: "https://picsum.photos" },
    { name: "Option 4", group: "Group B", img: "https://picsum.photos" },
    { name: "Option 5", group: "Group B", img: "https://picsum.photos" },
    { name: "Option 6", group: "Group C", img: "https://picsum.photos" }
  ];

  // Build category checkboxes automatically
  const categories = [...new Set(ITEMS.map(item => item.group))];
  const categoryContainer = document.getElementById("category-list");
  categories.forEach(cat => {
    const label = document.createElement("label");
    label.className = "filter-item";
    label.innerHTML = `<input type="checkbox" value="${cat}" checked> <span>${cat}</span>`;
    categoryContainer.appendChild(label);
  });

  function toggleAll(checked) {
    document.querySelectorAll("#category-list input").forEach(cb => cb.checked = checked);
  }

  // Merge-sort state variables
  let activeItems = [];
  let lists = [];
  let parentIndices = [];
  let leftIndex = 0, rightIndex = 0;
  let leftPtr = 0, rightPtr = 0;
  let merged = [];
  let history = [];
  let battleCount = 0;
  let totalSteps = 0;
  let completedSteps = 0;

  function shuffle(array) {
    for (let i = array.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [array[i], array[j]] = [array[j], array[i]];
    }
    return array;
  }

  function startSort() {
    const selectedGroups = Array.from(document.querySelectorAll("#category-list input:checked")).map(cb => cb.value);
    activeItems = shuffle(ITEMS.filter(item => selectedGroups.includes(item.group)));

    if (activeItems.length < 2) {
      alert("Please select at least 2 items to sort.");
      return;
    }

    // Initialize merge sort tree
    lists = activeItems.map((_, idx) => [idx]);
    parentIndices = [];
    let queue = lists.map((_, idx) => idx);
    totalSteps = 0;

    while (queue.length > 1) {
      let nextQueue = [];
      for (let i = 0; i < queue.length; i += 2) {
        if (i + 1 < queue.length) {
          let newIdx = lists.length;
          lists.push([]);
          parentIndices.push([queue[i], queue[i + 1], newIdx]);
          totalSteps += lists[queue[i]].length + lists[queue[i + 1]].length;
          nextQueue.push(newIdx);
        } else {
          nextQueue.push(queue[i]);
        }
      }
      queue = nextQueue;
    }

    // Fix totalSteps calculation dynamically
    totalSteps = Math.ceil(activeItems.length * Math.log2(activeItems.length));
    completedSteps = 0;
    battleCount = 1;
    history = [];

    document.getElementById("setup-screen").classList.add("hidden");
    document.getElementById("battle-screen").classList.remove("hidden");

    setupNextMerge();
  }

  function setupNextMerge() {
    if (parentIndices.length === 0) {
      showResults(lists[lists.length - 1]);
      return;
    }
    [leftIndex, rightIndex] = parentIndices[0];
    leftPtr = 0;
    rightPtr = 0;
    merged = [];
    renderBattle();
  }

  function renderBattle() {
    const leftList = lists[leftIndex];
    const rightList = lists[rightIndex];

    const leftItem = activeItems[leftList[leftPtr]];
    const rightItem = activeItems[rightList[rightPtr]];

    document.getElementById("left-img").src = leftItem.img;
    document.getElementById("left-name").textContent = leftItem.name;
    document.getElementById("left-group").textContent = leftItem.group;

    document.getElementById("right-img").src = rightItem.img;
    document.getElementById("right-name").textContent = rightItem.name;
    document.getElementById("right-group").textContent = rightItem.group;

    const pct = Math.min(99, Math.round((completedSteps / totalSteps) * 100));
    document.getElementById("progress-bar").style.width = pct + "%";
