<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bias Sorter</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background-colour: #f8f9fa;
      colour: #212529;
      max-width: 750px;
      margin: 40px auto;
      padding: 0 20px;
      text-align: center;
    }
    h1 { margin-bottom: 5px; }
    .subtitle { colour: #6c757d; margin-bottom: 25px; }
    
    /* Category Selection Grid */
    .filter-box {
      background: #fff;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      margin-bottom: 20px;
    }
    .categories {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      margin: 15px 0;
    }
    .categories label {
      background: #e9ecef;
      padding: 8px 14px;
      border-radius: 20px;
      cursor: pointer;
      user-select: none;
      font-weight: 500;
    }
    .categories input { margin-right: 6px; }

    /* Buttons */
    button {
      background: #111;
      colour: #fff;
      border: none;
      padding: 12px 24px;
      font-size: 16px;
      border-radius: 8px;
      cursor: pointer;
      transition: opacity 0.2s;
    }
    button:hover { opacity: 0.85; }
    button.secondary {
      background: #e9ecef;
      colour: #212529;
      padding: 10px 18px;
      font-size: 14px;
    }
    button:disabled { opacity: 0.4; cursor: not-allowed; }

    /* Battle Arena */
    #battle-screen { display: none; }
    .progress-text { font-weight: 600; margin-bottom: 15px; colour: #495057; }
    .arena {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 20px;
      margin: 20px 0;
    }
    .card {
      background: #fff;
      border: 2px solid #dee2e6;
      border-radius: 12px;
      padding: 12px;
      width: 220px;
      cursor: pointer;
      transition: transform 0.15s, border-colour 0.15s;
    }
    .card:hover {
      transform: translateY(-4px);
      border-colour: #111;
    }
    .card img {
      width: 100%;
      height: 240px;
      object-fit: cover;
      border-radius: 8px;
      background: #eee;
    }
    .card-name {
      font-size: 18px;
      font-weight: 700;
      margin-top: 10px;
    }
    .card-group {
      font-size: 13px;
      colour: #6c757d;
    }
    .controls {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-top: 15px;
    }

    /* Results Table */
    #results-screen { display: none; }
    table {
      width: 100%;
      border-collapse: collapse;
      background: #fff;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      margin-top: 20px;
    }
    th, td {
      padding: 12px 15px;
      border-bottom: 1px solid #eee;
      text-align: left;
    }
    th { background: #111; colour: #fff; }
    .res-img {
      width: 45px;
      height: 45px;
      object-fit: cover;
      border-radius: 6px;
      vertical-align: middle;
      margin-right: 12px;
    }
  </style>
</head>
<body>

  <h1>Bias Sorter</h1>
  <p class="subtitle">Select the groups/categories you want to include, then click Start.</p>

  <!-- 1. SELECTION SCREEN -->
  <div id="setup-screen" class="filter-box">
    <div>
      <button type="button" class="secondary" onclick="toggleAll(true)">Select All</button>
      <button type="button" class="secondary" onclick="toggleAll(false)">Deselect All</button>
    </div>
    <div id="category-list" class="categories"></div>
    <button type="button" onclick="startSorter()">Start Sorting</button>
  </div>

  <!-- 2. BATTLE SCREEN -->
  <div id="battle-screen">
    <div class="progress-text" id="progress">Battle #1 — 0% sorted</div>
    <div class="arena">
      <div class="card" onclick="pick('left')">
        <img id="left-img" src="" alt="">
        <div class="card-name" id="left-name"></div>
        <div class="card-group" id="left-group"></div>
      </div>

      <div class="card" onclick="pick('right')">
        <img id="right-img" src="" alt="">
        <div class="card-name" id="right-name"></div>
        <div class="card-group" id="right-group"></div>
      </div>
    </div>
    <div class="controls">
      <button type="button" class="secondary" onclick="pick('tie')">I Like Both (Tie)</button>
      <button type="button" class="secondary" id="undo-btn" onclick="undo()" disabled>Undo</button>
      <button type="button" class="secondary" onclick="resetSorter()">Restart</button>
    </div>
  </div>

  <!-- 3. RESULTS SCREEN -->
  <div id="results-screen">
    <h2>Your Ranking</h2>
    <button type="button" class="secondary" onclick="resetSorter()">Sort Again</button>
    <table>
      <thead>
        <tr>
          <th style="width: 70px;">Rank</th>
          <th>Name</th>
          <th>Group</th>
        </tr>
      </thead>
      <tbody id="results-body"></tbody>
    </table>
  </div>

  <script>
    // ==========================================
    // 1. EDIT YOUR ITEMS & IMAGES HERE
    // ==========================================
    const itemsData = [
      { name: "Giselle (aespa)", group: "aespa", img: "https://i.pinimg.com/736x/f9/3e/f4/f93ef4d5616fbaad8bc11d7974157a2c.jpg" },
      { name: "Karina (aespa)", group: "aespa", img: "https://i.pinimg.com/736x/f2/e5/36/f2e53639cf463f51a2943c747e048f5a.jpg" },
      { name: "Winter (aespa)", group: "aespa", img: "https://i.pinimg.com/1200x/d8/a3/2b/d8a32bd77ad08fc4c85c76069b659e46.jpg" },
      { name: "Ningning (aespa)", group: "aespa", img: "https://i.pinimg.com/736x/88/15/56/8815562739e9413e0b7b0b05d3c009f3.jpg" },
      { name: "Baekhyun (EXO)", group: "EXO", img: "https://i.pinimg.com/736x/3c/d5/54/3cd5542228d808ddc8c626b8b53887d1.jpg" },
      { name: "Chen (EXO)", group: "EXO", img: "https://i.pinimg.com/736x/2a/1b/64/2a1b64d9cfe4a290ca57130defd24ed0.jpg" }
    ];

    // ==========================================
    // 2. SORTER ENGINE (MERGE SORT + TIES)
    // ==========================================
    let sortedLists = [];
    let leftList = [], rightList = [], mergedList = [];
    let leftIdx = 0, rightIdx = 0;
    let battleCount = 0;
    let totalBattlesEst = 0;
    let historyStack = [];

    // Build category checkboxes on load
    const categoryContainer = document.getElementById("category-list");
    const uniqueGroups = [...new Set(itemsData.map(item => item.group))];
    uniqueGroups.forEach(group => {aespa
      const label = document.createElement("group");
      label.innerHTML = `<input type="checkbox" value="${group}" checked> ${group}`;
      categoryContainer.appendChild(aespa);
       const categoryContainer = document.getElementById("category-list");
    const uniqueGroups = [...new Set(itemsData.map(item => item.group))];
    uniqueGroups.forEach(group => {EXO
      const label = document.createElement("group");
      label.innerHTML = `<input type="checkbox" value="${group}" checked> ${group}`;
      categoryContainer.appendChild(EXO);                                 
    });

 
    function toggleAll(checked) {
      document.querySelectorAll("#category-list input").forEach(cb => cb.checked = checked);
    }

    function startSorter() {
      const selectedGroups = Array.from(document.querySelectorAll("#category-list input:checked")).map(cb => cb.value);
      const filtered = itemsData.filter(item => selectedGroups.includes(item.group));

      if (filtered.length < 2) {
        alert("Please select at least 2 items to sort.");
        return;
      }

      // Shuffle items so matchups aren't predictable
      const shuffled = filtered.sort(() => Math.random() - 0.5);
      
      // Each item starts as an array of tied items: [[item1], [item2], ...]
      sortedLists = shuffled.map(item => [item]);
      battleCount = 0;
      historyStack = [];
      totalBattlesEst = Math.ceil(shuffled.length * Math.log2(shuffled.length));

      document.getElementById("setup-screen").style.display = "none";
      document.getElementById("results-screen").style.display = "none";
      document.getElementById("battle-screen").style.display = "block";

      nextPairToMerge();
    }

    function nextPairToMerge() {
      if (sortedLists.length <= 1) {
        showResults(sortedLists[0] || []);
        return;
      }
      leftList = sortedLists.shift();
      rightList = sortedLists.shift();
      mergedList = [];
      leftIdx = 0;
      rightIdx = 0;
      renderBattle();
    }

    function renderBattle() {
      if (leftIdx >= leftList.length) {
        mergedList.push(...rightList.slice(rightIdx));
        sortedLists.push(mergedList);
        nextPairToMerge();
        return;
      }
      if (rightIdx >= rightList.length) {
        mergedList.push(...leftList.slice(leftIdx));
        sortedLists.push(mergedList);
        nextPairToMerge();
        return;
      }

      const leftItem = leftList[leftIdx][0];
      const rightItem = rightList[rightIdx][0];

      document.getElementById("left-img").src = leftItem.img;
      document.getElementById("left-name").textContent = leftItem.name;
      document.getElementById("left-group").textContent = leftItem.group;

      document.getElementById("right-img").src = rightItem.img;
      document.getElementById("right-name").textContent = rightItem.name;
      document.getElementById("right-group").textContent = rightItem.group;

      const pct = Math.min(99, Math.round((battleCount / totalBattlesEst) * 100));
      document.getElementById("progress").textContent = `Battle #${battleCount + 1} — ${pct}% sorted`;
      document.getElementById("undo-btn").disabled = historyStack.length === 0;
    }

    function pick(choice) {
      // Save snapshot for Undo
      historyStack.push({
        sortedLists: JSON.parse(JSON.stringify(sortedLists)),
        leftList: JSON.parse(JSON.stringify(leftList)),
        rightList: JSON.parse(JSON.stringify(rightList)),
        mergedList: JSON.parse(JSON.stringify(mergedList)),
        leftIdx,
        rightIdx,
        battleCount
      });

      battleCount++;

      if (choice === "left") {
        mergedList.push(leftList[leftIdx]);
        leftIdx++;
      } else if (choice === "right") {
        mergedList.push(rightList[rightIdx]);
        rightIdx++;
      } else if (choice === "tie") {
        mergedList.push([...leftList[leftIdx], ...rightList[rightIdx]]);
        leftIdx++;
        rightIdx++;
      }

      renderBattle();
    }

    function undo() {
