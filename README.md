
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>K-Pop Sorter</title>
  <style>
    body { background: #7afacd; font-family: sans-serif; text-align: center; max-width: 600px; margin: 40px auto; }
    .battle { display: flex; justify-content: center; gap: 20px; margin: 30px 0; }
    button { padding: 20px 30px; font-size: 18px; cursor: pointer; border-radius: 8px; border: 1px solid #ccc; }
    button:hover { background-colour: #ff0002; }
    .mid-btns button { padding: 10px 15px; font-size: 14px; }
    table { width: 100%; border-collapse: collapse; margin-top: 20px; }
    th, td { border: 1px solid #ddd; padding: 8px; }
  </style>
</head>
<body>

  <h2>ULTIMATE KPOP SORTER</h2>
  <p> hi chat idk how to code so this is gonna take a while. i need to learn how to add a FACKING undo button </p>
  <p id="progress">Battle #1</p>

  <div id="sorter-box">
    <div class="battle">
      <button id="left-btn" onclick="choose('left')"></button>
      <button id="right-btn" onclick="choose('right')"></button>
    </div>
    <div class="mid-btns">
      <button onclick="choose('tie')">Tie / Like Both</button>
    </div>
  </div>

  <div id="results-box" style="display:none;">
    <h3>Final Ranking</h3>
    <table id="results-table">
      <tr><th>Rank</th><th>Name</th></tr>
    </table>
  </div>

  <script>
    // EDIT YOUR LIST HERE:
    const items = [
        "<img width=\"100px\" src=\"https://i.pinimg.com/736x/f9/3e/f4/f93ef4d5616fbaad8bc11d7974157a2c.jpg"><br/>Karina(aespa)",
      "<img width=\"100px\" src=\"https://i.pinimg.com/736x/f2/e5/36/f2e53639cf463f51a2943c747e048f5a.jpg"><br/>Giselle(aespa)",
      "Winter (aespa)",
      "Ningning (aespa)",
      "Baekhyun (EXO)",
      "Chanyeol (EXO)",
      "Chen (EXO)",
      "D.O. (EXO)",
      "Kai (EXO)",
      "Lay (EXO)",
      "Suho (EXO)",
      "Sehun (EXO)",
      "Xiumin (EXO)",
      "Taeyong (NCT)",
      "Johnny (NCT)",
      "Yuta (NCT)",
      "Kun (NCT)",
      "Doyoung (NCT)",
      "Ten (NCT)",
      "Jaehyun (NCT)",
      "Jungwoo (NCT)",
      "Xiaojun (NCT)",
      "Hendery (NCT)",
      "Renjun (NCT)",
      "Jeno (NCT)",
      "Haechan (NCT)",
      "Jaemin (NCT)",
      "Yangyang (NCT)",
      "Chenle (NCT)",
      "Jisung (NCT)",
      "Irene (Red Velvet)",
      "Seulgi (Red Velvet)",
      "Wendy (Red Velvet)",
      "Joy (Red Velvet)",
      "Yeri (Red Velvet)",
      "Shotaro (Riize)",
      "Sungchan (Riize)",
      "Wonbin (Riize)",
      "Sohee (Riize)",
      "Anton (Riize)",
      "Eunseok (Riize)",
      "Jiwoo (Hearts2Hearts)",
      "Carmen (Hearts2Hearts)",
      "Stella (Heart2sHearts)",
      "A-na (Hearts2hearts)",
      "Yuha (Hearts2hearts)",
      "Juun (Hearts2hearts)",
      "Ian (Hearts2hearts)",
      "Ye-on (Hearts2hearts)",
      "Winwin",
      "Xnghan",
      
      
      
    ];

    // Merge-sort pairwise comparison logic
    let lists = items.map(item => [item]);
    let nextLists = [];
    let leftList = [], rightList = [], merged = [];
    let leftIdx = 0, rightIdx = 0, battleCount = 1;

    function setupNextPair() {
      if (lists.length <= 1) {
        if (nextLists.length === 0) {
          showResults(lists[0] || []);
          return;
        }
        if (lists.length === 1) nextLists.push(lists[0]);
        lists = nextLists;
        nextLists = [];
        if (lists.length === 1) {
          showResults(lists[0]);
          return;
        }
      }
      leftList = lists.shift();
      rightList = lists.shift();
      merged = [];
      leftIdx = 0;
      rightIdx = 0;
      updateButtons();
    }

    function updateButtons() {
      document.getElementById("progress").innerText = `Battle #${battleCount}`;
      document.getElementById("left-btn").innerText = leftList[leftIdx];
      document.getElementById("right-btn").innerText = rightList[rightIdx];
    }

    function choose(choice) {
      battleCount++;
      if (choice === 'left') {
        merged.push(leftList[leftIdx++]);
      } else if (choice === 'right') {
        merged.push(rightList[rightIdx++]);
      } else {
        merged.push(leftList[leftIdx++]);
        merged.push(rightList[rightIdx++]);
      }

      if (leftIdx >= leftList.length || rightIdx >= rightList.length) {
        while (leftIdx < leftList.length) merged.push(leftList[leftIdx++]);
        while (rightIdx < rightList.length) merged.push(rightList[rightIdx++]);
        nextLists.push(merged);
        setupNextPair();
      } else {
        updateButtons();
      }
    }

    function showResults(finalList) {
      document.getElementById("sorter-box").style.display = "none";
      document.getElementById("progress").innerText = "Sorting Complete!";
      const table = document.getElementById("results-table");
      finalList.forEach((item, index) => {
        const row = table.insertRow();
        row.insertCell(0).innerText = index + 1;
        row.insertCell(1).innerText = item;
      });
      document.getElementById("results-box").style.display = "block";
    }

    setupNextPair();
  </script>
</body>
</html>
