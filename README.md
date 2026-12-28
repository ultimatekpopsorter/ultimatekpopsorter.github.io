<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bias Sorter</title>
<style>
  body { font-family: sans-serif; text-align: center; background: #fafaf7; padding: 20px; }
  .battle-box { display: flex; justify-content: center; gap: 20px; margin: 20px auto; max-width: 600px; }
  .card { background: #fff; border: 2px solid #ddd; border-radius: 10px; padding: 15px; width: 200px; cursor: pointer; transition: 0.2s; }
  .card:hover { border-colour: #ff6b81; transform: translateY(-3px); }
  .card img { width: 160px; height: 160px; object-fit: cover; border-radius: 8px; }
  .card p { font-weight: bold; margin: 10px 0 0; font-size: 16px; }
  .controls { display: flex; flex-direction: column; justify-content: center; gap: 10px; }
  button { padding: 10px 15px; font-size: 14px; cursor: pointer; border: 1px solid #ccc; border-radius: 6px; background: #fff; }
  button:hover { background: #eee; }
  #results { max-width: 500px; margin: 20px auto; text-align: left; }
  .result-row { display: flex; align-items: center; gap: 15px; background: #fff; padding: 8px 12px; margin-bottom: 8px; border-radius: 6px; border: 1px solid #eee; }
  .result-row img { width: 45px; height: 45px; object-fit: cover; border-radius: 50%; }
</style>
</head>
<body>

<h2>Bias Sorter</h2>
<p id="progress">Battle No. 1</p>

<div id="sorter-ui" class="battle-box">
  <div class="card" onclick="pick('left')">
    <img id="left-img" src="" alt="">
    <p id="left-name"></p>
  </div>
  
  <div class="controls">
    <button onclick="pick('tie')">I Like Both</button>
    <button onclick="undo()" id="undo-btn" disabled>Undo</button>
  </div>

  <div class="card" onclick="pick('right')">
    <img id="right-img" src="" alt="">
    <p id="right-name"></p>
  </div>
</div>

<div id="results" style="display:none;"></div>

<script>
  // ADD YOUR OPTIONS HERE (Replace names and direct image URLs)
  const items = [
    { name: "Option 1", img: "https://placeholder.com" },
    { name: "Option 2", img: "https://placeholder.com" },
    { name: "Option 3", img: "https://placeholder.com" },
    { name: "Option 4", img: "https://placeholder.com" }
  ];

  // Merge-sort state management
  let lists = items.map(item => [item]);
  let leftList = [], rightList = [], merged = [];
  let leftIdx = 0, rightIdx = 0, battleCount = 1;
  let history = [];

  function saveState() {
    history.push(JSON.stringify({ lists, leftList, rightList, merged, leftIdx, rightIdx, battleCount }));
    document.getElementById("undo-btn").disabled = false;
  }

  function undo() {
    if (!history.length) return;
    const prev = JSON.parse(history.pop());
    ({ lists, leftList, rightList, merged, leftIdx, rightIdx, battleCount } = prev);
    document.getElementById("undo-btn").disabled = history.length === 0;
    renderBattle();
  }

  function nextPair() {
    if (leftIdx < leftList.length && rightIdx < rightList.length) {
      renderBattle();
      return;
    }
    while (leftIdx < leftList.length) merged.push(leftList[leftIdx++]);
    while (rightIdx < rightList.length) merged.push(rightList[rightIdx++]);
    if (merged.length) lists.push(merged);

    if (lists.length <= 1) {
      showResults(lists[0] || []);
      return;
    }
    leftList = lists.shift();
    rightList = lists.shift();
    merged = [];
    leftIdx = 0;
    rightIdx = 0;
    renderBattle();
  }

  function renderBattle() {
    document.getElementById("progress").innerText = `Battle No. ${battleCount}`;
    document.getElementById("left-name").innerText = leftList[leftIdx].name;
    document.getElementById("left-img").src = leftList[leftIdx].img;
    document.getElementById("right-name").innerText = rightList[rightIdx].name;
    document.getElementById("right-img").src = rightList[rightIdx].img;
  }

  function pick(choice) {
    saveState();
    battleCount++;
    if (choice === 'left') {
      merged.push(leftList[leftIdx++]);
    } else if (choice === 'right') {
      merged.push(rightList[rightIdx++]);
    } else {
      merged.push(leftList[leftIdx++]);
      merged.push(rightList[rightIdx++]);
    }
    nextPair();
  }

  function showResults(finalList) {
    document.getElementById("sorter-ui").style.display = "none";
    document.getElementById("progress").innerText = "Final Ranking";
    const resDiv = document.getElementById("results");
    resDiv.style.display = "block";
    resDiv.innerHTML = finalList.map((item, i) => `
      <div class="result-row">
        <strong>#${i + 1}</strong>
        <img src="${item.img}" alt="">
        <span>${item.name}</span>
      </div>
    `).join("");
  }

  nextPair();
</script>
</body>
</html>
