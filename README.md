<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Tap Mini App</title>
  <script src="https://telegram.org"></script>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 20px 16px;
      font-family: -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at top, #24143e, #0d0d14 70%);
      color: #ffffff;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }
    .header { text-align: center; width: 100%; }
    #user { opacity: 0.75; font-size: 13px; margin-bottom: 4px; }
    #score { font-size: 48px; font-weight: 800; }
    .stats { font-size: 13px; color: #c084fc; margin-top: 4px; }

    #coin {
      width: 175px;
      height: 175px;
      border-radius: 50%;
      border: 4px solid rgba(216, 180, 254, 0.4);
      background: radial-gradient(circle at 35% 30%, #c084fc, #6b21a8 65%, #3b0764);
      color: #ffffff;
      font-size: 28px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 0 35px rgba(168, 85, 247, 0.5);
      transition: transform 0.06s ease;
    }
    #coin:active { transform: scale(0.92); }

    .panel { width: 100%; max-width: 380px; display: flex; flex-direction: column; gap: 10px; }
    .energy-box {
      background: rgba(255, 255, 255, 0.07);
      padding: 10px 14px;
      border-radius: 12px;
    }
    .energy-top { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 6px; }
    .bar-bg { width: 100%; height: 8px; background: rgba(255, 255, 255, 0.12); border-radius: 99px; overflow: hidden; }
    #bar-fill { width: 100%; height: 100%; background: linear-gradient(90deg, #a855f7, #ec4899); }

    .shop-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    button.shop-btn {
      padding: 12px 10px;
      border: none;
      border-radius: 12px;
      background: #6b21a8;
      color: #ffffff;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      text-align: center;
    }
    button.shop-btn:disabled { opacity: 0.4; cursor: not-allowed; }
    button.daily-btn { background: #db2777; grid-column: span 2; }
  </style>
</head>
<body>
  <div class="header">
    <div id="user">Player</div>
    <div id="score">0</div>
    <div class="stats" id="stats">+1 / tap • +0 / sec</div>
  </div>

  <button id="coin">TAP</button>

  <div class="panel">
    <div class="energy-box">
      <div class="energy-top">
        <span>Energy</span>
        <span id="energy-text">100 / 100</span>
      </div>
      <div class="bar-bg"><div id="bar-fill"></div></div>
    </div>

    <div class="shop-grid">
      <button class="shop-btn" id="btn-tap">Tap Power (+1)<br>Cost: 25</button>
      <button class="shop-btn" id="btn-auto">Auto Bot (+1/s)<br>Cost: 50</button>
      <button class="shop-btn daily-btn" id="btn-daily">Claim Daily Bonus (+250)</button>
    </div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) { tg.ready(); tg.expand(); }

    const firstName = tg?.initDataUnsafe?.user?.first_name || "Player";
    document.getElementById("user").textContent = `Welcome, ${firstName}`;

    let score = Number(localStorage.getItem("g_score") || 0);
    let tapPower = Number(localStorage.getItem("g_tap") || 1);
    let autoRate = Number(localStorage.getItem("g_auto") || 0);
    let maxEnergy = 100;
    let energy = Number(localStorage.getItem("g_energy") ?? maxEnergy);
    let lastDaily = Number(localStorage.getItem("g_daily") || 0);

    const scoreEl = document.getElementById("score");
    const statsEl = document.getElementById("stats");
    const energyTextEl = document.getElementById("energy-text");
    const barFillEl = document.getElementById("bar-fill");
    const btnTap = document.getElementById("btn-tap");
    const btnAuto = document.getElementById("btn-auto");
    const btnDaily = document.getElementById("btn-daily");

    function tapCost() { return tapPower * 25; }
    function autoCost() { return (autoRate + 1) * 50; }

    function updateUI() {
      scoreEl.textContent = Math.floor(score).toLocaleString();
      statsEl.textContent = `+${tapPower} / tap • +${autoRate} / sec`;
      energyTextEl.textContent = `${energy} / ${maxEnergy}`;
      barFillEl.style.width = `${(energy / maxEnergy) * 100}%`;

      btnTap.innerHTML = `Tap Power (+1)<br>Cost: ${tapCost()}`;
      btnTap.disabled = score < tapCost();

      btnAuto.innerHTML = `Auto Bot (+1/s)<br>Cost: ${autoCost()}`;
      btnAuto.disabled = score < autoCost();

      const now = Date.now();
      const canClaim = now - lastDaily > 86400000;
      btnDaily.textContent = canClaim ? "Claim Daily Bonus (+250)" : "Daily Bonus Claimed ✓";
      btnDaily.disabled = !canClaim;

      localStorage.setItem("g_score", score);
      localStorage.setItem("g_tap", tapPower);
      localStorage.setItem("g_auto", autoRate);
      localStorage.setItem("g_energy", energy);
      localStorage.setItem("g_daily", lastDaily);
    }

    document.getElementById("coin").addEventListener("click", () => {
      if (energy <= 0) return;
      score += tapPower;
      energy -= 1;
      tg?.HapticFeedback?.impactOccurred("light");
      updateUI();
    });

    btnTap.addEventListener("click", () => {
      if (score >= tapCost()) {
        score -= tapCost();
        tapPower += 1;
        tg?.HapticFeedback?.notificationOccurred("success");
        updateUI();
      }
    });

    btnAuto.addEventListener("click", () => {
      if (score >= autoCost()) {
        score -= autoCost();
        autoRate += 1;
        tg?.HapticFeedback?.notificationOccurred("success");
        updateUI();
      }
    });

    btnDaily.addEventListener("click", () => {
      if (Date.now() - lastDaily > 86400000) {
        score += 250;
        lastDaily = Date.now();
        tg?.HapticFeedback?.notificationOccurred("success");
        updateUI();
      }
    });

    setInterval(() => {
      if (autoRate > 0) score += autoRate;
      if (energy < maxEnergy) energy += 1;
      updateUI();
    }, 1000);

    updateUI();
  </script>
</body>
</html>
