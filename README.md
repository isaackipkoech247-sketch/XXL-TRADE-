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
