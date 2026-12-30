<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bias Sorter</title>
  <style>
    :root {
      --bg: #f8fafc;
      --card: #ffffff;
      --primary: #6366f1;
      --primary-hover: #4f46e5;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      background: var(--bg);
      color: var(--text);
      margin: 0;
      padding: 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .container { max-width: 720px; width: 100%; text-align: center; }
    h1 { margin-bottom: 8px; }
    .subtitle { color: var(--muted); margin-bottom: 24px; font-size: 0.95rem; }

    /* Progress Bar */
    .progress-wrap {
      width: 100%;
      background: var(--border);
      border-radius: 999px;
      height: 12px;
      overflow: hidden;
      margin-bottom: 8px;
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: var(--primary);
      transition: width 0.25s ease;
    }
    .progress-text { font-size: 0.85rem; color: var(--muted); margin-bottom: 20px; }

    /* Battle Arena */
    .arena {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      gap: 16px;
      align-items: center;
      margin-bottom: 20px;
    }

    .card {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .card:hover {
      transform: translateY(-4px);
      border-color: var(--primary);
      box-shadow: 0 10px 20px rgba(0,0,0,0.06);
    }
    .card img {
      width: 180px;
      height: 180px;
      object-fit: cover;
      border-radius: 12px;
      margin-bottom: 12px;
      background: #e2e8f0;
    }
    .card-name { font-weight: 700; font-size: 1.1rem; }

    .middle-controls {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    button {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 10px 16px;
      border-radius: 10px;
      font-weight: 600;
      cursor: pointer;
      color: var(--text);
      transition: background 0.15s;
    }
    button:hover:not(:disabled) { background: #f1f5f9; }
    button:disabled { opacity: 0.45; cursor: not-allowed; }
    button.primary {
      background: var(--primary);
      color: white;
      border: none;
    }
    button.primary:hover { background: var(--primary-hover); }

    /* Results Table */
    .results {
      display: none;
      background: var(--card);
      border-radius: 16px;
      padding: 20px;
      border: 1px solid var(--border);
      text-align: left;
    }
    .result-row {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }
    .result-row:last-child { border-bottom: none; }
    .rank-badge {
      font-weight: 800;
      width: 36px;
      text-align: center;
      color: var(--primary);
      font-size: 1.1rem;
    }
    .result-row img {
      width: 52px;
      height: 52px;
      border-radius: 8px;
      object-fit: cover;
    }
    .result-name { font-weight: 600; font-size: 1.05rem; }

    @media (max-width: 600px) {
      .arena { grid-template-columns: 1fr; }
      .middle-controls { flex-direction: row; justify-content: center; }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Bias Sorter</h1>
    <p class="subtitle">Pick who you prefer in each matchup to generate your ranked list.</p>

    <div id="sorter-ui">
      <div class="progress-wrap"><div class="progress-bar" id="progress-bar"></div></div>
      <div class="progress-text" id="progress-text">Battle #1 — 0% sorted</div>

      <div class="arena">
        <div class="card" id="left-card" onclick="pick('left')">
          <img id="left-img" src="" alt="" />
          <div class="card-name" id="left-name"></div>
        </div>

        <div class="middle-controls">
          <button onclick="pick('tie')">Tie</button>
          <button id="undo-btn" onclick="undo()" disabled>Undo</button>
          <button onclick="initSorter()">Restart</button>
        </div>

        <div class="card" id="right-card" onclick="pick('right')">
          <img id="right-img" src="" alt="" />
          <div class="card-name" id="right-name"></div>
        </div>
      </div>
    </div>

    <div class="results" id="results-ui">
      <h2 style="margin-top:0;">Your Final Ranking</h2>
      <div id="results-list"></div>
      <div style="margin-top: 20px; text-align: center;">
        <button class="primary" onclick="initSorter()">Sort Again</button>
      </div>
    </div>
  </div>

  <script>
    // 1. CUSTOMIZE YOUR ITEMS HERE (Replace names and image URLs)
    const ITEMS = [
      { name: "Karina (aespa)", img: "https://i.pinimg.com/736x/5b/62/87/5b6287e4b8578e6f90a4cce24774157f.jpg" },
      { name: "Giselle (aespa)", img: "https://i.pinimg.com/736x/e0/dc/07/e0dc07367cc09eee7b7bcb62da8b2530.jpg" },
      { name: "Winter (aespa)", img: "https://i.pinimg.com/1200x/4e/4e/88/4e4e88adb8ef92742a855e3813210b6e.jpg" },
      { name: "Ningning (aespa)", img: "https://i.pinimg.com/736x/52/13/1f/52131ff1caf53b872582c9f45e2d8dc7.jpg" },
      { name: "Haseul (artms)", img: "https://i.pinimg.com/736x/df/19/0c/df190c74795853907a3c9ab7f2b5612d.jpg" },
      { name: "Jinsoul (artms)", img: "https://i.pinimg.com/736x/3b/d8/10/3bd810c50783f72a469bf5756c064184.jpg" },
      { name: "Kim Lip (artms)", img: "https://i.pinimg.com/736x/6a/02/97/6a0297cceb8aa6b9907336fa5c6cff57.jpg" },
      { name: "Heejin (artms)", img: "https://i.pinimg.com/736x/ba/d6/87/bad687d36718e036829cf42304c9a4ae.jpg" },
      { name: "Choerry (artms)", img: "https://i.pinimg.com/736x/e8/fb/a6/e8fba67d4f80b57744a92869df62dcf0.jpg" },
      { name: "Jay (ENHYPEN)", img: "https://i.pinimg.com/736x/66/96/60/66966071d0c0382362aac20c670d756b.jpg" },
      { name: "Sunghoon (ENHYPEN)", img: "https://i.pinimg.com/736x/9e/3b/18/9e3b1804af050f3006b515b3b278564d.jpg" },
      { name: "Baekhyun (EXO)", img: "https://i.pinimg.com/1200x/72/91/3c/72913ce4c1311ba702be9a766967c129.jpg" },
      { name: "Chanyeol (EXO)", img: "https://i.pinimg.com/736x/7f/92/e4/7f92e4189f23a10bce354df341eb9fb4.jpg" },
      { name: "Chen (EXO)", img: "https://i.pinimg.com/736x/6a/43/b5/6a43b58821f5aebdeaef78325d3d5ea0.jpg" },
      { name: "D.O (EXO)", img: "https://i.pinimg.com/1200x/f9/d8/3c/f9d83ca414ef02cf3983de6c2a53efa9.jpg" },
      { name: "Kai (EXO)", img: "https://i.pinimg.com/736x/80/75/e0/8075e08788c3a04afd004608d01e6044.jpg" },
      { name: "Lay (EXO)", img: "https://i.pinimg.com/736x/ed/9e/53/ed9e53cfeebfa7ce998dfc0ac6b191c0.jpg" },
      { name: "Sehun (EXO)", img: "https://i.pinimg.com/736x/08/fb/82/08fb82fb3d337682adbfb79b3535abe2.jpg" },
      { name: "Suho (EXO)", img: "https://i.pinimg.com/736x/b0/24/e0/b024e0d3c6d62c78ba3e6650ca143076.jpg" },
      { name: "Xiumin (EXO)", img: "https://i.pinimg.com/736x/3c/71/ed/3c71ed6368535bfab08ea56c0a77a4e5.jpg" },
      { name: "Taeyeon (SNSD)", img: "https://i.pinimg.com/736x/7b/78/04/7b780416b60f1ea7f2b49f87056d3cda.jpg" },
      { name: "Tiffany (SNSD)", img: "https://i.pinimg.com/1200x/46/a9/b4/46a9b4f0d35d90e5069039b39305e3e6.jpg" },
      { name: "Sooyoung (SNSD)", img: "https://i.pinimg.com/736x/bc/72/45/bc7245f0313e1cb07286708d78b6647b.jpg" },
      { name: "Sunny (SNSD)", img: "https://i.pinimg.com/736x/7c/ae/51/7cae51ca208721d3571451b1107a33b4.jpg" },
      { name: "Seohyun (SNSD)", img: "https://i.pinimg.com/736x/2b/f4/b0/2bf4b0a5216ae61c17cf5c278ca02784.jpg" },
      { name: "Yuri (SNSD)", img: "https://i.pinimg.com/736x/a5/1c/e3/a51ce353ef03423013f00c9b419349c7.jpg" },
      { name: "Yoona (SNSD)", img: "https://i.pinimg.com/736x/df/14/f6/df14f645cd003f9cd729d49f47910d66.jpg" },
      { name: "Hyoyeon (SNSD)", img: "https://i.pinimg.com/736x/64/9d/19/649d1901353af4e726148121d11bc5b5.jpg" },
      { name: "Jiwoo (Hearts2Hearts)", img: "https://i.pinimg.com/736x/60/24/76/602476a5fff340c925ff11b1486f95e3.jpg" },
      { name: "Carmen (Hearts2Hearts)", img: "https://i.pinimg.com/736x/01/f6/17/01f617ad192ab47bc2d165879eafe651.jpg" },
      { name: "Stella (Hearts2Hearts)", img: "https://i.pinimg.com/736x/33/17/a5/3317a52915fd078e9bfbd2067e083d01.jpg" },
      { name: "Yuha (Hearts2Hearts)", img: "https://i.pinimg.com/1200x/a6/c6/f8/a6c6f8c52d0b88554071df8aefdbb778.jpg" },
      { name: "Juun (Hearts2Hearts)", img: "https://i.pinimg.com/736x/0c/cf/e8/0ccfe8030f61fbfab05e375b1c648e84.jpg" },
      { name: "A-na (Hearts2Hearts)", img: "https://i.pinimg.com/736x/2e/13/db/2e13dbf08803d761a2bd68a9cbe755e8.jpg" },
      { name: "Ian (Hearts2Hearts)", img: "https://i.pinimg.com/736x/5e/5e/d2/5e5ed2bd14a8cefddc429c65b7f0e686.jpg" },
      { name: "Ye-on (Hearts2Hearts)", img: "https://i.pinimg.com/736x/24/57/c4/2457c4bdd003932fe35c4ada213cf658.jpg" },
      { name: "Yunah (ILLIT)", img: "https://i.pinimg.com/736x/7a/00/7e/7a007e57fc1067816443beceb1c0bd64.jpg" },
      { name: "Iroha (ILLIT)", img: "https://i.pinimg.com/736x/02/f3/a0/02f3a0335348e365a8fc2fd1d142a644.jpg" },
      { name: "Moka (ILLIT)", img: "https://i.pinimg.com/736x/9e/9f/8f/9e9f8f418f73e81546a58d58023887c8.jpg" },
      { name: "Wonhee (ILLIT)", img: "https://i.pinimg.com/736x/2c/7f/76/2c7f766ab96c44315d3b583f3fc12814.jpg" },
      { name: "Minju (ILLIT)", img: "https://i.pinimg.com/736x/2f/79/81/2f7981e2e2d97e1aa2f48baf68133391.jpg" },
      { name: "Vivi (Loossemble)", img: "https://i.pinimg.com/1200x/38/ba/20/38ba2040985fa46132e181f287ce58e9.jpg" },
      { name: "Hyeju (Loossemble)", img: "https://i.pinimg.com/736x/cd/f0/d7/cdf0d77c49ab8f22d558b6f7ec1b08ee.jpg" },
      { name: "Go Won (Loossemble)", img: "https://i.pinimg.com/736x/ec/14/ac/ec14acc16958b96e2640521318101cac.jpg" },
      { name: "Hyunjin (Loossemble)", img: "https://i.pinimg.com/1200x/9f/ad/89/9fad898d6440f6c77f47498d1e8db64d.jpg" },
      { name: "Taeyong (NCT)", img: "https://i.pinimg.com/1200x/ca/4c/ff/ca4cff27bbc71191dfe0c43fd961c98a.jpg" },
      { name: "Johnny (NCT)", img: "https://i.pinimg.com/736x/01/df/34/01df349c4c1d17b7f82856436753092e.jpg" },
      { name: "Yuta (NCT)", img: "https://i.pinimg.com/736x/a1/08/c9/a108c904bc9cabf297fe5a9be69c9ef9.jpg" },
      { name: "Doyoung (NCT)", img: "https://i.pinimg.com/736x/dc/b9/22/dcb922c029f0d9e2c6cc3142bce54abb.jpg" },
      { name: "Kun (NCT)", img: "https://i.pinimg.com/736x/5d/d6/c1/5dd6c131865cfe37fc91ceec76586d6d.jpg" },
      { name: "Ten (NCT)", img: "https://i.pinimg.com/736x/8a/7a/20/8a7a2060b1bb3da4cda885dc147e172f.jpg" },
      { name: "Jaehyun (NCT)", img: "https://i.pinimg.com/1200x/ae/5b/4b/ae5b4b7ef836fd01b13efb2b1e8feb01.jpg" },
      { name: "Jungwoo (NCT)", img: "https://i.pinimg.com/736x/2d/2f/55/2d2f55c6910af303e6784a3273f6d8f6.jpg" },
      { name: "Xiaojun (NCT)", img: "https://i.pinimg.com/1200x/e0/12/84/e0128454107a4cdff79b7f52eb0fe68e.jpg" },
      { name: "Hendery (NCT)", img: "https://i.pinimg.com/1200x/66/a8/bd/66a8bd35cbf3566c04e513fde89f3132.jpg" },
      { name: "Renjun (NCT)", img: "https://i.pinimg.com/736x/99/6e/a2/996ea227edeacdbd154befb365202a19.jpg" },
      { name: "Jeno (NCT)", img: "https://i.pinimg.com/736x/9f/4d/cc/9f4dcc09ea8d31b4283c4ebf975fe350.jpg" },
      { name: "Haechan (NCT)", img: "https://i.pinimg.com/736x/7c/e8/dc/7ce8dc66ea73a44ec318bfadb7042a61.jpg" },
      { name: "Jaemin (NCT)", img: "https://i.pinimg.com/736x/a1/e9/f2/a1e9f2a4c0f580d2041bb02a5c8ee159.jpg" },
      { name: "Yangyang (NCT)", img: "https://i.pinimg.com/736x/27/01/e2/2701e2046764438c32423a3ecc1ee87c.jpg" },
      { name: "Chenle (NCT)", img: "https://i.pinimg.com/1200x/85/bd/30/85bd30beecd16c021a668c0bbb729a9b.jpg" },
      { name: "Jisung (NCT)", img: "https://i.pinimg.com/736x/91/f3/f9/91f3f939231c00fd5e91297529b4f4fa.jpg" },
      { name: "Sion (NCT)", img: "https://i.pinimg.com/736x/6a/6d/f8/6a6df8a86acf78fe65c1afc3a9ad48b9.jpg" },
      { name: "Riku (NCT)", img: "https://i.pinimg.com/736x/84/d7/7d/84d77d462f0336f6618983829c01973e.jpg" },
      { name: "Yushi (NCT)", img: "https://i.pinimg.com/736x/9b/5d/c6/9b5dc6daa2c9cf4a7b183e7269ac622d.jpg" },
      { name: "Jaehee (NCT)", img: "https://i.pinimg.com/736x/dd/87/dd/dd87ddab9776cc3ea409182704e7c6f6.jpg" },
      { name: "Ryo (NCT)", img: "https://i.pinimg.com/736x/dc/58/b1/dc58b1ee227972386feb4f1641406a86.jpg" },
      { name: "Sakuya (NCT)", img: "https://i.pinimg.com/736x/6f/8a/44/6f8a44dcef04ea49dd97df62cbb0a299.jpg" },
      { name: "Irene (Red Velvet)", img: "https://i.pinimg.com/736x/18/75/0d/18750db6fbd489c2556204eca134ffac.jpg" },
      { name: "Seulgi (Red Velvet)", img: "https://i.pinimg.com/1200x/af/06/c3/af06c3211aaaea900857afcc1febcd64.jpg" },
      { name: "Wendy (Red Velvet)", img: "https://i.pinimg.com/736x/19/96/13/19961383f7b5d797352bf57442cab0f4.jpg" },
      { name: "Joy (Red Velvet)", img: "https://i.pinimg.com/736x/30/da/a3/30daa37017fceaa73dd948922a507c58.jpg" },
      { name: "Yeri (Red Velvet)", img: "https://i.pinimg.com/1200x/42/6d/91/426d91dd00adebfdc419a3e59c1f6b46.jpg" },
      { name: "Shotaro (Riize)", img: "https://i.pinimg.com/736x/de/f4/a5/def4a5ee977b6dbf7322e4b57a5ed4b9.jpg" },
      { name: "Sungchan (Riize)", img: "https://i.pinimg.com/736x/26/58/11/26581129ce3d86156eca42fc0de4033e.jpg" },
      { name: "Wonbin (Riize)", img: "https://i.pinimg.com/736x/e8/35/1f/e8351f86986c3e43a385c428f90e239a.jpg" },
      { name: "Eunseok (Riize)", img: "https://i.pinimg.com/736x/33/b6/41/33b64111ae7cb34fdd4938034292677e.jpg" },
      { name: "Sohee (Riize)", img: "https://i.pinimg.com/736x/80/12/b8/8012b88e1d35fd41c062c6ef53277e40.jpg" },
      { name: "Anton (Riize)", img: "https://i.pinimg.com/736x/44/2c/7f/442c7fc9d1c0c0f9d10fbf416ba4aaa8.jpg" },
      { name: "BoA", img: "https://i.pinimg.com/736x/cc/d5/cb/ccd5cb9689ff61914aea9a65ea8eb764.jpg" },
      { name: "Xnghan", img: "https://i.pinimg.com/736x/37/92/6e/37926e86528490ce1a9d81314ce33915.jpg" },
      { name: "Evan", img: "https://i.pinimg.com/736x/90/2f/9f/902f9f70a8c75377b6a487b52a724c90.jpg" },
      { name: "Winwin", img: "https://i.pinimg.com/736x/cd/dc/7f/cddc7fa1e886c564b563fc0cbed42603.jpg" },
      { name: "Chuu", img: "https://i.pinimg.com/736x/98/84/d7/9884d77ddc3703f691b6de2d2b14c653.jpg" },
      { name: "S.Coups (SEVENTEEN)", img: "https://i.pinimg.com/736x/83/d2/a8/83d2a82bc349e749c35f338393351307.jpg" },
      { name: "Jeonghan (SEVENTEEN)", img: "https://i.pinimg.com/1200x/45/62/34/456234bace4653e28722357b94ab6640.jpg" },
      { name: "Joshua (SEVENTEEN)", img: "https://i.pinimg.com/736x/92/f9/01/92f90170fceb6720adc824434fdaebc8.jpg" },
      { name: "Jun (SEVENTEEN)", img: "https://i.pinimg.com/1200x/75/f5/10/75f5105270836af2a0d02b6bd131724b.jpg" },
      { name: "Hoshi (SEVENTEEN)", img: "https://i.pinimg.com/736x/85/ca/0c/85ca0c8e6fd82fc8455574d90c8665cf.jpg" },
      { name: "Wonwoo (SEVENTEEN)", img: "https://i.pinimg.com/736x/af/ce/14/afce1496929a6d909bd708fc1f8195f8.jpg" },
      { name: "Woozi (SEVENTEEN)", img: "https://i.pinimg.com/736x/df/71/8b/df718baea0bdd9fd97b66cd61cc2e333.jpg" },
      { name: "The8 (SEVENTEEN)", img: "https://i.pinimg.com/736x/a5/a8/74/a5a87452b495d5650f79c83f79f004ec.jpg" },
      { name: "DK (SEVENTEEN)", img: "https://i.pinimg.com/736x/e5/f0/70/e5f070f9f6f4c1ed1118afdb43a666d3.jpg" },
      { name: "Vernon (SEVENTEEN)", img: "https://i.pinimg.com/1200x/21/32/24/213224b36a65c5aa0ff5ea43d0bcb69e.jpg" },
      { name: "Seungkwan (SEVENTEEN)", img: "https://i.pinimg.com/736x/0b/66/18/0b66185eee8511238bb729dcc4feb8f3.jpg" },
      { name: "Mingyu (SEVENTEEN)", img: "https://i.pinimg.com/736x/cc/70/1b/cc701bc769a42c981e5d021aaf1193fc.jpg" },
      { name: "Dino (SEVENTEEN)", img: "https://i.pinimg.com/736x/8e/db/b1/8edbb15bc452962be9c9adeaa12c4e2f.jpg" },
      { name: "Onew (SHINee)", img: "https://i.pinimg.com/736x/f4/8e/86/f48e8607de40a4be329b2004ef5e3119.jpg" },
      { name: "Jonghyun (SHINee)", img: "https://i.pinimg.com/736x/b4/b6/c1/b4b6c19429512084fd87f97f9a82f6e6.jpg" },
      { name: "Key (SHINee)", img: "https://i.pinimg.com/736x/fc/a5/0a/fca50a1502f2a5a849b39a332221a2d3.jpg" },
      { name: "Minho (SHINee)", img: "https://i.pinimg.com/736x/88/13/11/88131128c7bae0433fcea335494bbf33.jpg" },
      { name: "Taemin (SHINee)", img: "https://i.pinimg.com/736x/aa/fb/9c/aafb9cc06fdd4c2cfdcc4cf7c620d797.jpg" },
      { name: "Yeonjun (TOMORROW X TOGETHER)", img: "https://i.pinimg.com/736x/93/83/fe/9383fe613546a228f0041ca66222956c.jpg" },
      { name: "Soobin (TOMORROW X TOGETHER)", img: "https://i.pinimg.com/736x/37/e4/9b/37e49b3204ba89ab769937adeb40906f.jpg" },
      { name: "Taehyun (TOMORROW X TOGETHER)", img: "https://i.pinimg.com/1200x/b1/0f/c4/b10fc4c58518a798d1c3e7d26c8e8100.jpg" },
      { name: "Huening Kai (TOMORROW X TOGETHER)", img: "https://i.pinimg.com/736x/c2/45/76/c245767d2f6ee256255d5e6ed3befe13.jpg" },
      { name: "Beomgyu (TOMORROW X TOGETHER)", img: "https://i.pinimg.com/736x/7e/74/06/7e7406604650bdb137e7a5383cabbb4c.jpg" },
      { name: "Yves", img: "https://i.pinimg.com/736x/9c/bc/47/9cbc476ab1f8cb1f10cc8d420ff26ce8.jpg" },
      { name: "Yeojin", img: "https://i.pinimg.com/736x/89/a0/83/89a083f4a55b4362df7244bf17d8d53b.jpg" }


    ];

    let state = {};
    let historyStack = [];

    // Fisher-Yates Shuffle for unbiased randomization
    function shuffle(array) {
      const arr = [...array];
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function initSorter() {
      const randomized = shuffle(ITEMS);
      // Each item starts as a sorted sub-list of length 1 (grouped to handle ties)
      const queue = randomized.map(item => [[item]]);

      // Estimate max comparisons for progress bar: N * ceil(log2(N))
      const n = randomized.length;
      const estimatedTotal = Math.max(1, Math.ceil(n * Math.log2(n)));

      state = {
        queue,           // Remaining sub-lists to merge
        leftList: null,  // Current left sub-list being merged
        rightList: null, // Current right sub-list being merged
        merged: [],      // Accumulator for current merge step
        leftIdx: 0,
        rightIdx: 0,
        battles: 0,
        estimatedTotal
      };

      historyStack = [];
      document.getElementById("sorter-ui").style.display = "block";
      document.getElementById("results-ui").style.display = "none";
      advanceMerge();
    }

    function advanceMerge() {
      // If we are in the middle of merging two lists and both still have items
      if (
        state.leftList &&
        state.rightList &&
        state.leftIdx < state.leftList.length &&
        state.rightIdx < state.rightList.length
      ) {
        renderMatchup();
        return;
      }

      // Finish flushing whichever list still has remaining items
      if (state.leftList && state.rightList) {
        while (state.leftIdx < state.leftList.length) {
          state.merged.push(state.leftList[state.leftIdx++]);
        }
        while (state.rightIdx < state.rightList.length) {
          state.merged.push(state.rightList[state.rightIdx++]);
        }
        state.queue.push(state.merged);
        state.leftList = null;
        state.rightList = null;
        state.merged = [];
      }

      // Check if sorting is completely finished
      if (state.queue.length <= 1) {
        showResults(state.queue[0] || []);
        return;
      }

      // Pop the next two sub-lists to merge
      state.leftList = state.queue.shift();
      state.rightList = state.queue.shift();
      state.merged = [];
      state.leftIdx = 0;
      state.rightIdx = 0;

      renderMatchup();
    }

    function pick(choice) {
      // Deep clone state to history stack before mutating (enables Undo)
      historyStack.push(JSON.parse(JSON.stringify(state)));
      state.battles++;

      const leftGroup = state.leftList[state.leftIdx];
      const rightGroup = state.rightList[state.rightIdx];

      if (choice === "left") {
        state.merged.push(leftGroup);
        state.leftIdx++;
      } else if (choice === "right") {
        state.merged.push(rightGroup);
        state.rightIdx++;
      } else if (choice === "tie") {
        // Combine tied groups into the same rank bucket
        state.merged.push([...leftGroup, ...rightGroup]);
        state.leftIdx++;
        state.rightIdx++;
      }

      advanceMerge();
    }

    function undo() {
      if (historyStack.length === 0) return;
      state = historyStack.pop();
      renderMatchup();
    }

    function renderMatchup() {
      // Display the first item in each current rank group
      const leftItem = state.leftList[state.leftIdx][0];
      const rightItem = state.rightList[state.rightIdx][0];

      document.getElementById("left-img").src = leftItem.img;
      document.getElementById("left-name").textContent = leftItem.name;

      document.getElementById("right-img").src = rightItem.img;
      document.getElementById("right-name").textContent = rightItem.name;

      document.getElementById("undo-btn").disabled = historyStack.length === 0;

      const pct = Math.min(99, Math.round((state.battles / state.estimatedTotal) * 100));
      document.getElementById("progress-bar").style.width = pct + "%";
      document.getElementById("progress-text").textContent =
        `Battle #${state.battles + 1} — ${pct}% sorted`;
    }

    function showResults(rankedGroups) {
      document.getElementById("sorter-ui").style.display = "none";
      const resultsUI = document.getElementById("results-ui");
      
const listEl = document.getElementById("results-list");
listEl.innerHTML = "";
let currentRank = 1;
rankedGroups.forEach(group => {
group.forEach(item => {
const row = document.createElement("div");
row.className = "result-row";
row.innerHTML = <div class="rank-badge">#${currentRank}</div> <img src="${item.img}" alt="${item.name}" /> <div class="result-name">${item.name}</div>;
listEl.appendChild(row);
});
currentRank += group.length;
});
resultsUI.style.display = "block";
}
// Start immediately on page load
initSorter();

  </script>
  </body>
  </html>


