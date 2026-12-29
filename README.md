<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Bias Sorter</title>
  <style>
    body { font-family: sans-serif; text-align: center; background: #f4f4f9; padding: 20px; }
    .battle-box { display: flex; justify-content: center; gap: 20px; margin: 30px auto; max-width: 600px; }
    .card {
      background: white; border: 2px solid #ddd; border-radius: 10px; padding: 15px;
      width: 200px; cursor: pointer; transition: 0.2s; box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    }
    .card:hover { border-colour: #6c5ce7; transform: translateY(-3px); }
    .card img { width: 150px; height: 150px; object-fit: cover; border-radius: 8px; margin-bottom: 10px; }
    .controls button { padding: 10px 20px; margin: 5px; font-size: 16px; cursor: pointer; border-radius: 5px; border: 1px solid #ccc; }
    table { margin: 20px auto; border-collapse: collapse; width: 350px; background: white; }
    th, td { border: 1px solid #ddd; padding: 10px; }
    th { background: #6c5ce7; colour: white; }
  </style>
</head>
<body>

  <h1>Bias Sorter</h1>
  <p> i cannot code for shit so this is gonna take a while for me to finish </p>
  <p> current groups: aespa, EXO, NCT, Red Velvet. can you tell i'm a stan lol </p>
  <p id="progress">Battle #1</p>

  <div id="battle-area" class="battle-box">
    <div class="card" id="left-card" onclick="pick('left')"></div>
    <div class="card" id="right-card" onclick="pick('right')"></div>
  </div>

  <div class="controls" id="controls">
    <button onclick="pick('tie')">idgaf</button>
    <button id="undo-btn" onclick="undo()" disabled>undo</button>
  </div>

  <div id="results"></div>

  <script>
    // 1. CUSTOMIZE YOUR ITEMS HERE
    const items = [
      { name: "Karina (aespa)", img: "https://i.pinimg.com/736x/5b/62/87/5b6287e4b8578e6f90a4cce24774157f.jpg" },
      { name: "Giselle (aespa)", img: "https://i.pinimg.com/736x/e0/dc/07/e0dc07367cc09eee7b7bcb62da8b2530.jpg" },
      { name: "Winter (aespa)", img: "https://i.pinimg.com/1200x/4e/4e/88/4e4e88adb8ef92742a855e3813210b6e.jpg" },
      { name: "Ningning (aespa)", img: "https://i.pinimg.com/736x/52/13/1f/52131ff1caf53b872582c9f45e2d8dc7.jpg" },
      { name: "Baekhyun (EXO)", img: "https://i.pinimg.com/1200x/72/91/3c/72913ce4c1311ba702be9a766967c129.jpg" },
      { name: "Chanyeol (EXO)", img: "https://i.pinimg.com/736x/7f/92/e4/7f92e4189f23a10bce354df341eb9fb4.jpg" },
      { name: "Chen (EXO)", img: "https://i.pinimg.com/736x/6a/43/b5/6a43b58821f5aebdeaef78325d3d5ea0.jpg" },
      { name: "D.O (EXO)", img: "https://i.pinimg.com/1200x/f9/d8/3c/f9d83ca414ef02cf3983de6c2a53efa9.jpg" }

    ];

    // 2. SORTING STATE & HISTORY FOR UNDO
    let state = {
      sublists: items.map(item => [item]), // Each item starts as a list of 1
      leftList: [],
      rightList: [],
      merged: [],
      battleCount: 1
    };
    let history = [];

    function nextPair() {
      // If currently merging two lists and both still have items, show next comparison
      if (state.leftList.length > 0 && state.rightList.length > 0) {
        renderBattle();
        return;
      }

      // Finish merging if one list ran out
      state.merged.push(...state.leftList, ...state.rightList);
      if (state.merged.length > 0) {
        state.sublists.push(state.merged);
        state.merged = [];
        state.leftList = [];
        state.rightList = [];
      }

      // Check if sorting is complete
      if (state.sublists.length <= 1) {
        showResults(state.sublists[0] || []);
        return;
      }

      // Pull the next two sublists to merge
      state.leftList = state.sublists.shift();
      state.rightList = state.sublists.shift();
      renderBattle();
    }

    function renderBattle() {
      document.getElementById("progress").innerText = `Battle #${state.battleCount}`;
      const leftItem = state.leftList[0];
      const rightItem = state.rightList[0];

      document.getElementById("left-card").innerHTML = `<img src="${leftItem.img}"><div><strong>${leftItem.name}</strong></div>`;
      document.getElementById("right-card").innerHTML = `<img src="${rightItem.img}"><div><strong>${rightItem.name}</strong></div>`;
      document.getElementById("undo-btn").disabled = history.length === 0;
    }

    function pick(choice) {
      // Save deep copy of state before modifying so Undo works
      history.push(JSON.parse(JSON.stringify(state)));

      if (choice === 'left') {
        state.merged.push(state.leftList.shift());
      } else if (choice === 'right') {
        state.merged.push(state.rightList.shift());
      } else if (choice === 'tie') {
        // Mark as tied and advance both
        const l = state.leftList.shift();
        const r = state.rightList.shift();
        r.tiedWithPrev = true;
        state.merged.push(l, r);
      }

      state.battleCount++;
      nextPair();
    }

    function undo() {
      if (history.length === 0) return;
      state = history.pop();
      renderBattle();
    }

    function showResults(finalList) {
      document.getElementById("battle-area").style.display = "none";
      document.getElementById("controls").style.display = "none";
      document.getElementById("progress").innerText = "Sorting Complete!";

      let rank = 1;
      let html = `<table><tr><th>Rank</th><th>Item</th></tr>`;
      finalList.forEach((item, index) => {
        if (index > 0 && !item.tiedWithPrev) rank = index + 1;
        html += `<tr><td>${rank}</td><td>${item.name}</td></tr>`;
      });
      html += `</table>`;
      document.getElementById("results").innerHTML = html;
    }

    // Start the sorter
    nextPair();
  </script>
</body>
</html>
