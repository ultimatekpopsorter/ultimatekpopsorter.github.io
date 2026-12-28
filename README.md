
  
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ULTIMATE KPOP SORTER</title>
<style>
  :root {
    --bg: #f8f9fa;
    --card-bg: #ffffff;
    --primary: #6c5ce7;
    --primary-hover: #5b4bc4;
    --text: #2d3436;
    --border: #dfe6e9;
  }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background-colour: var(--bg);
    colour: var(--text);
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 20px;
    margin: 0;
  }
  h1 { margin-bottom: 5px; }
  p.subtitle { colour: #636e72; margin-top: 0; margin-bottom: 20px; }
  
  /* Battle Arena */
  #sorter-container {
    width: 100%;
    max-width: 650px;
    text-align: center;
  }
  .progress-bar-bg {
    width: 100%;
    height: 10px;
    background: var(--border);
    border-radius: 5px;
    overflow: hidden;
    margin-bottom: 8px;
  }
  #progress-fill {
    height: 100%;
    width: 0%;
    background: var(--primary);
    transition: width 0.2s ease;
  }
  #battle-counter { font-size: 0.9rem; colour: #636e72; margin-bottom: 20px; }

  .battle-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    margin-bottom: 16px;
  }
  .choice-card {
    background: var(--card-bg);
    border: 2px solid var(--border);
    border-radius: 12px;
    padding: 15px;
    cursor: pointer;
    transition: transform 0.15s, border-colour 0.15s, box-shadow 0.15s;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .choice-card:hover {
    border-colour: var(--primary);
    transform: translateY(-3px);
    box-shadow: 0 6px 15px rgba(0,0,0,0.08);
  }
  .choice-card img {
    width: 100%;
    max-width: 220px;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 12px;
    background: #eee;
  }
  .choice-card .name {
    font-weight: 700;
    font-size: 1.15rem;
  }

  /* Controls */
  .controls {
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-width: 300px;
    margin: 0 auto;
  }
  button {
    padding: 12px 18px;
    font-size: 1rem;
    font-weight: 600;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    background: var(--card-bg);
    border: 1px solid var(--border);
    colour: var(--text);
    transition: background 0.15s;
  }
  button:hover:not(:disabled) { background: #f1f2f6; }
  button:disabled { opacity: 0.4; cursor: not-allowed; }
  button.primary { background: var(--primary); colour: white; border: none; }
  button.primary:hover { background: var(--primary-hover); }

  /* Results Table */
  #results-container {
    display: none;
    width: 100%;
    max-width: 500px;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    background: var(--card-bg);
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05);
    margin-bottom: 20px;
  }
  th, td {
    padding: 12px 15px;
    text-align: left;
    border-bottom: 1px solid var(--border);
  }
  th { background: var(--primary); colour: white; }
  .result-item {
    display: flex;
    align-items: center;
    gap: 12px;
    font-weight: 600;
  }
  .result-item img {
    width: 45px;
    height: 45px;
    border-radius: 50%;
    object-fit: cover;
  }
</style>
</head>
<body>

  <h1>Bias Sorter</h1>
  <p class="subtitle">Click who you prefer to generate your ranking</p>

  <div id="sorter-container">
    <div class="progress-bar-bg"><div id="progress-fill"></div></div>
    <div id="battle-counter">Battle #1 — 0% sorted</div>

    <div class="battle-grid">
      <div class="choice-card" id="left-card" onclick="pick('left')">
        <img id="left-img" src="" alt="">
        <div class="name" id="left-name"></div>
      </div>
      <div class="choice-card" id="right-card" onclick="pick('right')">
        <img id="right-img" src="" alt="">
        <div class="name" id="right-name"></div>
      </div>
    </div>

    <div class="controls">
      <button onclick="pick('tie')">I Like Both (Tie)</button>
      <button id="undo-btn" onclick="undo()" disabled>↩ Undo Last Choice</button>
    </div>
  </div>

  <div id="results-container">
    <table>
      <thead>
        <tr>
          <th style="width: 60px;">Rank</th>
          <th>Member</th>
        </tr>
      </thead>
      <tbody id="results-body"></tbody>
    </table>
    <div class="controls">
      <button class="primary" onclick="initSorter()">Restart Sorter</button>
    </div>
  </div>

<script>
  // ==========================================
  // 1. CUSTOMIZE YOUR ITEMS & IMAGES HERE
  // ==========================================
  const itemsData = [
    { name: "Karina (aespa)", img: "https://i.pinimg.com/736x/f2/e5/36/f2e53639cf463f51a2943c747e048f5a.jpg" },
    { name: "Giselle (aespa)", img: "https://i.pinimg.com/736x/f9/3e/f4/f93ef4d5616fbaad8bc11d7974157a2c.jpg" },
    { name: "Winter (aespa)", img: "https://i.pinimg.com/1200x/d8/a3/2b/d8a32bd77ad08fc4c85c76069b659e46.jpg" },
    { name: "Ningning (aespa)", img: "https://i.pinimg.com/736x/88/15/56/8815562739e9413e0b7b0b05d3c009f3.jpg" },
    { name: "Baekhyun (EXO)", img: "https://i.pinimg.com/736x/3c/d5/54/3cd5542228d808ddc8c626b8b53887d1.jpg" },
    { name: "Chanyeol (EXO)", img: "https://i.pinimg.com/736x/7f/92/e4/7f92e4189f23a10bce354df341eb9fb4.jpg" },
    { name: "Chen (EXO)", img: "https://i.pinimg.com/736x/2a/1b/64/2a1b64d9cfe4a290ca57130defd24ed0.jpg" }
  ];

  // ==========================================
  // 2. MERGE-SORT ENGINE WITH UNDO SNAPSHOTS
  // ==========================================
  let list = [];
  let parent = [];
  let equal = [];
  let rec = [];
  let cmp1, cmp2, head1, head2, nrec;
  let totalSize, finishSize, battleNum;
  let historyStack = [];

  function initSorter() {
    document.getElementById("sorter-container").style.display = "block";
    document.getElementById("results-container").style.display = "none";

    // Shuffle initial array so matchups aren't identical every run
    let indices = itemsData.map((_, i) => i).sort(() => Math.random() - 0.5);

    list = [indices];
    parent = [-1];
    equal = new Array(itemsData.length + 1).fill(-1);
    rec = [];
    totalSize = 0;
    finishSize = 0;
    battleNum = 1;
    historyStack = [];

    // Build merge-sort tree
    let mid, i = 0;
    while (i < list.length) {
      if (list[i].length >= 2) {
        mid = Math.ceil(list[i].length / 2);
        list.push(list[i].slice(0, mid));
        totalSize += list[list.length - 1].length;
        parent.push(i);

        list.push(list[i].slice(mid));
        totalSize += list[list.length - 1].length;
        parent.push(i);
      }
      i++;
    }

    cmp1 = list.length - 2;
    cmp2 = list.length - 1;
    head1 = 0;
    head2 = 0;
    nrec = 0;

    updateUI();
  }

  function saveSnapshot() {
    historyStack.push(JSON.stringify({
      list, parent, equal, rec, cmp1, cmp2, head1, head2, nrec, finishSize, battleNum
    }));
  }

  function undo() {
    if (historyStack.length === 0) return;
    const prev = JSON.parse(historyStack.pop());
    list = prev.list;
    parent = prev.parent;
    equal = prev.equal;
    rec = prev.rec;
    cmp1 = prev.cmp1;
    cmp2 = prev.cmp2;
    head1 = prev.head1;
    head2 = prev.head2;
    nrec = prev.nrec;
    finishSize = prev.finishSize;
    battleNum = prev.battleNum;
    updateUI();
  }

  function pick(choice) {
    saveSnapshot();

    if (choice === 'left') {
      rec[nrec++] = list[cmp1][head1++];
      finishSize++;
      while (equal[rec[nrec - 1]] !== -1) {
        rec[nrec++] = list[cmp1][head1++];
        finishSize++;
      }
    } else if (choice === 'right') {
      rec[nrec++] = list[cmp2][head2++];
      finishSize++;
      while (equal[rec[nrec - 1]] !== -1) {
        rec[nrec++] = list[cmp2][head2++];
        finishSize++;
      }
    } else if (choice === 'tie') {
      rec[nrec++] = list[cmp1][head1++];
      finishSize++;
      while (equal[rec[nrec - 1]] !== -1) {
        rec[nrec++] = list[cmp1][head1++];
        finishSize++;
      }
      equal[rec[nrec - 1]] = list[cmp2][head2];
      rec[nrec++] = list[cmp2][head2++];
      finishSize++;
      while (equal[rec[nrec - 1]] !== -1) {
        rec[nrec++] = list[cmp2][head2++];
        finishSize++;
      }
    }

    // Drain remaining elements if one side finishes
    if (head1 < list[cmp1].length && head2 === list[cmp2].length) {
      while (head1 < list[cmp1].length) {
        rec[nrec++] = list[cmp1][head1++];
        finishSize++;
      }
    } else if (head1 === list[cmp1].length && head2 < list[cmp2].length) {
      while (head2 < list[cmp2].length) {
        rec[nrec++] = list[cmp2][head2++];
        finishSize++;
      }
    }

    // Move up the merge tree when both sublists are exhausted
    if (head1 === list[cmp1].length && head2 === list[cmp2].length) {
      for (let i = 0; i < list[cmp1].length + list[cmp2].length; i++) {
        list[parent[cmp1]][i] = rec[i];
      }
      list.pop();
      list.pop();
      cmp1 -= 2;
      cmp2 -= 2;
      head1 = 0;
      head2 = 0;
      nrec = 0;
      rec = [];
    }

    if (cmp1 < 0) {
      showResults();
    } else {
      battleNum++;
      updateUI();
    }
  }

  function updateUI() {
    const percent = Math.floor((finishSize * 100) / totalSize);
    document.getElementById("progress-fill").style.width = percent + "%";
    document.getElementById("battle-counter").innerText = `Battle #${battleNum} — ${percent}% sorted`;

    const leftItem = itemsData[list[cmp1][head1]];
    const rightItem = itemsData[list[cmp2][head2]];

    document.getElementById("left-img").src = leftItem.img;
    document.getElementById("left-name").innerText = leftItem.name;

    document.getElementById("right-img").src = rightItem.img;
    document.getElementById("right-name").innerText = rightItem.name;

    document.getElementById("undo-btn").disabled = historyStack.length === 0;
  }

  function showResults() {
    document.getElementById("sorter-container").style.display = "none";
    document.getElementById("results-container").style.display = "block";

    
  
