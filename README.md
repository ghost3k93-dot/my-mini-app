# Loadz
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Loadz</title>
  <script src="https://telegram.org"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 18px 16px 24px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at 50% 25%, #1e1b4b 0%, #09090b 75%);
      color: #fff;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .top-bar {
      width: 100%;
      max-width: 400px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.08);
      padding: 10px 14px;
      border-radius: 16px;
    }
    .player-info { font-size: 14px; font-weight: 600; color: #e4e4e7; }
    .rank-badge {
      font-size: 12px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 99px;
      background: linear-gradient(90deg, #f59e0b, #ea580c);
      color: #fff;
    }

    .score-area { text-align: center; margin-top: 4px; }
    .score-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      font-size: 46px;
      font-weight: 900;
      letter-spacing: -1px;
    }
    .mini-coin {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #fde047, #d97706);
      box-shadow: 0 0 12px rgba(245, 158, 11, 0.6);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      color: #451a03;
      font-weight: 900;
    }
    .sub-stats {
      margin-top: 6px;
      font-size: 13px;
      color: #a1a1aa;
      display: flex;
      gap: 12px;
      justify-content: center;
    }
    .sub-stats span { color: #fbbf24; font-weight: 700; }

    .coin-stage {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #coin {
      width: 210px;
      height: 210px;
      border-radius: 50%;
      border: 6px solid #fbbf24;
      background: radial-gradient(circle at 35% 25%, #fde047 0%, #f59e0b 45%, #b45309 85%, #78350f 100%);
      box-shadow:
        0 12px 35px rgba(245, 158, 11, 0.35),
        inset 0 4px 12px rgba(255, 255, 255, 0.6),
        inset 0 -8px 16px rgba(120, 53, 15, 0.8);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: transform 0.05s ease;
    }
    .coin-inner {
      width: 162px;
      height: 162px;
      border-radius: 50%;
      border: 2px dashed rgba(120, 53, 15, 0.45);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #451a03;
      font-weight: 900;
      font-size: 36px;
      letter-spacing: 1px;
      text-shadow: 0 1px 0 rgba(255, 255, 255, 0.5);
    }
    #coin:active { transform: scale(0.93); }

    .float-num {
      position: absolute;
      font-size: 26px;
      font-weight: 900;
      color: #fde047;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.8);
      pointer-events: none;
      animation: floatUp 0.75s ease-out forwards;
    }
    @keyframes floatUp {
      0% { opacity: 1; transform: translateY(0) scale(1); }
      100% { opacity: 0; transform: translateY(-85px) scale(1.2); }
    }

    .bottom-panel {
      width: 100%;
      max-width: 400px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .energy-card {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.08);
      padding: 12px 14px;
      border-radius: 16px;
    }
    .energy-header {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 8px;
      color: #e4e4e7;
    }
    .bar-track {
      width: 100%;
      height: 10px;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 99px;
      overflow: hidden;
    }
    #bar-fill {
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, #f59e0b, #ef4444);
      border-radius: 99px;
      transition: width 0.15s ease;
    }

    .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .btn {
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 16px;
      padding: 13px 10px;
      background: rgba(255, 255, 255, 0.08);
      color: #fff;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
    }
    .btn span.cost { color: #fbbf24; font-size: 12px; }
    .btn:active:not(:disabled) { transform: scale(0.97); }
    .btn:disabled { opacity: 0.35; cursor: not-allowed; }
    .btn-daily {
      grid-column: span 2;
      background: linear-gradient(90deg, #6366f1, #8b5cf6);
      border: none;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <div class="top-bar">
    <div class="player-info" id="user">Player</div>
    <div class="rank-badge" id="rank">Bronze</div>
  </div>

  <div class="score-area">
    <div class="score-row">
      <div class="mini-coin">L</div>
      <div id="score">0</div>
    </div>
    <div class="sub-stats">
      <div>Tap: <span id="tap-stat">+1</span></div>
      <div>Auto: <span id="auto-stat">+0/s</span></div>
    </div>
  </div>

  <div class="coin-stage" id="stage">
    <button id="coin">
      <div class="coin-inner">LOADZ</div>
    </button>
  </div>

  <div class="bottom-panel">
    <div class="energy-card">
      <div class="energy-header">
        <span>⚡ Energy</span>
        <span id="energy-text">100 / 100</span>
      </div>
      <div class="bar-track"><div id="bar-fill"></div></div>
    </div>

    <div class="grid">
      <button class="btn" id="btn-tap">
        <div>⚡ Multitap (+1)</div>
        <span class="cost" id="tap-cost">25 coins</span>
      </button>
      <button class="btn" id="btn-auto">
        <div>🤖 Auto Bot (+1/s)</div>
        <span class="cost" id="auto-cost">50 coins</span>
      </button>
      <button class="btn btn-daily" id="btn-daily">🎁 Claim Daily Reward (+250)</button>
    </div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
      if (tg.setHeaderColor) tg.setHeaderColor("#09090b");
    }

    const firstName = tg?.initDataUnsafe?.user?.first_name || "Player";
    document.getElementById("user").textContent = `👤 ${firstName}`;

    let score = Number(localStorage.getItem("g_score") || 0);
    let tapPower = Number(localStorage.getItem("g_tap") || 1);
    let autoRate = Number(localStorage.getItem("g_auto") || 0);
    let maxEnergy = 100;
    let energy = Number(localStorage.getItem("g_energy") ?? maxEnergy);
    let lastDaily = Number(localStorage.getItem("g_daily") || 0);

    const scoreEl = document.getElementById("score");
    const rankEl = document.getElementById("rank");
    const tapStatEl = document.getElementById("tap-stat");
    const autoStatEl = document.getElementById("auto-stat");
    const energyTextEl = document.getElementById("energy-text");
    const barFillEl = document.getElementById("bar-fill");
    const btnTap = document.getElementById("btn-tap");
    const btnAuto = document.getElementById("btn-auto");
    const btnDaily = document.getElementById("btn-daily");
    const stage = document.getElementById("stage");

    function tapCost() { return tapPower * 25; }
    function autoCost() { return (autoRate + 1) * 50; }

    function getRank(s) {
      if (s >= 10000) return "💎 Diamond";
      if (s >= 2500) return "🥇 Gold";
      if (s >= 500) return "🥈 Silver";
      return "🥉 Bronze";
    }

    function updateUI() {
      const whole = Math.floor(score);
      scoreEl.textContent = whole.toLocaleString();
      rankEl.textContent = getRank(whole);
      tapStatEl.textContent = `+${tapPower}`;
      autoStatEl.textContent = `+${autoRate}/s`;
      energyTextEl.textContent = `${energy} / ${maxEnergy}`;
      barFillEl.style.width = `${(energy / maxEnergy) * 100}%`;

      document.getElementById("tap-cost").textContent = `${tapCost()} coins`;
      btnTap.disabled = score < tapCost();

      document.getElementById("auto-cost").textContent = `${autoCost()} coins`;
      btnAuto.disabled = score < autoCost();

      const canClaim = Date.now() - lastDaily > 86400000;
      btnDaily.textContent = canClaim ? "🎁 Claim Daily Reward (+250)" : "✅ Daily Reward Claimed";
      btnDaily.disabled = !canClaim;

      localStorage.setItem("g_score", score);
      localStorage.setItem("g_tap", tapPower);
      localStorage.setItem("g_auto", autoRate);
      localStorage.setItem("g_energy", energy);
      localStorage.setItem("g_daily", lastDaily);
    }

    function spawnFloat(e, amount) {
      const rect = stage.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      const el = document.createElement("div");
      el.className = "float-num";
      el.textContent = `+${amount}`;
      el.style.left = `${(clientX || rect.left + rect.width / 2) - rect.left - 15}px`;
      el.style.top = `${(clientY || rect.top + rect.height / 2) - rect.top - 20}px`;
      stage.appendChild(el);
      setTimeout(() => el.remove(), 750);
    }

    document.getElementById("coin").addEventListener("click", (e) => {
      if (energy <= 0) return;
      score += tapPower;
      energy -= 1;
      spawnFloat(e, tapPower);
      tg?.HapticFeedback?.impactOccurred("medium");
      updateUI();
