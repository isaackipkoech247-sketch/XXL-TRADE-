# XXL-TRADE-
Make it in real time 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TradeFlow · real‑time trading simulator</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
      margin: 0;
      padding: 0;
    }
    body {
      background: linear-gradient(145deg, #0b0f1c 0%, #1a1f30 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }
    .app {
      max-width: 1200px;
      width: 100%;
      background: rgba(18, 25, 40, 0.85);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(90, 170, 255, 0.2);
      border-radius: 40px;
      box-shadow: 0 25px 50px -10px rgba(0, 0, 0, 0.7), 0 0 0 1px rgba(70, 130, 200, 0.2);
      padding: 28px;
    }
    h1 {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 500;
      font-size: 1.9rem;
      letter-spacing: -0.5px;
      color: #eef5ff;
      margin-bottom: 20px;
    }
    h1 span {
      background: #1e2b42;
      padding: 6px 14px;
      border-radius: 60px;
      font-size: 0.9rem;
      font-weight: 400;
      color: #8ab4ff;
      border: 1px solid #2f4470;
    }
    .dashboard {
      display: flex;
      flex-wrap: wrap;
      gap: 22px;
    }
    .panel {
      background: #0f1422;
      border-radius: 28px;
      border: 1px solid #27334f;
      padding: 22px;
      box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.02), 0 10px 20px -8px #00000080;
    }
    .left {
      flex: 1.2;
      min-width: 280px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }
    .right {
      flex: 2;
      min-width: 380px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }
    .balance-card {
      background: linear-gradient(135deg, #101b2b, #0b121e);
      border-radius: 22px;
      padding: 22px 20px;
      border: 1px solid #2a3a5a;
    }
    .balance-label {
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #7b90b0;
    }
    .balance-value {
      font-size: 3rem;
      font-weight: 600;
      color: #b7d0ff;
      line-height: 1.1;
      margin: 6px 0 4px;
      text-shadow: 0 0 20px #1e90ff40;
    }
    .balance-sub {
      color: #a0b8da;
      font-size: 0.9rem;
      display: flex;
      justify-content: space-between;
      margin-top: 12px;
      border-top: 1px dashed #2e3f5a;
      padding-top: 12px;
    }
    .unlock-badge {
      background: #1e2b3c;
      border-radius: 50px;
      padding: 4px 12px;
      font-size: 0.8rem;
      color: #ffb86b;
      border: 1px solid #c97e2e50;
    }
    .unlock-badge.unlocked {
      color: #6fcf97;
      border-color: #2e8b57;
      background: #1a302a;
    }
    .action-group {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 8px;
    }
    .input-field {
      flex: 1;
      min-width: 130px;
      background: #0b111e;
      border: 1px solid #2a3a5a;
      border-radius: 40px;
      padding: 12px 18px;
      color: white;
      font-size: 1rem;
      outline: none;
      transition: 0.2s;
    }
    .input-field:focus {
      border-color: #3f7eff;
      box-shadow: 0 0 0 3px #1e3f7a50;
    }
    button {
      background: #1e3a5f;
      border: none;
      border-radius: 40px;
      padding: 12px 22px;
      font-weight: 500;
      font-size: 0.95rem;
      color: #d6e5ff;
      cursor: pointer;
      transition: 0.15s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      border: 1px solid #2c4b78;
      box-shadow: 0 4px 6px #00000030;
      white-space: nowrap;
    }
    button:hover {
      background: #264d7c;
      border-color: #3e6da0;
      color: white;
      transform: scale(1.02);
    }
    button:active {
      transform: scale(0.98);
    }
    button.primary {
      background: #1f4a8f;
      border-color: #3f7eff;
      color: white;
    }
    button.primary:hover {
      background: #2a5eb0;
    }
    button.warning {
      background: #4a2e1e;
      border-color: #b87c3c;
      color: #ffd9a3;
    }
    button.warning:hover {
      background: #5e3c25;
    }
    button:disabled {
      opacity: 0.35;
      pointer-events: none;
      filter: grayscale(0.5);
    }
    .market-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #0d1423;
      border-radius: 20px;
      padding: 14px 18px;
      border: 1px solid #263450;
      margin-bottom: 10px;
    }
    .market-name {
      font-weight: 500;
      color: #c6d9ff;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .market-price {
      font-size: 1.3rem;
      font-weight: 600;
      color: #b3ceff;
      font-variant-numeric: tabular-nums;
    }
    .price-up {
      color: #6fcf97;
    }
    .price-down {
      color: #f28b82;
    }
    .trade-buttons {
      display: flex;
      gap: 8px;
    }
    .trade-buttons button {
      padding: 8px 18px;
      font-size: 0.8rem;
      border-radius: 30px;
    }
    .history-item {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      padding: 10px 14px;
      background: #0b111e;
      border-radius: 16px;
      border-left: 4px solid #2f5a9c;
      margin-bottom: 6px;
      color: #b8c9e8;
    }
    .history-item.profit {
      border-left-color: #2e8b57;
    }
    .history-item.loss {
      border-left-color: #b34141;
    }
    .scroll-area {
      max-height: 180px;
      overflow-y: auto;
      padding-right: 4px;
    }
    .scroll-area::-webkit-scrollbar {
      width: 4px;
    }
    .scroll-area::-webkit-scrollbar-thumb {
      background: #2a3a5a;
      border-radius: 10px;
    }
    .status-msg {
      font-size: 0.85rem;
      color: #9bb2d6;
      margin-top: 6px;
      background: #0d1423;
      padding: 8px 14px;
      border-radius: 30px;
      border: 1px solid #27334f;
      transition: 0.2s;
    }
    .flex-between {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .mt-2 {
      margin-top: 10px;
    }
    .text-muted {
      color: #7b90b0;
      font-size: 0.8rem;
    }
    .profit-text {
      color: #6fcf97;
    }
    .loss-text {
      color: #f28b82;
    }
  </style>
</head>
<body>
<div class="app">
  <h1>
    📈 TradeFlow
    <span>real‑time simulation</span>
  </h1>

  <div class="dashboard">
    <!-- LEFT PANEL: Balance, deposit, withdraw, unlock -->
    <div class="left panel">
      <div class="balance-card">
        <div class="balance-label">TOTAL BALANCE</div>
        <div class="balance-value" id="balanceDisplay">$0.00</div>
        <div class="balance-sub">
          <span>💵 Available</span>
          <span class="unlock-badge" id="unlockBadge">🔒 locked</span>
        </div>
      </div>

      <div>
        <div style="font-size:0.85rem; color:#8aa3cc; margin-bottom:8px;">💰 DEPOSIT (min $3)</div>
        <div class="action-group">
          <input type="number" id="depositInput" class="input-field" placeholder="Amount" min="3" step="0.5" value="3">
          <button id="depositBtn" class="primary">Deposit</button>
        </div>
        <div class="text-muted mt-2" id="depositHint">Minimum deposit $3</div>
      </div>

      <div>
        <div style="font-size:0.85rem; color:#8aa3cc; margin-bottom:8px;">🔓 UNLOCK WITHDRAWAL ($2 fee)</div>
        <div class="action-group">
          <button id="unlockBtn" class="warning">Pay $2 to unlock</button>
        </div>
        <div class="text-muted mt-2" id="unlockHint">Unlock to enable withdrawals</div>
      </div>

      <div>
        <div style="font-size:0.85rem; color:#8aa3cc; margin-bottom:8px;">💸 WITHDRAW</div>
        <div class="action-group">
          <input type="number" id="withdrawInput" class="input-field" placeholder="Amount" min="0.01" step="0.5">
          <button id="withdrawBtn">Withdraw</button>
        </div>
        <div class="text-muted mt-2" id="withdrawHint">Withdrawal available after unlocking</div>
      </div>

      <div style="margin-top:6px;">
        <div style="font-size:0.85rem; color:#8aa3cc; margin-bottom:8px;">📋 RECENT TRADES</div>
        <div class="scroll-area" id="tradeHistory">
          <div class="history-item">No trades yet</div>
        </div>
      </div>
    </div>

    <!-- RIGHT PANEL: Live market & trading -->
    <div class="right panel">
      <div class="flex-between">
        <div style="font-weight:500; color:#c6d9ff;">⚡ LIVE MARKETS</div>
        <div class="text-muted" id="lastUpdate">updating…</div>
      </div>

      <!-- Market 1 -->
      <div class="market-row">
        <div>
          <div class="market-name">🟠 BTC/USD</div>
          <div class="market-price" id="btcPrice">$0.00</div>
        </div>
        <div class="trade-buttons">
          <button class="buyBtn" data-pair="BTC" data-action="buy" style="background:#1e4a3a; border-color:#2e8b57;">Buy</button>
          <button class="sellBtn" data-pair="BTC" data-action="sell" style="background:#4a2a2a; border-color:#b34141;">Sell</button>
        </div>
      </div>

      <!-- Market 2 -->
      <div class="market-row">
        <div>
          <div class="market-name">🔵 ETH/USD</div>
          <div class="market-price" id="ethPrice">$0.00</div>
        </div>
        <div class="trade-buttons">
          <button class="buyBtn" data-pair="ETH" data-action="buy" style="background:#1e4a3a; border-color:#2e8b57;">Buy</button>
          <button class="sellBtn" data-pair="ETH" data-action="sell" style="background:#4a2a2a; border-color:#b34141;">Sell</button>
        </div>
      </div>

      <!-- Market 3 -->
      <div class="market-row">
        <div>
          <div class="market-name">🟡 SOL/USD</div>
          <div class="market-price" id="solPrice">$0.00</div>
        </div>
        <div class="trade-buttons">
          <button class="buyBtn" data-pair="SOL" data-action="buy" style="background:#1e4a3a; border-color:#2e8b57;">Buy</button>
          <button class="sellBtn" data-pair="SOL" data-action="sell" style="background:#4a2a2a; border-color:#b34141;">Sell</button>
        </div>
      </div>

      <!-- Trade size -->
      <div style="margin-top:6px;">
        <div style="font-size:0.85rem; color:#8aa3cc; margin-bottom:8px;">🔢 TRADE SIZE (USD)</div>
        <div class="action-group">
          <input type="number" id="tradeAmount" class="input-field" placeholder="Amount" min="0.5" step="0.5" value="1">
          <span style="color:#9bb2d6; font-size:0.9rem; align-self:center;">per trade</span>
        </div>
      </div>

      <div class="status-msg" id="statusMessage">
        💡 Deposit at least $3 to start trading.
      </div>
    </div>
  </div>
</div>

<script>
  (function() {
    // ---- STATE ----
    let balance = 0.00;
    let isUnlocked = false;          // withdrawal locked by default
    let btcPrice = 63000.00;
    let ethPrice = 3400.00;
    let solPrice = 150.00;

    // Trade history (last 10)
    let tradeHistory = [];

    // DOM elements
    const balanceDisplay = document.getElementById('balanceDisplay');
    const unlockBadge = document.getElementById('unlockBadge');
    const depositInput = document.getElementById('depositInput');
    const depositBtn = document.getElementById('depositBtn');
    const unlockBtn = document.getElementById('unlockBtn');
    const withdrawInput = document.getElementById('withdrawInput');
    const withdrawBtn = document.getElementById('withdrawBtn');
    const tradeAmount = document.getElementById('tradeAmount');
    const tradeHistoryDiv = document.getElementById('tradeHistory');
    const btcPriceEl = document.getElementById('btcPrice');
    const ethPriceEl = document.getElementById('ethPrice');
    const solPriceEl = document.getElementById('solPrice');
    const statusMsg = document.getElementById('statusMessage');
    const lastUpdate = document.getElementById('lastUpdate');
    const depositHint = document.getElementById('depositHint');
    const unlockHint = document.getElementById('unlockHint');
    const withdrawHint = document.getElementById('withdrawHint');

    // ---- UTILS ----
    function formatMoney(amount) {
      return '$' + amount.toFixed(2);
    }

    function updateUI() {
      // Balance
      balanceDisplay.textContent = formatMoney(balance);

      // Unlock badge
      if (isUnlocked) {
        unlockBadge.textContent = '🔓 unlocked';
        unlockBadge.classList.add('unlocked');
      } else {
        unlockBadge.textContent = '🔒 locked';
        unlockBadge.classList.remove('unlocked');
      }

      // Withdraw hint
      if (!isUnlocked) {
        withdrawHint.textContent = '⚠️ Unlock withdrawal first (pay $2)';
        withdrawBtn.disabled = true;
      } else {
        withdrawHint.textContent = '✅ Withdrawal unlocked';
        withdrawBtn.disabled = false;
      }

      // Deposit hint
      if (balance < 3 && !isUnlocked) {
        depositHint.textContent = 'Minimum deposit $3 to start';
      } else {
        depositHint.textContent = 'Minimum deposit $3';
      }

      // Render history
      renderTradeHistory();

      // Update market prices in UI
      btcPriceEl.textContent = formatMoney(btcPrice);
      ethPriceEl.textContent = formatMoney(ethPrice);
      solPriceEl.textContent = formatMoney(solPrice);

      // Update last update time
      lastUpdate.textContent = 'updated ' + new Date().toLocaleTimeString();
    }

    function renderTradeHistory() {
      if (tradeHistory.length === 0) {
        tradeHistoryDiv.innerHTML = '<div class="history-item">No trades yet</div>';
        return;
      }
      let html = '';
      // show last 8, newest first
      const recent = tradeHistory.slice(-8).reverse();
      recent.forEach(trade => {
        const profitClass = trade.profit >= 0 ? 'profit' : 'loss';
        const profitSymbol = trade.profit >= 0 ? '▲' : '▼';
        const profitColor = trade.profit >= 0 ? 'profit-text' : 'loss-text';
        html += `<div class="history-item ${profitClass}">
          <span>${trade.pair} ${trade.action.toUpperCase()} ${formatMoney(trade.amount)}</span>
          <span class="${profitColor}">${profitSymbol} ${formatMoney(Math.abs(trade.profit))}</span>
        </div>`;
      });
      tradeHistoryDiv.innerHTML = html;
    }

    // ---- DEPOSIT ----
    function deposit() {
      const raw = parseFloat(depositInput.value);
      if (isNaN(raw) || raw < 3) {
        statusMsg.textContent = '❌ Minimum deposit is $3.';
        return;
      }
      // deposit allowed
      balance += raw;
      depositInput.value = '';
      statusMsg.textContent = `✅ Deposited ${formatMoney(raw)}. Balance: ${formatMoney(balance)}`;
      updateUI();
    }

    // ---- UNLOCK WITHDRAWAL (pay $2) ----
    function unlockWithdrawal() {
      if (isUnlocked) {
        statusMsg.textContent = '🔓 Withdrawal already unlocked.';
        return;
      }
      if (balance < 2) {
        statusMsg.textContent = '❌ Insufficient balance to pay $2 unlock fee.';
        return;
      }
      balance -= 2.00;
      isUnlocked = true;
      statusMsg.textContent = `🔓 Withdrawal unlocked! $2 fee deducted. Balance: ${formatMoney(balance)}`;
      updateUI();
    }

    // ---- WITHDRAW ----
    function withdraw() {
      if (!isUnlocked) {
        statusMsg.textContent = '❌ Withdrawal locked. Pay $2 to unlock.';
        return;
      }
      const raw = parseFloat(withdrawInput.value);
      if (isNaN(raw) || raw <= 0) {
        statusMsg.textContent = '❌ Enter a valid withdrawal amount.';
        return;
      }
      if (raw > balance) {
        statusMsg.textContent = `❌ Insufficient balance. Available: ${formatMoney(balance)}`;
        return;
      }
      balance -= raw;
      withdrawInput.value = '';
      statusMsg.textContent = `✅ Withdrew ${formatMoney(raw)}. New balance: ${formatMoney(balance)}`;
      updateUI();
    }

    // ---- TRADE EXECUTION (realistic simulation) ----
    function executeTrade(pair, action, amountUSD) {
      if (amountUSD <= 0 || isNaN(amountUSD)) {
        statusMsg.textContent = '❌ Enter a valid trade amount.';
        return;
      }
      if (balance < amountUSD) {
        statusMsg.textContent = `❌ Insufficient balance. Need ${formatMoney(amountUSD)}.`;
        return;
      }
      // check minimum deposit condition? we allow trading if balance >0
      // but user must have deposited at least $3 at some point? we track indirectly.
      // However we still allow if balance >= amount.
      // Also ensure they deposited at least 3 once? we can use a flag but easier: just let them trade with any balance.

      // realistic price impact: simulate small slippage & fee (0.1%)
      const fee = amountUSD * 0.001;
      const netAmount = amountUSD - fee;

      // Simulate profit/loss based on random market movement between -3% and +3%
      const randomMove = (Math.random() * 6 - 3) / 100; // -3% to +3%
      let profit = netAmount * randomMove;

      // For sell, we reverse the sign? Actually both buy and sell can profit/loss.
      // For simplicity: if action === 'sell' and price goes down, profit positive; if buy and price goes up, profit positive.
      // But to keep it simple and realistic, we just use randomMove as the return on the trade.
      // We'll adjust so that "buy" profits when market goes up, "sell" profits when market goes down.
      let finalProfit = 0;
      if (action === 'buy') {
        finalProfit = netAmount * randomMove;
      } else { // sell
        finalProfit = netAmount * (-randomMove);
      }

      // Apply profit/loss to balance: first deduct the trade amount (stake), then add back stake + profit
      // But we want to reflect that money is tied up; we can simply adjust balance by profit.
      // Simpler: balance -= amountUSD (stake) then balance += netAmount + finalProfit? no.
      // Better: we keep stake not deducted until close? But this is immediate settlement, so we just add profit and subtract fee.
      // Realistic: you open a position, margin is locked. But we simplify: instant trade with fee and p&l.
      // So: balance = balance - fee + finalProfit (since stake is returned but we already have it in balance; we just adjust by p&l and fee)
      // Actually, if you buy $100 of BTC, you pay $100 and get BTC. Then price moves. If you immediately sell, you get $100 + profit - fee.
      // So net change = profit - fee. But we must also ensure we have enough balance to cover the trade.
      // Since we already checked balance >= amountUSD, we can just adjust by (finalProfit - fee) and keep balance.
      // But to be more realistic, we temporarily deduct amountUSD, then add back amountUSD + finalProfit - fee? That's equivalent to adding finalProfit - fee.
      // We'll do: balance -= fee; balance += finalProfit; but we need to ensure balance doesn't go negative due to loss? 
      // Loss can be > fee, but balance was >= amountUSD, and max loss is ~3% of amountUSD, so it's fine.
      // But to avoid negative if balance is very low? amountUSD <= balance, so max loss is 3% of amountUSD, which is <= 3% of balance, so safe.
      // So we just update.

      // However we also want to show trade history with profit/loss.
      // Let's also simulate a tiny spread? Not needed.

      // Deduct fee and add profit/loss.
      balance = balance - fee + finalProfit;

      // Ensure balance doesn't go negative (should not happen)
      if (balance < 0) balance = 0;

      // Record trade
      tradeHistory.push({
        pair: pair,
        action: action,
        amount: amountUSD,
        profit: finalProfit - fee, // net p&l after fee
        timestamp: Date.now()
      });

      // Keep history manageable
      if (tradeHistory.length > 20) tradeHistory.shift();

      // Status message
      const profitStr = (finalProfit - fee) >= 0 ? `+${formatMoney(finalProfit - fee)}` : `${formatMoney(finalProfit - fee)}`;
      statusMsg.textContent = `📊 ${action.toUpperCase()} ${pair} ${formatMoney(amountUSD)} → ${profitStr} (fee included)`;

      updateUI();
    }

    // ---- REAL-TIME PRICE UPDATES (simulated) ----
    function updatePrices() {
      // Random walk with small steps, plus mean reversion slightly
      const btcStep = (Math.random() - 0.5) * 40; // +/- 20
      const ethStep = (Math.random() - 0.5) * 4;   // +/- 2
      const solStep = (Math.random() - 0.5) * 0.8; // +/- 0.4

      btcPrice = Math.max(1000, btcPrice + btcStep);
      ethPrice = Math.max(100, ethPrice + ethStep);
      solPrice = Math.max(1, solPrice + solStep);

      // Round to 2 decimals
      btcPrice = Math.round(btcPrice * 100) / 100;
      ethPrice = Math.round(ethPrice * 100) / 100;
      solPrice = Math.round(solPrice * 100) / 100;

      // Update UI
      btcPriceEl.textContent = formatMoney(btcPrice);
      ethPriceEl.textContent = formatMoney(ethPrice);
      solPriceEl.textContent = formatMoney(solPrice);
      lastUpdate.textContent = 'updated ' + new Date().toLocaleTimeString();
    }

    // ---- EVENT LISTENERS ----
    depositBtn.addEventListener('click', deposit);

    unlockBtn.addEventListener('click', unlockWithdrawal);

    withdrawBtn.addEventListener('click', withdraw);

    // Trade buttons (buy/sell)
    document.querySelectorAll('.buyBtn, .sellBtn').forEach(btn => {
      btn.addEventListener('click', (e) => {
        const pair = btn.getAttribute('data-pair');
        const action = btn.getAttribute('data-action');
        const amount = parseFloat(tradeAmount.value);
        if (isNaN(amount) || amount <= 0) {
          statusMsg.textContent = '❌ Enter a valid trade amount.';
          return;
        }
        executeTrade(pair, action, amount);
      });
    });

    // Allow deposit on Enter
    depositInput.addEventListener('keypress', (e) => {
      if (e.key === 'Enter') deposit();
    });

    withdrawInput.addEventListener('keypress', (e) => {
      if (e.key === 'Enter') withdraw();
    });

    // Set initial prices
    btcPriceEl.textContent = formatMoney(btcPrice);
    ethPriceEl.textContent = formatMoney(ethPrice);
    solPriceEl.textContent = formatMoney(solPrice);

    // Update UI initially
    updateUI();

    // Start real-time price updates every 1.2 seconds (realistic tick)
    setInterval(updatePrices, 1200);

    // Also update UI after price changes to reflect history? not needed.

    // Initial status
    statusMsg.textContent = '💡 Deposit at least $3 to start trading.';
  })();
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Trading Dashboard · Real-Time UI/UX</title>
  <!-- Font Awesome for clean icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <!-- Google Fonts for modern typography -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: #0b0e14;
      color: #e9edf2;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }

    /* main dashboard container – mimics a pro trading terminal */
    .dashboard {
      width: 100%;
      max-width: 1440px;
      height: 100%;
      max-height: 900px;
      background: #131823;
      border-radius: 32px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.8), inset 0 1px 2px rgba(255, 255, 255, 0.03);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      border: 1px solid #262e3b;
    }

    /* ----- top navigation bar ----- */
    .navbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 28px;
      background: #0f131c;
      border-bottom: 1px solid #232a36;
    }

    .logo-area {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .logo-icon {
      background: linear-gradient(135deg, #2b8aff, #1c5ed6);
      width: 38px;
      height: 38px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      color: white;
      box-shadow: 0 6px 12px rgba(0, 100, 255, 0.25);
    }

    .logo-text {
      font-weight: 700;
      font-size: 1.4rem;
      letter-spacing: -0.5px;
      background: linear-gradient(135deg, #ffffff, #b0c8ff);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .nav-links {
      display: flex;
      gap: 28px;
      font-weight: 500;
      color: #9aa8b9;
      font-size: 0.95rem;
    }

    .nav-links span {
      cursor: default;
      transition: color 0.2s;
    }

    .nav-links span:hover,
    .nav-links .active {
      color: #ffffff;
    }

    .nav-links .active {
      font-weight: 600;
      color: #4a9eff;
      position: relative;
    }

    .nav-links .active::after {
      content: '';
      position: absolute;
      bottom: -20px;
      left: 0;
      width: 100%;
      height: 2px;
      background: #4a9eff;
      border-radius: 2px;
    }

    .user-profile {
      display: flex;
      align-items: center;
      gap: 18px;
    }

    .balance-chip {
      background: #1c2332;
      padding: 8px 16px;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.9rem;
      border: 1px solid #2e384b;
      color: #d0deff;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .balance-chip i {
      color: #3b9eff;
    }

    .avatar {
      width: 40px;
      height: 40px;
      background: #2a3446;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      color: #cddcff;
      border: 1px solid #3e4a60;
      cursor: default;
    }

    /* ----- main grid layout ----- */
    .main-grid {
      display: grid;
      grid-template-columns: 1fr 340px;
      flex: 1;
      overflow: hidden;
      gap: 1px;
      background: #232a36;
    }

    /* left side – chart + stats + order book */
    .chart-section {
      display: flex;
      flex-direction: column;
      background: #131823;
      overflow: hidden;
      padding: 18px 20px 14px 20px;
      gap: 16px;
    }

    /* asset header */
    .asset-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .asset-pair {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .pair-icon {
      background: #1f2a3f;
      width: 44px;
      height: 44px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
      color: #ffb347;
    }

    .pair-name {
      font-size: 1.7rem;
      font-weight: 700;
      letter-spacing: -0.5px;
    }

    .pair-name small {
      font-size: 1rem;
      font-weight: 400;
      color: #8899b0;
      margin-left: 8px;
    }

    .price-large {
      font-size: 2rem;
      font-weight: 700;
      font-variant-numeric: tabular-nums;
      letter-spacing: -0.5px;
    }

    .price-change {
      font-size: 0.95rem;
      font-weight: 600;
      background: #1e2b23;
      padding: 4px 10px;
      border-radius: 30px;
      color: #2bd67b;
      border: 1px solid #1e4a33;
      margin-left: 12px;
    }

    .badge-green {
      color: #2bd67b;
    }

    .badge-red {
      color: #ff5e6b;
    }

    /* chart canvas + volume simulation */
    .chart-container {
      position: relative;
      width: 100%;
      flex: 2;
      min-height: 200px;
      background: #0d121c;
      border-radius: 20px;
      padding: 12px 10px 0 10px;
      border: 1px solid #232e3e;
      box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.02);
      overflow: hidden;
    }

    #priceChart {
      width: 100%;
      height: 100%;
      display: block;
      border-radius: 14px;
      background: transparent;
    }

    /* volume / time axis placeholder */
    .chart-footer {
      display: flex;
      justify-content: space-between;
      padding: 8px 6px 0 6px;
      color: #6a7c94;
      font-size: 0.7rem;
      font-weight: 500;
      letter-spacing: 0.3px;
      text-transform: uppercase;
    }

    /* stats row */
    .stats-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .stat-card {
      background: #0f141e;
      border: 1px solid #242d3c;
      border-radius: 16px;
      padding: 12px 14px;
      transition: 0.1s ease;
    }

    .stat-label {
      font-size: 0.7rem;
      color: #7f8da3;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      font-weight: 600;
    }

    .stat-value {
      font-size: 1.25rem;
      font-weight: 700;
      margin-top: 6px;
      font-variant-numeric: tabular-nums;
    }

    /* order book (depth) – minimal visual */
    .order-book {
      background: #0f141e;
      border: 1px solid #242d3c;
      border-radius: 20px;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .order-book-header {
      display: flex;
      justify-content: space-between;
      color: #9aa9bd;
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .order-row {
      display: flex;
      justify-content: space-between;
      font-size: 0.9rem;
      font-variant-numeric: tabular-nums;
      font-weight: 500;
    }

    .ask {
      color: #ff7b7b;
    }

    .bid {
      color: #4cd964;
    }

    .depth-bar {
      height: 6px;
      background: #1e2532;
      border-radius: 10px;
      overflow: hidden;
      margin: 4px 0;
    }

    .depth-fill-ask {
      height: 100%;
      background: rgba(255, 90, 90, 0.6);
      border-radius: 10px;
    }

    .depth-fill-bid {
      height: 100%;
      background: rgba(75, 217, 100, 0.6);
      border-radius: 10px;
    }

    /* right panel – watchlist + trade history */
    .right-panel {
      background: #0f131c;
      display: flex;
      flex-direction: column;
      padding: 18px 16px;
      gap: 18px;
      overflow-y: auto;
      border-left: 1px solid #232a36;
    }

    .watchlist-header {
      display: flex;
      justify-content: space-between;
      color: #97a5b9;
      font-weight: 600;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 12px;
    }

    .watchlist-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 0;
      border-bottom: 1px solid #1e2532;
      font-weight: 500;
    }

    .ticker {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .ticker-icon {
      width: 32px;
      height: 32px;
      background: #1b2433;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      color: #ffb347;
    }

    .ticker-name {
      font-size: 0.95rem;
      font-weight: 600;
    }

    .ticker-price {
      font-variant-numeric: tabular-nums;
      font-weight: 600;
    }

    .ticker-change {
      font-size: 0.75rem;
      font-weight: 600;
      padding: 4px 8px;
      border-radius: 30px;
      background: #1e2b23;
      color: #2bd67b;
      min-width: 64px;
      text-align: center;
    }

    .ticker-change.red {
      background: #2b1e23;
      color: #ff5e6b;
    }

    /* recent trades / order history */
    .history-section {
      margin-top: 12px;
    }

    .history-header {
      display: flex;
      justify-content: space-between;
      color: #97a5b9;
      font-weight: 600;
      font-size: 0.8rem;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    .trade-item {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      padding: 8px 0;
      border-bottom: 1px solid #1c2332;
      color: #b7c3d6;
    }

    .trade-side {
      font-weight: 700;
      min-width: 42px;
    }

    .trade-side.buy {
      color: #4cd964;
    }

    .trade-side.sell {
      color: #ff6b6b;
    }

    .trade-price {
      font-weight: 600;
      font-variant-numeric: tabular-nums;
    }

    /* scrollbar styling */
    .right-panel::-webkit-scrollbar {
      width: 5px;
    }

    .right-panel::-webkit-scrollbar-track {
      background: #0b0e14;
    }

    .right-panel::-webkit-scrollbar-thumb {
      background: #2a3446;
      border-radius: 10px;
    }

    /* responsive tweaks */
    @media (max-width: 1000px) {
      .main-grid {
        grid-template-columns: 1fr;
        overflow-y: auto;
      }
      .dashboard {
        height: auto;
        max-height: none;
      }
      .right-panel {
        border-left: none;
        border-top: 1px solid #232a36;
      }
    }
  </style>
</head>
<body>
  <div class="dashboard">
    <!-- top navigation bar -->
    <div class="navbar">
      <div class="logo-area">
        <div class="logo-icon"><i class="fas fa-chart-line"></i></div>
        <div class="logo-text">ApexTrade</div>
      </div>
      <div class="nav-links">
        <span class="active">Dashboard</span>
        <span>Markets</span>
        <span>Portfolio</span>
        <span>Orders</span>
        <span>Analytics</span>
      </div>
      <div class="user-profile">
        <div class="balance-chip">
          <i class="fas fa-wallet"></i> $12,480.55
        </div>
        <div class="avatar">JD</div>
      </div>
    </div>

    <!-- main content grid: left chart + right panel -->
    <div class="main-grid">
      <!-- LEFT: chart & order book -->
      <div class="chart-section">
        <!-- asset header -->
        <div class="asset-header">
          <div class="asset-pair">
            <div class="pair-icon"><i class="fab fa-bitcoin"></i></div>
            <div class="pair-name">BTC/USD <small>Bitcoin</small></div>
          </div>
          <div style="display: flex; align-items: center;">
            <div class="price-large" id="livePrice">$64,320.40</div>
            <div class="price-change" id="liveChange">+2.34%</div>
          </div>
        </div>

        <!-- live chart canvas -->
        <div class="chart-container">
          <canvas id="priceChart"></canvas>
        </div>
        <div class="chart-footer">
          <span>1H</span>
          <span>4H</span>
          <span>1D</span>
          <span>1W</span>
          <span>Volume 1.24B</span>
        </div>

        <!-- key stats -->
        <div class="stats-row">
          <div class="stat-card">
            <div class="stat-label">24h High</div>
            <div class="stat-value" id="high24">$65,210</div>
          </div>
          <div class="stat-card">
            <div class="stat-label">24h Low</div>
            <div class="stat-value" id="low24">$62,890</div>
          </div>
          <div class="stat-card">
            <div class="stat-label">24h Vol</div>
            <div class="stat-value">38.2K BTC</div>
          </div>
          <div class="stat-card">
            <div class="stat-label">Market Cap</div>
            <div class="stat-value">$1.26T</div>
          </div>
        </div>

        <!-- order book (depth) -->
        <div class="order-book">
          <div class="order-book-header">
            <span>Order Book</span>
            <span>Depth</span>
          </div>
          <!-- ask rows -->
          <div class="order-row">
            <span class="ask">$64,355</span>
            <span>0.42 BTC</span>
          </div>
          <div class="depth-bar"><div class="depth-fill-ask" style="width: 70%"></div></div>
          <div class="order-row">
            <span class="ask">$64,340</span>
            <span>1.20 BTC</span>
          </div>
          <div class="depth-bar"><div class="depth-fill-ask" style="width: 45%"></div></div>
          <!-- spread / divider -->
          <div style="text-align: center; color: #6f7f98; font-size: 0.75rem; margin: 6px 0;">— Spread 0.03% —</div>
          <!-- bid rows -->
          <div class="order-row">
            <span class="bid">$64,298</span>
            <span>2.15 BTC</span>
          </div>
          <div class="depth-bar"><div class="depth-fill-bid" style="width: 88%"></div></div>
          <div class="order-row">
            <span class="bid">$64,280</span>
            <span>0.94 BTC</span>
          </div>
          <div class="depth-bar"><div class="depth-fill-bid" style="width: 52%"></div></div>
        </div>
      </div>

      <!-- RIGHT: watchlist & trade history -->
      <div class="right-panel">
        <!-- watchlist -->
        <div>
          <div class="watchlist-header">
            <span>Watchlist</span>
            <i class="fas fa-plus" style="opacity: 0.6;"></i>
          </div>
          <div class="watchlist-item">
            <div class="ticker">
              <div class="ticker-icon"><i class="fab fa-bitcoin"></i></div>
              <div class="ticker-name">BTC</div>
            </div>
            <div class="ticker-price" id="btcWatch">$64,320</div>
            <div class="ticker-change" id="btcChangeWatch">+2.34%</div>
          </div>
          <div class="watchlist-item">
            <div class="ticker">
              <div class="ticker-icon"><i class="fab fa-ethereum"></i></div>
              <div class="ticker-name">ETH</div>
            </div>
            <div class="ticker-price">$3,412.20</div>
            <div class="ticker-change">+1.12%</div>
          </div>
          <div class="watchlist-item">
            <div class="ticker">
              <div class="ticker-icon"><i class="fas fa-coins"></i></div>
              <div class="ticker-name">SOL</div>
            </div>
            <div class="ticker-price">$148.65</div>
            <div class="ticker-change red">-0.43%</div>
          </div>
          <div class="watchlist-item">
            <div class="ticker">
              <div class="ticker-icon"><i class="fas fa-chart-simple"></i></div>
              <div class="ticker-name">LINK</div>
            </div>
            <div class="ticker-price">$18.32</div>
            <div class="ticker-change">+3.08%</div>
          </div>
        </div>

        <!-- recent trades -->
        <div class="history-section">
          <div class="history-header">
            <span>Recent Trades</span>
            <i class="fas fa-rotate-right" style="opacity: 0.6;"></i>
          </div>
          <div class="trade-item">
            <span class="trade-side buy">BUY</span>
            <span>0.025 BTC</span>
            <span class="trade-price">$64,312.50</span>
            <span style="color: #6b7c95;">12:34:22</span>
          </div>
          <div class="trade-item">
            <span class="trade-side sell">SELL</span>
            <span>0.12 BTC</span>
            <span class="trade-price">$64,298.10</span>
            <span style="color: #6b7c95;">12:33:05</span>
          </div>
          <div class="trade-item">
            <span class="trade-side buy">BUY</span>
            <span>0.50 BTC</span>
            <span class="trade-price">$64,280.00</span>
            <span style="color: #6b7c95;">12:31:47</span>
          </div>
          <div class="trade-item">
            <span class="trade-side sell">SELL</span>
            <span>0.08 BTC</span>
            <span class="trade-price">$64,340.75</span>
            <span style="color: #6b7c95;">12:30:12</span>
          </div>
          <div class="trade-item">
            <span class="trade-side buy">BUY</span>
            <span>1.20 BTC</span>
            <span class="trade-price">$64,290.30</span>
            <span style="color: #6b7c95;">12:28:56</span>
          </div>
        </div>

        <!-- placeholder for potential extra widget -->
        <div style="margin-top: 10px; border-top: 1px solid #1e2532; padding-top: 16px; color: #6a7c94; font-size: 0.8rem; display: flex; justify-content: center;">
          <i class="fas fa-circle" style="color: #4cd964; font-size: 8px; margin-right: 8px; align-self: center;"></i> Live data simulated
        </div>
      </div>
    </div>
  </div>

  <script>
    (function() {
      // ----- REALISTIC REAL-TIME CHART + PRICE UPDATES -----
      const canvas = document.getElementById('priceChart');
      const ctx = canvas.getContext('2d');

      // initial price data (last 30 points)
      let priceData = [];
      let basePrice = 64320.40;
      for (let i = 0; i < 30; i++) {
        // generate realistic random walk
        let variation = (Math.random() - 0.5) * 180;
        priceData.push(basePrice + variation + Math.sin(i * 0.4) * 35);
      }

      // DOM elements to update
      const livePriceEl = document.getElementById('livePrice');
      const liveChangeEl = document.getElementById('liveChange');
      const high24El = document.getElementById('high24');
      const low24El = document.getElementById('low24');
      const btcWatchEl = document.getElementById('btcWatch');
      const btcChangeWatchEl = document.getElementById('btcChangeWatch');

      // Store current high / low for the session (simulated)
      let sessionHigh = Math.max(...priceData);
      let sessionLow = Math.min(...priceData);
      let currentPrice = priceData[priceData.length - 1];

      // Format helpers
      const formatPrice = (val) => {
        return val.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
      };

      // update price change percentage based on first point (reference)
      function updatePercentage() {
        const firstPrice = priceData[0];
        const changePercent = ((currentPrice - firstPrice) / firstPrice) * 100;
        const sign = changePercent >= 0 ? '+' : '';
        liveChangeEl.textContent = `${sign}${changePercent.toFixed(2)}%`;
        if (changePercent >= 0) {
          liveChangeEl.style.color = '#2bd67b';
          liveChangeEl.style.background = '#1e2b23';
          liveChangeEl.style.borderColor = '#1e4a33';
        } else {
          liveChangeEl.style.color = '#ff5e6b';
          liveChangeEl.style.background = '#2b1e23';
          liveChangeEl.style.borderColor = '#4a1e23';
        }
        // also update the watchlist change for BTC
        btcChangeWatchEl.textContent = `${sign}${changePercent.toFixed(2)}%`;
        if (changePercent >= 0) {
          btcChangeWatchEl.style.background = '#1e2b23';
          btcChangeWatchEl.style.color = '#2bd67b';
        } else {
          btcChangeWatchEl.style.background = '#2b1e23';
          btcChangeWatchEl.style.color = '#ff5e6b';
        }
      }

      // draw chart
      function drawChart() {
        const width = canvas.clientWidth;
        const height = canvas.clientHeight;
        if (width === 0 || height === 0) return;

        // set canvas resolution for crisp rendering
        const dpr = window.devicePixelRatio || 1;
        canvas.width = width * dpr;
        canvas.height = height * dpr;
        ctx.scale(dpr, dpr);

        ctx.clearRect(0, 0, width, height);

        // find min and max for scaling
        const min = Math.min(...priceData) * 0.998; // little padding
        const max = Math.max(...priceData) * 1.002;
        const range = max - min || 1;
        const paddingY = 12;
        const chartHeight = height - 2 * paddingY;

        const xStep = width / (priceData.length - 1);

        // draw grid lines (subtle)
        ctx.strokeStyle = '#1e2735';
        ctx.lineWidth = 0.8;
        for (let i = 0; i <= 4; i++) {
          const y = paddingY + (chartHeight / 4) * i;
          ctx.beginPath();
          ctx.moveTo(0, y);
          ctx.lineTo(width, y);
          ctx.stroke();
        }

        // draw area fill under the curve
        const gradient = ctx.createLinearGradient(0, paddingY, 0, height - paddingY);
        gradient.addColorStop(0, 'rgba(74, 158, 255, 0.25)');
        gradient.addColorStop(0.8, 'rgba(74, 158, 255, 0.02)');

        ctx.beginPath();
        for (let i = 0; i < priceData.length; i++) {
          const x = i * xStep;
          const y = paddingY + chartHeight - ((priceData[i] - min) / range) * chartHeight;
          if (i === 0) ctx.moveTo(x, y);
          else ctx.lineTo(x, y);
        }
        // close path along bottom for fill
        ctx.lineTo(width, height - paddingY);
        ctx.lineTo(0, height - paddingY);
        ctx.closePath();
        ctx.fillStyle = gradient;
        ctx.fill();

        // draw the main line
        ctx.beginPath();
        for (let i = 0; i < priceData.length; i++) {
          const x = i * xStep;
          const y = paddingY + chartHeight - ((priceData[i] - min) / range) * chartHeight;
          if (i === 0) ctx.moveTo(x, y);
          else ctx.lineTo(x, y);
        }
        ctx.strokeStyle = '#4a9eff';
        ctx.lineWidth = 2.2;
        ctx.stroke();

        // draw current price point
        const lastX = (priceData.length - 1) * xStep;
        const lastY = paddingY + chartHeight - ((priceData[priceData.length - 1] - min) / range) * chartHeight;
        ctx.beginPath();
        ctx.arc(lastX, lastY, 5, 0, 2 * Math.PI);
        ctx.fillStyle = '#4a9eff';
        ctx.shadowColor = '#4a9eff';
        ctx.shadowBlur = 12;
        ctx.fill();
        ctx.shadowBlur = 0; // reset
      }

      // update all DOM elements with new price
      function updateUI() {
        currentPrice = priceData[priceData.length - 1];
        livePriceEl.textContent = `$${formatPrice(currentPrice)}`;
        btcWatchEl.textContent = `$${formatPrice(currentPrice)}`;

        // update session high/low
        if (currentPrice > sessionHigh) sessionHigh = currentPrice;
        if (currentPrice < sessionLow) sessionLow = currentPrice;
        high24El.textContent = `$${formatPrice(sessionHigh)}`;
        low24El.textContent = `$${formatPrice(sessionLow)}`;

        updatePercentage();
        drawChart();
      }

      // simulate new price tick every 1.8 seconds (realistic interval)
      function simulateTick() {
        // random walk with small drift
        const last = priceData[priceData.length - 1];
        const drift = (Math.random() - 0.49) * 30; // slightly upward bias
        let newPrice = last + drift;
        // keep within reasonable range for visual stability (avoid huge spikes)
        const globalMin = Math.min(...priceData) - 200;
        const globalMax = Math.max(...priceData) + 200;
        if (newPrice > globalMax) newPrice = globalMax - Math.random() * 30;
        if (newPrice < globalMin) newPrice = globalMin + Math.random() * 30;
        // round to 2 decimals for price
        newPrice = Math.round(newPrice * 100) / 100;

        // remove oldest and push new
        priceData.push(newPrice);
        if (priceData.length > 30) priceData.shift();

        updateUI();
      }

      // initial render
      window.addEventListener('load', () => {
        // slight adjustment to price data to look good
        updateUI();
        // start interval
        setInterval(simulateTick, 1800);
      });

      // redraw on resize
      window.addEventListener('resize', () => {
        drawChart();
      });

      // additional micro-interaction: update order book randomly a bit (simulate live)
      // not critical but adds life; we can update some spans (optional)
      setInterval(() => {
        // update the 24h high/low slightly (simulated)
        // but we already do that via sessionHigh/low updates
        // also add a subtle change to watchlist ETH price (simulate)
        const ethPriceEl = document.querySelector('.watchlist-item:nth-child(2) .ticker-price');
        if (ethPriceEl) {
          let val = parseFloat(ethPriceEl.textContent.replace('$', '').replace(',', ''));
          if (!isNaN(val)) {
            val += (Math.random() - 0.48) * 2.5;
            ethPriceEl.textContent = `$${val.toFixed(2)}`;
          }
        }
        const solChangeEl = document.querySelector('.watchlist-item:nth-child(3) .ticker-change');
        if (solChangeEl) {
          // small update to SOL change (visual)
          // keep it red
          solChangeEl.textContent = `-${(Math.random() * 0.8 + 0.2).toFixed(2)}%`;
        }
      }, 3200);
    })();
  </script>
</body>
</html>