<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Звёздный Шанс</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: #14142b;
    color: #fff;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 12px;
    user-select: none;
    overflow-x: hidden;
  }

  /* Верхняя панель */
  .topbar {
    width: 100%;
    max-width: 440px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
  }
  .menu-btn {
    background: #22223e;
    border: none;
    color: #fff;
    padding: 10px 16px;
    border-radius: 14px;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
  }
  .demo-badge {
    background: #1e3a2a;
    color: #4ade80;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 1px;
  }
  .star-balance {
    background: #22223e;
    padding: 8px 16px;
    border-radius: 14px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 0.95rem;
  }

  /* Основная карточка */
  .card {
    width: 100%;
    max-width: 440px;
    background: #1a1a2e;
    border-radius: 28px;
    padding: 20px;
    position: relative;
    box-shadow: 0 10px 40px rgba(0,0,0,0.5);
  }

  .sound-btn {
    position: absolute;
    top: 16px;
    right: 16px;
    background: #2a2a44;
    border: none;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    font-size: 1.1rem;
    cursor: pointer;
    color: #fff;
  }

  /* Колесо */
  .wheel-wrap {
    position: relative;
    width: 100%;
    max-width: 340px;
    aspect-ratio: 1;
    margin: 10px auto 5px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .ticks {
    position: absolute;
    inset: 0;
    border-radius: 50%;
  }

  .wheel-svg {
    position: absolute;
    inset: 20px;
    transform: rotate(-90deg);
    transition: transform 0.1s linear;
  }

  .wheel-bg {
    fill: none;
    stroke: #2a2a44;
    stroke-width: 26;
  }
  .wheel-seg {
    fill: none;
    stroke-width: 26;
    stroke-linecap: butt;
    transition: stroke 0.3s;
  }
  .wheel-win {
    stroke: #ff9800;
  }
  .wheel-lose {
    stroke: #c62828;
  }

  /* Внутренний круг */
  .wheel-center {
    position: relative;
    z-index: 2;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .chance-label {
    font-size: 0.8rem;
    color: #888;
    letter-spacing: 3px;
    margin-bottom: 2px;
  }
  .chance-value {
    font-size: 4.2rem;
    font-weight: 900;
    line-height: 1;
    display: flex;
    align-items: baseline;
  }
  .chance-value span {
    font-size: 1.8rem;
    color: #aaa;
    margin-left: 2px;
  }
  .multiplier {
    margin-top: 10px;
    background: #2e2318;
    border: 1px solid #5c4220;
    color: #ff9800;
    padding: 6px 20px;
    border-radius: 12px;
    font-weight: 800;
    font-size: 1.05rem;
  }

  /* Стрелка */
  .needle {
    position: absolute;
    width: 14px;
    height: 14px;
    background: #fff;
    clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
    z-index: 3;
    transform-origin: center;
    transition: transform 0.08s linear;
    filter: drop-shadow(0 0 4px rgba(255,255,255,0.6));
  }
  .needle-line {
    position: absolute;
    width: 3px;
    height: 70px;
    background: linear-gradient(to bottom, #fff, rgba(255,255,255,0.1));
    bottom: 50%;
    left: 50%;
    transform-origin: bottom center;
    margin-left: -1.5px;
    z-index: 3;
    transition: transform 0.08s linear;
  }

  /* Статус под колесом */
  .status {
    text-align: center;
    font-size: 1.25rem;
    font-weight: 800;
    margin: 15px 0;
    min-height: 30px;
    transition: color 0.2s;
  }
  .status.win { color: #4ade80; }
  .status.lose { color: #ef4444; }
  .status.idle { color: #666; font-weight: 600; font-size: 1rem; }

  /* Панель ставки */
  .bet-row {
    display: flex;
    gap: 10px;
    align-items: stretch;
  }
  .bet-box, .target-box {
    flex: 1;
    background: #22223a;
    border-radius: 18px;
    padding: 12px;
  }
  .box-label {
    font-size: 0.75rem;
    color: #888;
    letter-spacing: 1.5px;
    margin-bottom: 8px;
  }
  .bet-input-wrap {
    background: #16162a;
    border-radius: 12px;
    padding: 8px 12px;
    display: flex;
    align-items: center;
  }
  .bet-input {
    background: transparent;
    border: none;
    color: #fff;
    font-size: 1.5rem;
    font-weight: 800;
    width: 100%;
    outline: none;
    text-align: center;
  }
  .quick-bets {
    display: flex;
    gap: 6px;
    margin-top: 8px;
  }
  .quick-bet {
    flex: 1;
    background: #2e2e4a;
    border: none;
    color: #fff;
    padding: 7px 0;
    border-radius: 8px;
    font-size: 0.8rem;
    font-weight: 700;
    cursor: pointer;
  }
  .quick-bet:active { background: #3e3e5a; }

  .arrow-mid {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.4rem;
    color: #fff;
    background: #22223a;
    width: 34px;
    border-radius: 50%;
    margin: -17px 0;
    z-index: 2;
  }

  .target-value {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    font-size: 1.8rem;
    font-weight: 900;
    color: #ff9800;
    margin: 10px 0 6px;
  }
  .target-sub {
    text-align: center;
    font-size: 0.75rem;
    color: #777;
  }

  /* Выбор шанса */
  .chance-picker {
    display: flex;
    gap: 8px;
    margin-top: 14px;
    background: #22223a;
    padding: 8px;
    border-radius: 18px;
  }
  .chance-btn {
    flex: 1;
    background: transparent;
    border: none;
    color: #888;
    padding: 12px 0;
    border-radius: 12px;
    font-size: 1rem;
    font-weight: 800;
    cursor: pointer;
    transition: all 0.2s;
  }
  .chance-btn.active {
    background: #5c4220;
    color: #ff9800;
  }

  /* Кнопка крутить */
  .spin-btn {
    width: 100%;
    margin-top: 14px;
    padding: 18px;
    border: none;
    border-radius: 18px;
    background: linear-gradient(135deg, #ff9800, #e65100);
    color: #000;
    font-size: 1.2rem;
    font-weight: 900;
    letter-spacing: 1px;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(255, 152, 0, 0.35);
    transition: transform 0.1s;
  }
  .spin-btn:active { transform: scale(0.97); }
  .spin-btn:disabled { opacity: 0.5; cursor: not-allowed; }

  /* Награда / пополнение */
  .add-stars {
    margin-top: 12px;
    width: 100%;
    max-width: 440px;
    background: #22223e;
    border: 1px dashed #444;
    color: #888;
    padding: 10px;
    border-radius: 14px;
    font-size: 0.85rem;
    cursor: pointer;
  }
</style>
</head>
<body>

<div class="topbar">
  <button class="menu-btn">← Меню</button>
  <span class="demo-badge">ДЕМО</span>
  <div class="star-balance">⭐ <span id="balance">1000</span></div>
</div>

<div class="card">
  <button class="sound-btn" id="soundBtn">🔊</button>

  <div class="wheel-wrap" id="wheelWrap">
    <svg class="ticks" viewBox="0 0 300 300">
      <g id="ticksGroup" stroke="#444" stroke-width="2"></g>
    </svg>

    <svg class="wheel-svg" viewBox="0 0 300 300">
      <circle class="wheel-bg" cx="150" cy="150" r="120"/>
      <circle class="wheel-seg wheel-lose" id="winArc" cx="150" cy="150" r="120"
              stroke-dasharray="0 754" />
      <circle class="wheel-seg wheel-win" id="loseArc" cx="150" cy="150" r="120"
              stroke-dasharray="0 754" />
    </svg>

    <div class="needle" id="needle"></div>
    <div class="needle-line" id="needleLine"></div>

    <div class="wheel-center">
      <div class="chance-label">ШАНС</div>
      <div class="chance-value"><span id="chanceNum">50</span><span>%</span></div>
      <div class="multiplier" id="multiplier">x2</div>
    </div>
  </div>

  <div class="status idle" id="status">Выбери ставку и крути</div>

  <div class="bet-row">
    <div class="bet-box">
      <div class="box-label">СТАВКА</div>
      <div class="bet-input-wrap">
        <input class="bet-input" id="betInput" type="number" value="500" min="1">
      </div>
      <div class="quick-bets">
        <button class="quick-bet" data-q="half">½</button>
        <button class="quick-bet" data-q="double">2×</button>
        <button class="quick-bet" data-q="max">МАКС</button>
      </div>
    </div>

    <div class="arrow-mid">→</div>

    <div class="target-box">
      <div class="box-label">ЦЕЛЬ</div>
      <div class="target-value">⭐ <span id="targetValue">1000</span></div>
      <div class="target-sub">выигрыш при<br>попадании</div>
    </div>
  </div>

  <div class="chance-picker" id="chancePicker">
    <button class="chance-btn active" data-chance="50">50%</button>
    <button class="chance-btn" data-chance="30">30%</button>
    <button class="chance-btn" data-chance="20">20%</button>
    <button class="chance-btn" data-chance="10">10%</button>
  </div>

  <button class="spin-btn" id="spinBtn">КРУТИТЬ</button>
</div>

<button class="add-stars" id="addStars">+ Пополнить баланс (демо)</button>

<script>
const state = {
  balance: 1000,
  bet: 500,
  chance: 50,
  spinning: false,
  soundOn: true,
};

const el = id => document.getElementById(id);
const R = 120;
const CIRC = 2 * Math.PI * R; // ~753.98

// Генерация делений
(function makeTicks() {
  const g = el('ticksGroup');
  const total = 60;
  for (let i = 0; i < total; i++) {
    const angle = (i / total) * Math.PI * 2 - Math.PI / 2;
    const x1 = 150 + Math.cos(angle) * 135;
    const y1 = 150 + Math.sin(angle) * 135;
    const x2 = 150 + Math.cos(angle) * 145;
    const y2 = 150 + Math.sin(angle) * 145;
    const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
    line.setAttribute('x1', x1);
    line.setAttribute('y1', y1);
    line.setAttribute('x2', x2);
    line.setAttribute('y2', y2);
    line.setAttribute('stroke', i % 5 === 0 ? '#888' : '#444');
    g.appendChild(line);
  }
})();

function multiplierFor(chance) {
  // 50% -> x2, 30% -> x3.33, 20% -> x5, 10% -> x10
  return +(100 / chance).toFixed(2);
}

function updateUI() {
  el('balance').textContent = Math.floor(state.balance);
  el('betInput').value = state.bet;
  el('chanceNum').textContent = state.chance;
  const mult = multiplierFor(state.chance);
  el('multiplier').textContent = 'x' + (mult % 1 === 0 ? mult : mult.toFixed(1));
  el('targetValue').textContent = Math.floor(state.bet * mult);

  // Дуга: выигрышная часть = chance%
  const winLen = CIRC * (state.chance / 100);
  const loseLen = CIRC - winLen;

  // winArc — оранжевая (шанс), loseArc — красная
  // Рисуем от верхней точки по часовой
  el('winArc').setAttribute('stroke-dasharray', `${loseLen} ${CIRC}`);
  // Красный сегмент — оставшаяся часть
  el('loseArc').setAttribute('stroke-dasharray', `0 ${CIRC}`);
  // На самом деле покажем: оранжевый = шанс, красный = остальное
  // Оранжевый от 0 до winLen
  el('winArc').setAttribute('stroke', '#ff9800');
  el('winArc').setAttribute('stroke-dasharray', `${winLen} ${CIRC}`);
  // Красный — от winLen до конца
  el('loseArc').setAttribute('stroke-dasharray', `${loseLen} ${CIRC}`);
  el('loseArc').setAttribute('stroke-dashoffset', `-${winLen}`);

  // Активная кнопка
  document.querySelectorAll('.chance-btn').forEach(b => {
    b.classList.toggle('active', +b.dataset.chance === state.chance);
  });

  // Кнопка крутить
  el('spinBtn').disabled = state.spinning;
}

// Ставка
el('betInput').addEventListener('input', e => {
  let v = parseInt(e.target.value) || 0;
  state.bet = Math.max(0, v);
  updateUI();
});

document.querySelectorAll('.quick-bet').forEach(btn => {
  btn.addEventListener('click', () => {
    const q = btn.dataset.q;
    if (q === 'half') state.bet = Math.max(1, Math.floor(state.bet / 2));
    if (q === 'double') state.bet = Math.min(Math.floor(state.balance), state.bet * 2);
    if (q === 'max') state.bet = Math.floor(state.balance);
    updateUI();
  });
});

// Выбор шанса
document.querySelectorAll('.chance-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    if (state.spinning) return;
    state.chance = +btn.dataset.chance;
    updateUI();
  });
});

// Звук (простой beep через WebAudio)
let audioCtx;
function beep(freq, dur, type='sine') {
  if (!state.soundOn) return;
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.value = freq;
    gain.gain.value = 0.08;
    osc.connect(gain).connect(audioCtx.destination);
    osc.start();
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
    osc.stop(audioCtx.currentTime + dur);
  } catch(e) {}
}

el('soundBtn').addEventListener('click', () => {
  state.soundOn = !state.soundOn;
  el('soundBtn').textContent = state.soundOn ? '🔊' : '🔇';
});

// Кручение
el('spinBtn').addEventListener('click', spin);

function spin() {
  if (state.spinning) return;
  if (state.bet <= 0) { setStatus('Ставка должна быть больше 0', 'lose'); return; }
  if (state.bet > state.balance) { setStatus('Недостаточно звёзд!', 'lose'); return; }

  state.spinning = true;
  state.balance -= state.bet;
  setStatus('Крутим...', 'idle');
  updateUI();

  const win = Math.random() * 100 < state.chance;
  // Угол: 0 = верх. Крутим стрелку на случайный угол.
  // Если выигрыш — останавливаем в пределах win-сектора (0..chance% от 360),
  // если проигрыш — в остальном секторе.
  const chanceAngle = 360 * (state.chance / 100);
  let finalAngle;
  if (win) {
    finalAngle = Math.random() * chanceAngle;
  } else {
    finalAngle = chanceAngle + Math.random() * (360 - chanceAngle);
  }
  // Несколько оборотов
  const totalRotation = 360 * 5 + finalAngle;

  animateNeedle(totalRotation, 2600, () => {
    if (win) {
      const mult = multiplierFor(state.chance);
      const winAmount = Math.floor(state.bet * mult);
      state.balance += winAmount;
      setStatus(`Повезло, +⭐ ${winAmount}`, 'win');
      beep(880, 0.15); setTimeout(() => beep(1100, 0.2), 120);
    } else {
      setStatus(`Не повезло, −⭐ ${state.bet}`, 'lose');
      beep(220, 0.25, 'sawtooth');
    }
    state.spinning = false;
    updateUI();
  });
}

function animateNeedle(totalRotation, duration, cb) {
  const needle = el('needleLine');
  const start = performance.now();
  const startAngle = 0;

  function frame(now) {
    const t = Math.min(1, (now - start) / duration);
    // easeOutCubic
    const eased = 1 - Math.pow(1 - t, 3);
    const angle = startAngle + totalRotation * eased;
    needle.style.transform = `rotate(${angle}deg)`;
    if (t < 1) {
      requestAnimationFrame(frame);
    } else {
      cb && cb();
    }
  }
  requestAnimationFrame(frame);
}

function setStatus(text, cls) {
  const s = el('status');
  s.textContent = text;
  s.className = 'status ' + cls;
}

// Пополнение (демо)
el('addStars').addEventListener('click', () => {
  state.balance += 1000;
  updateUI();
});

updateUI();
</script>
</body>
</html>
