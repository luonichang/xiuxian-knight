<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>修仙元气骑士 - 洛霓裳</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-tap-highlight-color: transparent; }
  html, body {
    width: 100%; height: 100%; overflow: hidden;
    background: #1a1714; font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
    display: flex; align-items: center; justify-content: center;
  }
  #rotateTip {
    display: none; position: fixed; inset: 0; z-index: 9999;
    background: #1a1714; color: #f5ecd7;
    flex-direction: column; align-items: center; justify-content: center;
    font-size: 20px; gap: 12px;
  }
  @media (orientation: portrait) {
    #rotateTip { display: flex; }
  }
  #app {
    position: relative;
    width: 100vw; height: 100vh;
    max-width: 177.78vh; /* 16:9 横屏限制 */
    max-height: 56.25vw;
    background: #f7f2e4;
    border: 3px solid #4a3f35;
    overflow: hidden;
    color: #2b241e;
    box-shadow: 0 0 40px rgba(0,0,0,.6);
  }
  .screen {
    position: absolute; inset: 0;
    display: none;
    background: #f7f2e4;
  }
  .screen.active { display: block; }

  /* ========== 主页（横屏对应图1） ========== */
  #screen-home {
    background: radial-gradient(circle at 50% 40%, #fbf8ef 0%, #ece2cc 100%);
  }
  .home-author {
    position: absolute; top: 18px; left: 22px;
    font-size: clamp(12px, 2vw, 18px); color: #5a4c3c; letter-spacing: 2px;
  }
  .home-role-btn {
    position: absolute; top: 16px; left: 50%; transform: translateX(-50%);
    padding: 6px 22px; border: 2px solid #4a3f35; border-radius: 6px;
    background: #fff9ea; font-size: clamp(14px, 2.2vw, 20px); font-weight: bold;
    cursor: pointer; box-shadow: 2px 2px 0 #4a3f35;
  }
  .home-title {
    position: absolute; right: 9%; top: 50%; transform: translateY(-50%);
    writing-mode: vertical-rl;
    font-size: clamp(28px, 5.5vw, 58px); font-weight: 900; letter-spacing: 8px;
    color: #2b241e; text-shadow: 2px 3px 0 rgba(0,0,0,.12);
  }
  .home-menu {
    position: absolute; left: 46%; top: 52%; transform: translate(-50%, -50%);
    display: flex; flex-direction: column; gap: 22px;
  }
  .home-menu button {
    min-width: 180px; padding: 12px 24px;
    font-size: clamp(16px, 2.8vw, 26px); font-weight: bold;
    background: #fff9ea; border: 2.5px solid #4a3f35; border-radius: 8px;
    box-shadow: 4px 4px 0 #4a3f35; cursor: pointer; color: #2b241e;
    transition: transform .08s;
  }
  .home-menu button:active { transform: translate(2px,2px); box-shadow: 2px 2px 0 #4a3f35; }
  .home-fullscreen {
    position: absolute; right: 18px; bottom: 14px;
    padding: 6px 14px; border: 2px solid #4a3f35; border-radius: 6px;
    background: #fff9ea; font-size: clamp(12px, 2vw, 16px); cursor: pointer;
  }

  /* ========== 通用返回 ========== */
  .back-btn {
    position: absolute; top: 14px; right: 18px;
    width: 42px; height: 42px; border: 2px solid #4a3f35; border-radius: 50%;
    background: #fff9ea; display: flex; align-items: center; justify-content: center;
    font-size: 22px; font-weight: bold; cursor: pointer; z-index: 10;
  }

  /* ========== 角色详情（横屏对应图3） ========== */
  .detail-tabs {
    position: absolute; top: 16px; left: 50%; transform: translateX(-50%);
    display: flex; gap: 18px;
  }
  .detail-tabs span {
    padding: 6px 18px; font-size: clamp(14px, 2.2vw, 20px);
    border: 2px solid #4a3f35; border-radius: 6px; background: #efe5cf; cursor: pointer;
  }
  .detail-tabs span.active { background: #4a3f35; color: #fff9ea; }
  .detail-avatar {
    position: absolute; left: 50%; top: 44%; transform: translate(-50%, -50%);
    width: 42%; height: 46%; border: 2.5px dashed #6b5c4b; border-radius: 8px;
    background: #fffdf7;
    display: flex; align-items: center; justify-content: center;
    font-size: clamp(14px, 2.4vw, 22px); color: #8a7965;
  }
  .detail-skill {
    position: absolute; left: 50%; bottom: 4%; transform: translateX(-50%);
    width: 86%; height: 28%; border: 2px solid #4a3f35; border-radius: 8px;
    background: #fffdf7; padding: 10px 14px; overflow: auto;
    font-size: clamp(12px, 1.7vw, 16px); line-height: 1.6;
  }

  /* ========== 选角色 3x3（横屏对应图2） ========== */
  .select-header {
    position: absolute; top: 12px; left: 50%; transform: translateX(-50%);
    font-size: clamp(12px, 1.8vw, 16px); color: #6b5c4b;
  }
  .char-grid {
    position: absolute; inset: 8% 10% 6% 10%;
    display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(3, 1fr);
    gap: 10px;
  }
  .char-cell {
    border: 2px solid #4a3f35; border-radius: 8px; background: #fffdf7;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    font-size: clamp(12px, 1.8vw, 18px); cursor: pointer; position: relative;
    overflow: hidden;
  }
  .char-cell:hover { background: #f3ead4; }
  .char-cell.empty { border-style: dashed; color: #a99b88; cursor: default; background: #f6f0e2; }
  .char-cell .avatar-placeholder {
    width: 55%; height: 55%; border: 1.5px dashed #a99b88; border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    font-size: clamp(10px, 1.4vw, 13px); color: #8a7965; margin-bottom: 4px;
  }

  /* ========== 存档选择 ========== */
  .saves-title {
    position: absolute; top: 14px; left: 50%; transform: translateX(-50%);
    font-size: clamp(16px, 2.5vw, 24px); font-weight: bold;
  }
  .saves-list {
    position: absolute; left: 10%; right: 10%; top: 18%; bottom: 8%;
    display: flex; flex-direction: column; gap: 12px;
  }
  .save-slot {
    flex: 1; border: 2px solid #4a3f35; border-radius: 8px; background: #fffdf7;
    padding: 8px 16px; display: flex; align-items: center; justify-content: space-between;
    font-size: clamp(12px, 1.8vw, 18px);
  }
  .save-slot .actions { display: flex; gap: 10px; }
  .save-slot button {
    padding: 6px 16px; border: 2px solid #4a3f35; border-radius: 6px;
    background: #efe5cf; font-weight: bold; cursor: pointer; font-size: inherit;
  }
  .save-slot button.del { background: #f5d5d0; }

  /* ========== 游戏内 ========== */
  #screen-game { background: #23201c; }
  #gameCanvas {
    position: absolute; inset: 0; width: 100%; height: 100%;
    display: block;
  }
  .hud {
    position: absolute; top: 10px; left: 12px;
    display: flex; flex-direction: column; gap: 4px;
    color: #fff; font-size: clamp(12px, 1.6vw, 16px);
    text-shadow: 0 1px 3px #000; pointer-events: none;
  }
  .hud-bars { display: flex; gap: 8px; align-items: center; }
  .bar {
    height: 14px; border: 1.5px solid #222; border-radius: 3px;
    background: #444; overflow: hidden; position: relative;
  }
  .bar > i { display: block; height: 100%; transition: width .1s; }
  .hp-bar { width: 120px; } .hp-bar > i { background: #e74c3c; }
  .shield-bar { width: 120px; } .shield-bar > i { background: #3498db; }
  .energy-bar { width: 120px; } .energy-bar > i { background: #f1c40f; }
  .pause-btn {
    position: absolute; top: 10px; right: 12px;
    width: 44px; height: 44px; border-radius: 50%;
    border: 2px solid #fff; background: rgba(0,0,0,.5); color: #fff;
    font-size: 18px; font-weight: bold; cursor: pointer; z-index: 5;
  }

  /* 移动端触控 */
  .touch-controls {
    position: absolute; inset: 0; pointer-events: none;
  }
  .joystick-area {
    position: absolute; left: 5%; bottom: 8%;
    width: 28vw; max-width: 190px; aspect-ratio: 1;
    border: 2px solid rgba(255,255,255,.35); border-radius: 50%;
    background: rgba(0,0,0,.18); pointer-events: auto;
    touch-action: none;
  }
  .joystick-knob {
    position: absolute; left: 50%; top: 50%;
    width: 42%; aspect-ratio: 1; transform: translate(-50%, -50%);
    background: rgba(255,255,255,.55); border-radius: 50%;
    pointer-events: none;
  }
  .action-btns {
    position: absolute; right: 5%; bottom: 8%;
    display: flex; gap: 14px; align-items: flex-end; pointer-events: auto;
  }
  .action-btn {
    width: 15vw; max-width: 92px; aspect-ratio: 1; border-radius: 50%;
    border: 2px solid #fff; background: rgba(0,0,0,.45); color: #fff;
    font-size: clamp(12px, 1.8vw, 16px); font-weight: bold;
    display: flex; align-items: center; justify-content: center;
    touch-action: none; cursor: pointer;
  }
  .action-btn.skill { background: rgba(70, 130, 180, .65); }

  /* 暂停弹窗 */
  #pauseModal {
    position: absolute; inset: 0; background: rgba(0,0,0,.65);
    display: none; align-items: center; justify-content: center; z-index: 20;
  }
  #pauseModal.active { display: flex; }
  .pause-box {
    width: min(360px, 75%); background: #f7f2e4; border: 3px solid #4a3f35;
    border-radius: 10px; padding: 22px; display: flex; flex-direction: column; gap: 14px;
    box-shadow: 0 8px 30px rgba(0,0,0,.5);
  }
  .pause-box h3 { text-align: center; font-size: 20px; margin-bottom: 4px; }
  .pause-box button {
    padding: 10px; font-size: 16px; font-weight: bold;
    border: 2px solid #4a3f35; border-radius: 6px; background: #fff9ea; cursor: pointer;
  }
  .pause-box button:active { transform: translateY(1px); }

  /* 结算遮罩 */
  #resultModal {
    position: absolute; inset: 0; background: rgba(0,0,0,.75);
    display: none; align-items: center; justify-content: center; z-index: 30;
  }
  #resultModal.active { display: flex; }
  .result-box {
    width: min(420px, 82%); background: #f7f2e4; border: 3px solid #4a3f35;
    border-radius: 10px; padding: 26px; text-align: center;
    display: flex; flex-direction: column; gap: 16px;
  }
  .result-box h2 { font-size: 26px; }
  .result-box p { font-size: 15px; color: #5a4c3c; line-height: 1.5; }
  .result-box button {
    padding: 10px 20px; font-size: 17px; font-weight: bold;
    border: 2px solid #4a3f35; border-radius: 6px; background: #fff9ea; cursor: pointer;
  }
</style>
</head>
<body>

<div id="rotateTip">
  <div>📱 请将手机横屏放置</div>
  <div style="font-size:14px;opacity:.7">本游戏为横屏体验</div>
</div>

<div id="app">
  <!-- ============ 主页 ============ -->
  <div id="screen-home" class="screen active">
    <div class="home-author">作者：洛霓裳</div>
    <div class="home-role-btn" onclick="showScreen('screen-role-detail')">角色</div>
    <div class="home-title">游戏名字</div>
    <div class="home-menu">
      <button onclick="showScreen('screen-char-select')">开始游戏</button>
      <button onclick="openSaveList()">继续游戏</button>
    </div>
    <div class="home-fullscreen" onclick="toggleFullscreen()">全屏</div>
  </div>

  <!-- ============ 角色详情 ============ -->
  <div id="screen-role-detail" class="screen">
    <div class="back-btn" onclick="showScreen('screen-home')">←</div>
    <div class="detail-tabs" id="detailTabs">
      <span class="active" onclick="switchRoleDetail('剑修', this)">剑修</span>
      <span onclick="switchRoleDetail('法修', this)">法修</span>
      <span onclick="switchRoleDetail('弓箭', this)">弓箭</span>
    </div>
    <div class="detail-avatar">人物全身图（预留立绘位）</div>
    <div class="detail-skill" id="detailSkillBox"></div>
  </div>

  <!-- ============ 选角色 3x3 ============ -->
  <div id="screen-char-select" class="screen">
    <div class="back-btn" onclick="showScreen('screen-home')">←</div>
    <div class="select-header">每个小方框都是一个角色，按此格式排列，方框预留角色立绘（当前启用前3个）</div>
    <div class="char-grid" id="charGrid"></div>
  </div>

  <!-- ============ 存档选择 ============ -->
  <div id="screen-saves" class="screen">
    <div class="back-btn" onclick="showScreen('screen-home')">←</div>
    <div class="saves-title">选择存档（最多3个）</div>
    <div class="saves-list" id="savesList"></div>
  </div>

  <!-- ============ 游戏内 ============ -->
  <div id="screen-game" class="screen">
    <canvas id="gameCanvas"></canvas>
    <div class="hud" id="hud"></div>
    <button class="pause-btn" onclick="togglePause(true)">||</button>

    <div class="touch-controls">
      <div class="joystick-area" id="joystickArea">
        <div class="joystick-knob" id="joystickKnob"></div>
      </div>
      <div class="action-btns">
        <div class="action-btn skill" id="skillBtn">技能</div>
        <div class="action-btn" id="attackBtn">攻击</div>
      </div>
    </div>

    <!-- 暂停弹窗 -->
    <div id="pauseModal">
      <div class="pause-box">
        <h3>游戏暂停</h3>
        <button onclick="togglePause(false)">继续游戏</button>
        <button onclick="saveAndExit()">存档并退到主页</button>
        <button onclick="directExit()">直接退到主页</button>
      </div>
    </div>

    <!-- 结算弹窗 -->
    <div id="resultModal">
      <div class="result-box">
        <h2 id="resultTitle">游戏结束</h2>
        <p id="resultDesc"></p>
        <button onclick="closeResultAndHome()">返回主页</button>
      </div>
    </div>
  </div>
</div>

<script>
/* =========================================================
   一、角色配置（1:1 对应元气骑士：剑修=骑士、法修=法师、弓箭=精灵）
   ========================================================= */
const ROLES = {
  '剑修': {
    key: '剑修',
    orig: '骑士',
    hp: 6, shield: 5, energy: 180,
    speed: 210,
    weaponName: '基础飞剑',
    damage: 4,
    attackInterval: 0.32,
    energyCost: 1,
    bulletSpeed: 560,
    critRate: 0.05,
    skillName: '万剑诀（双持/火力全开）',
    skillDesc: '对应元气骑士【骑士】。生命6 / 护盾5 / 能量180。技能开启后8秒内攻击速度翻倍并同时射出双发剑气，冷却10秒。',
    skillCooldown: 10,
    skillDuration: 8
  },
  '法修': {
    key: '法修',
    orig: '法师',
    hp: 4, shield: 4, energy: 260,
    speed: 200,
    weaponName: '基础法杖',
    damage: 4,
    attackInterval: 0.42,
    energyCost: 1,
    bulletSpeed: 500,
    critRate: 0.05,
    skillName: '五雷正法（奥术闪电）',
    skillDesc: '对应元气骑士【法师】。生命4 / 护盾4 / 能量260。技能释放连锁闪电，对最多3个敌人造成8点伤害并眩晕2.5秒，冷却8秒。',
    skillCooldown: 8,
    skillDuration: 0
  },
  '弓箭': {
    key: '弓箭',
    orig: '精灵',
    hp: 6, shield: 5, energy: 200,
    speed: 215,
    weaponName: '基础长弓',
    damage: 5,
    attackInterval: 0.38,
    energyCost: 1,
    bulletSpeed: 650,
    critRate: 0.10,
    skillName: '穿云连珠箭（专注射击）',
    skillDesc: '对应元气骑士【精灵】。生命6 / 护盾5 / 能量200。技能开启后6秒内射速加快、箭矢穿透敌人且暴击率提升，冷却10秒。',
    skillCooldown: 10,
    skillDuration: 6
  }
};

/* =========================================================
   二、存档系统（最多3档）
   ========================================================= */
const SAVE_KEY = 'xiuxian_soulknight_saves_v1';
function getSaves() {
  try {
    const data = JSON.parse(localStorage.getItem(SAVE_KEY));
    if (Array.isArray(data) && data.length === 3) return data;
  } catch (e) {}
  return [null, null, null];
}
function setSaves(arr) {
  localStorage.setItem(SAVE_KEY, JSON.stringify(arr));
}

let activeSlot = null; // 从哪个存档进入，null表示新开游戏

/* =========================================================
   三、页面切换与UI渲染
   ========================================================= */
function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  if (id === 'screen-role-detail') switchRoleDetail('剑修', document.querySelector('#detailTabs span'));
  if (id === 'screen-char-select') renderCharGrid();
  if (id === 'screen-saves') renderSavesList();
}

function toggleFullscreen() {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen && document.documentElement.requestFullscreen();
  } else {
    document.exitFullscreen && document.exitFullscreen();
  }
}

/* 角色详情 */
function switchRoleDetail(name, el) {
  document.querySelectorAll('#detailTabs span').forEach(s => s.classList.remove('active'));
  if (el) el.classList.add('active');
  const r = ROLES[name];
  document.getElementById('detailSkillBox').innerHTML =
    `<b>${r.key}（对应元气骑士：${r.orig}）</b><br>
     生命：${r.hp}　护盾：${r.shield}　能量：${r.energy}<br>
     技能：${r.skillName}<br>
     ${r.skillDesc}`;
}

/* 选角色 3x3 */
function renderCharGrid() {
  const grid = document.getElementById('charGrid');
  grid.innerHTML = '';
  const names = ['剑修', '法修', '弓箭'];
  for (let i = 0; i < 9; i++) {
    const div = document.createElement('div');
    if (i < 3) {
      const name = names[i];
      div.className = 'char-cell';
      div.innerHTML = `<div class="avatar-placeholder">立绘预留</div><div>${name}</div>`;
      div.onclick = () => startNewGame(name);
    } else {
      div.className = 'char-cell empty';
      div.innerText = '预留空位';
    }
    grid.appendChild(div);
  }
}

/* =========================================================
   四、存档界面与规则
   ========================================================= */
function openSaveList() {
  showScreen('screen-saves');
}
function renderSavesList() {
  const saves = getSaves();
  const box = document.getElementById('savesList');
  box.innerHTML = '';
  saves.forEach((slot, idx) => {
    const div = document.createElement('div');
    div.className = 'save-slot';
    if (!slot) {
      div.innerHTML = `<span>存档 ${idx + 1}：空</span>`;
    } else {
      div.innerHTML = `
        <span>存档 ${idx + 1}：${slot.charName}（${ROLES[slot.charName]?.orig || ''}） | 第${slot.chapter}章 房间${slot.room} | 血${slot.hp} 盾${slot.shield} 能${slot.energy} 金币${slot.coins}</span>
        <span class="actions">
          <button onclick="loadSlot(${idx})">进入</button>
          <button class="del" onclick="deleteSlot(${idx})">删除</button>
        </span>`;
    }
    box.appendChild(div);
  });
}
function deleteSlot(idx) {
  const saves = getSaves();
  saves[idx] = null;
  setSaves(saves);
  renderSavesList();
}
function loadSlot(idx) {
  const saves = getSaves();
  const slot = saves[idx];
  if (!slot) return;
  activeSlot = idx;
  initGameFromData(slot);
}

/* =========================================================
   五、游戏核心（元气骑士机制）
   ========================================================= */
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
let CW = 960, CH = 540;

function resizeCanvas() {
  const rect = canvas.parentElement.getBoundingClientRect();
  canvas.width = Math.floor(rect.width * devicePixelRatio);
  canvas.height = Math.floor(rect.height * devicePixelRatio);
  ctx.setTransform(devicePixelRatio, 0, 0, devicePixelRatio, 0, 0);
  CW = rect.width; CH = rect.height;
}
window.addEventListener('resize', resizeCanvas);

let game = null;
let lastTime = 0;
let rafId = null;

/* 输入状态 */
const keys = {};
let joystickVec = { x: 0, y: 0 };
let attackingByTouch = false;

window.addEventListener('keydown', e => {
  keys[e.key.toLowerCase()] = true;
  if (e.key === 'Escape' && game && !game.over) togglePause(true);
});
window.addEventListener('keyup', e => {
  keys[e.key.toLowerCase()] = false;
});

/* 触控摇杆 */
(function setupJoystick() {
  const area = document.getElementById('joystickArea');
  const knob = document.getElementById('joystickKnob');
  let active = false, centerX = 0, centerY = 0, maxR = 50;

  function start(e) {
    const t = e.touches ? e.touches[0] : e;
    const r = area.getBoundingClientRect();
    centerX = r.left + r.width / 2;
    centerY = r.top + r.height / 2;
    maxR = r.width * 0.35;
    active = true;
    move(e);
  }
  function move(e) {
    if (!active) return;
    const t = e.touches ? e.touches[0] : e;
    let dx = t.clientX - centerX;
    let dy = t.clientY - centerY;
    const dist = Math.hypot(dx, dy);
    if (dist > maxR) { dx = dx / dist * maxR; dy = dy / dist * maxR; }
    knob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
    joystickVec.x = dx / maxR;
    joystickVec.y = dy / maxR;
    e.preventDefault();
  }
  function end() {
    active = false;
    knob.style.transform = 'translate(-50%, -50%)';
    joystickVec.x = 0; joystickVec.y = 0;
  }
  area.addEventListener('touchstart', start, { passive: false });
  area.addEventListener('touchmove', move, { passive: false });
  area.addEventListener('touchend', end);
  area.addEventListener('touchcancel', end);
  area.addEventListener('mousedown', start);
  window.addEventListener('mousemove', move);
  window.addEventListener('mouseup', end);
})();

/* 攻击/技能按钮 */
const attackBtn = document.getElementById('attackBtn');
const skillBtn = document.getElementById('skillBtn');
attackBtn.addEventListener('touchstart', e => { attackingByTouch = true; e.preventDefault(); });
attackBtn.addEventListener('touchend', () => { attackingByTouch = false; });
attackBtn.addEventListener('mousedown', () => { attackingByTouch = true; });
window.addEventListener('mouseup', () => { attackingByTouch = false; });
skillBtn.addEventListener('touchstart', e => { if (game) triggerSkill(); e.preventDefault(); });
skillBtn.addEventListener('mousedown', () => { if (game) triggerSkill(); });

/* 开始新游戏 */
function startNewGame(charName) {
  activeSlot = null;
  const cfg = ROLES[charName];
  initGameFromData({
    charName,
    chapter: 1,
    room: 1,
    hp: cfg.hp,
    maxHp: cfg.hp,
    shield: cfg.shield,
    maxShield: cfg.shield,
    energy: cfg.energy,
    maxEnergy: cfg.energy,
    coins: 0
  });
}

/* 从存档数据初始化 */
function initGameFromData(data) {
  showScreen('screen-game');
  resizeCanvas();
  const cfg = ROLES[data.charName] || ROLES['剑修'];
  game = {
    charName: data.charName,
    cfg,
    chapter: data.chapter || 1,
    room: data.room || 1,
    hp: data.hp,
    maxHp: data.maxHp || cfg.hp,
    shield: data.shield,
    maxShield: data.maxShield || cfg.shield,
    energy: data.energy,
    maxEnergy: data.maxEnergy || cfg.energy,
    coins: data.coins || 0,

    player: {
      x: CW * 0.5, y: CH * 0.5,
      r: 18,
      invincible: 0,
      lastHitTime: -999,
      attackTimer: 0,
      skillTimer: 0,
      skillActive: 0,
      dirX: 1, dirY: 0
    },
    bullets: [],
    enemyBullets: [],
    enemies: [],
    pickups: [],
    portal: null,
    paused: false,
    over: false,
    time: 0,
    roomCleared: false
  };
  spawnRoomEnemies();
  updateHUD();
  lastTime = performance.now();
  if (rafId) cancelAnimationFrame(rafId);
  rafId = requestAnimationFrame(loop);
}

/* 生成房间怪物（数值按元气骑士村别映射） */
function spawnRoomEnemies() {
  const g = game;
  g.enemies = [];
  g.bullets = [];
  g.enemyBullets = [];
  g.pickups = [];
  g.portal = null;
  g.roomCleared = false;

  const isBoss = g.room % 5 === 0;
  const ch = g.chapter;

  if (isBoss) {
    const bossHpMap = { 1: 500, 2: 900, 3: 1400 };
    const bossDmgMap = { 1: 2, 2: 3, 3: 4 };
    g.enemies.push({
      x: CW * 0.5, y: CH * 0.25,
      r: 34,
      hp: bossHpMap[ch] || 500,
      maxHp: bossHpMap[ch] || 500,
      damage: bossDmgMap[ch] || 2,
      speed: 75,
      isBoss: true,
      shootTimer: 1.2,
      stun: 0,
      hitFlash: 0
    });
  } else {
    const count = Math.min(4 + g.room, 8);
    const hpRange = ch === 1 ? [8, 16] : ch === 2 ? [16, 28] : [24, 40];
    const dmgRange = ch === 1 ? [1, 2] : ch === 2 ? [2, 3] : [3, 4];
    for (let i = 0; i < count; i++) {
      const hp = randInt(hpRange[0], hpRange[1]);
      g.enemies.push({
        x: 90 + Math.random() * (CW - 180),
        y: 90 + Math.random() * (CH - 180),
        r: 16,
        hp, maxHp: hp,
        damage: randInt(dmgRange[0], dmgRange[1]),
        speed: randInt(80, 120),
        isBoss: false,
        shootTimer: Math.random() * 1.5 + 0.8,
        stun: 0,
        hitFlash: 0
      });
    }
  }
}

function randInt(a, b) { return Math.floor(Math.random() * (b - a + 1)) + a; }

/* 主循环 */
function loop(now) {
  const dt = Math.min((now - lastTime) / 1000, 0.05);
  lastTime = now;
  if (game) {
    if (!game.paused && !game.over) {
      updateGame(dt);
    }
    drawGame();
    updateHUD();
  }
  rafId = requestAnimationFrame(loop);
}

function updateGame(dt) {
  const g = game;
  const p = g.player;
  g.time += dt;

  /* 移动输入 */
  let mx = 0, my = 0;
  if (keys['w'] || keys['arrowup']) my -= 1;
  if (keys['s'] || keys['arrowdown']) my += 1;
  if (keys['a'] || keys['arrowleft']) mx -= 1;
  if (keys['d'] || keys['arrowright']) mx += 1;
  if (Math.hypot(joystickVec.x, joystickVec.y) > 0.15) {
    mx = joystickVec.x; my = joystickVec.y;
  }
  const len = Math.hypot(mx, my);
  if (len > 0) {
    mx /= len; my /= len;
    const sp = g.cfg.speed;
    p.x = clamp(p.x + mx * sp * dt, 24, CW - 24);
    p.y = clamp(p.y + my * sp * dt, 24, CH - 24);
  }

  /* 无敌帧与护盾回复 */
  if (p.invincible > 0) p.invincible -= dt;
  if (g.time - p.lastHitTime > 3 && g.shield < g.maxShield) {
    g.shield = Math.min(g.maxShield, g.shield + 18 * dt);
  }

  /* 技能计时 */
  if (p.skillTimer > 0) p.skillTimer -= dt;
  if (p.skillActive > 0) p.skillActive -= dt;

  /* 自动攻击 */
  p.attackTimer -= dt;
  const wantAttack = keys['j'] || keys[' '] || attackingByTouch;
  if (wantAttack && p.attackTimer <= 0) {
    tryAttack();
  }

  /* 子弹更新 */
  for (let i = g.bullets.length - 1; i >= 0; i--) {
    const b = g.bullets[i];
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.life -= dt;
    if (b.life <= 0 || b.x < -20 || b.x > CW + 20 || b.y < -20 || b.y > CH + 20) {
      g.bullets.splice(i, 1); continue;
    }
    let hit = false;
    for (const e of g.enemies) {
      if (Math.hypot(b.x - e.x, b.y - e.y) < e.r + 5) {
        e.hp -= b.damage;
        e.hitFlash = 0.1;
        if (b.pierce > 0) { b.pierce--; } else { hit = true; }
        if (e.hp <= 0) killEnemy(e);
        break;
      }
    }
    if (hit) g.bullets.splice(i, 1);
  }

  /* 敌人更新 */
  for (let i = g.enemies.length - 1; i >= 0; i--) {
    const e = g.enemies[i];
    if (e.hp <= 0) { g.enemies.splice(i, 1); continue; }
    if (e.hitFlash > 0) e.hitFlash -= dt;
    if (e.stun > 0) { e.stun -= dt; continue; }

    const dx = p.x - e.x, dy = p.y - e.y;
    const dist = Math.hypot(dx, dy) || 1;
    const sp = e.speed;
    if (dist > e.r + p.r + 4) {
      e.x += dx / dist * sp * dt;
      e.y += dy / dist * sp * dt;
    } else {
      // 近战接触伤害
      hurtPlayer(e.damage);
    }
    e.shootTimer -= dt;
    if (e.shootTimer <= 0) {
      e.shootTimer = e.isBoss ? 0.8 : 1.6;
      const count = e.isBoss ? 8 : 1;
      const baseAng = Math.atan2(dy, dx);
      for (let k = 0; k < count; k++) {
        const ang = e.isBoss ? baseAng + (Math.PI * 2 / count) * k : baseAng;
        g.enemyBullets.push({
          x: e.x, y: e.y,
          vx: Math.cos(ang) * (e.isBoss ? 220 : 260),
          vy: Math.sin(ang) * (e.isBoss ? 220 : 260),
          damage: e.damage,
          r: e.isBoss ? 6 : 5,
          life: 3.5
        });
      }
    }
  }

  /* 敌方子弹更新 */
  for (let i = g.enemyBullets.length - 1; i >= 0; i--) {
    const b = g.enemyBullets[i];
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.life -= dt;
    if (b.life <= 0 || b.x < -20 || b.x > CW + 20 || b.y < -20 || b.y > CH + 20) {
      g.enemyBullets.splice(i, 1); continue;
    }
    if (Math.hypot(b.x - p.x, b.y - p.y) < p.r + b.r) {
      hurtPlayer(b.damage);
      g.enemyBullets.splice(i, 1);
    }
  }

  /* 拾取物 */
  for (let i = g.pickups.length - 1; i >= 0; i--) {
    const pk = g.pickups[i];
    pk.life -= dt;
    if (pk.life <= 0) { g.pickups.splice(i, 1); continue; }
    if (Math.hypot(pk.x - p.x, pk.y - p.y) < p.r + 12) {
      if (pk.type === 'energy') g.energy = Math.min(g.maxEnergy, g.energy + 15);
      if (pk.type === 'coin') g.coins += 1;
      if (pk.type === 'hp') g.hp = Math.min(g.maxHp, g.hp + 1);
      g.pickups.splice(i, 1);
    }
  }

  /* 清房检测与传送门 */
  if (g.enemies.length === 0 && !g.roomCleared) {
    g.roomCleared = true;
    g.portal = { x: CW * 0.5, y: CH * 0.5, r: 28 };
  }
  if (g.portal && Math.hypot(p.x - g.portal.x, p.y - g.portal.y) < p.r + g.portal.r) {
    nextRoom();
  }
}

function killEnemy(e) {
  const g = game;
  g.pickups.push({ x: e.x, y: e.y, type: 'energy', life: 10 });
  g.pickups.push({ x: e.x + 12, y: e.y, type: 'coin', life: 10 });
  if (Math.random() < 0.25) g.pickups.push({ x: e.x, y: e.y - 12, type: 'hp', life: 10 });
}

function tryAttack() {
  const g = game, p = g.player, cfg = g.cfg;
  const skillOn = p.skillActive > 0;
  const interval = cfg.attackInterval * (skillOn ? 0.5 : 1);
  p.attackTimer = interval;

  if (g.energy < cfg.energyCost) return;
  g.energy -= cfg.energyCost;

  // 自动瞄准最近敌人
  let target = null, minD = 9999;
  for (const e of g.enemies) {
    const d = Math.hypot(e.x - p.x, e.y - p.y);
    if (d < minD) { minD = d; target = e; }
  }
  let ang;
  if (target) ang = Math.atan2(target.y - p.y, target.x - p.x);
  else ang = Math.atan2(p.dirY, p.dirX);

  const isArcher = cfg.key === '弓箭';
  const isSword = cfg.key === '剑修';
  const shots = (isSword && skillOn) ? 2 : 1;

  for (let s = 0; s < shots; s++) {
    const spread = shots > 1 ? (s === 0 ? -0.12 : 0.12) : 0;
    const a = ang + spread;
    let dmg = cfg.damage;
    let pierce = 0;
    if (isArcher && skillOn) {
      pierce = 2;
      dmg += 2;
      if (Math.random() < 0.25) dmg *= 2;
    } else if (Math.random() < cfg.critRate) {
      dmg *= 2;
    }
    g.bullets.push({
      x: p.x + Math.cos(a) * 20,
      y: p.y + Math.sin(a) * 20,
      vx: Math.cos(a) * cfg.bulletSpeed,
      vy: Math.sin(a) * cfg.bulletSpeed,
      damage: dmg,
      pierce,
      life: 1.6
    });
  }
}

function triggerSkill() {
  const g = game, p = g.player, cfg = g.cfg;
  if (g.paused || g.over) return;
  if (p.skillTimer > 0) return;
  p.skillTimer = cfg.skillCooldown;

  if (cfg.key === '剑修') {
    p.skillActive = cfg.skillDuration; // 双持/万剑诀
  } else if (cfg.key === '弓箭') {
    p.skillActive = cfg.skillDuration; // 专注射击
  } else if (cfg.key === '法修') {
    // 五雷正法：对最多3个敌人造成8伤害并眩晕2.5秒
    const sorted = [...g.enemies].sort((a, b) =>
      Math.hypot(a.x - p.x, a.y - p.y) - Math.hypot(b.x - p.x, b.y - p.y)
    ).slice(0, 3);
    for (const e of sorted) {
      e.hp -= 8;
      e.stun = 2.5;
      if (e.hp <= 0) killEnemy(e);
    }
  }
}

function hurtPlayer(dmg) {
  const g = game, p = g.player;
  if (p.invincible > 0 || g.over) return;
  p.invincible = 0.6;
  p.lastHitTime = g.time;
  dmg = Math.round(dmg);
  if (dmg <= 0) dmg = 1;

  if (g.shield >= dmg) {
    g.shield -= dmg;
  } else {
    const remain = dmg - g.shield;
    g.shield = 0;
    g.hp -= remain;
  }
  if (g.hp <= 0) {
    g.hp = 0;
    gameOver(false);
  }
}

function nextRoom() {
  const g = game;
  g.room += 1;
  if (g.room > 5) {
    g.room = 1;
    g.chapter += 1;
  }
  if (g.chapter > 3) {
    gameOver(true);
    return;
  }
  spawnRoomEnemies();
}

function gameOver(isWin) {
  const g = game;
  g.over = true;
  // 胜利或失败：如果从存档进入，自动删除该存档
  if (activeSlot !== null) {
    const saves = getSaves();
    saves[activeSlot] = null;
    setSaves(saves);
  }
  document.getElementById('resultTitle').innerText = isWin ? '通关胜利！' : '挑战失败';
  document.getElementById('resultDesc').innerText = isWin
    ? '已通关三章，对应存档已自动删除。'
    : '生命值归零，对应存档已自动删除。';
  document.getElementById('resultModal').classList.add('active');
}

function closeResultAndHome() {
  document.getElementById('resultModal').classList.remove('active');
  activeSlot = null;
  showScreen('screen-home');
}

/* =========================================================
   六、暂停与存档退出规则
   ========================================================= */
function togglePause(show) {
  if (!game || game.over) return;
  game.paused = show;
  document.getElementById('pauseModal').classList.toggle('active', show);
}

function buildSaveData() {
  const g = game;
  return {
    charName: g.charName,
    chapter: g.chapter,
    room: g.room,
    hp: Math.max(1, Math.round(g.hp)),
    maxHp: g.maxHp,
    shield: Math.round(g.shield),
    maxShield: g.maxShield,
    energy: Math.round(g.energy),
    maxEnergy: g.maxEnergy,
    coins: g.coins,
    timestamp: Date.now()
  };
}

function saveAndExit() {
  if (!game) return;
  const saves = getSaves();
  const data = buildSaveData();
  if (activeSlot !== null) {
    // 从存档进入：覆盖进入的存档
    saves[activeSlot] = data;
  } else {
    // 新局：找空槽，否则覆盖第1槽
    const emptyIdx = saves.findIndex(s => s === null);
    const idx = emptyIdx !== -1 ? emptyIdx : 0;
    saves[idx] = data;
    activeSlot = idx;
  }
  setSaves(saves);
  togglePause(false);
  game = null;
  activeSlot = null;
  showScreen('screen-home');
}

function directExit() {
  // 按要求：如果从存档进入，退出来后会覆盖进入的存档
  if (game && activeSlot !== null) {
    const saves = getSaves();
    saves[activeSlot] = buildSaveData();
    setSaves(saves);
  }
  togglePause(false);
  game = null;
  activeSlot = null;
  showScreen('screen-home');
}

/* =========================================================
   七、绘制与HUD（全部使用占位符，后续替换模型）
   ========================================================= */
function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }

function drawGame() {
  const g = game;
  if (!g) return;
  ctx.clearRect(0, 0, CW, CH);

  // 地图占位背景（房间）
  ctx.fillStyle = '#3b3530';
  ctx.fillRect(0, 0, CW, CH);
  ctx.strokeStyle = '#6b5c4b';
  ctx.lineWidth = 4;
  ctx.strokeRect(6, 6, CW - 12, CH - 12);
  // 地砖网格占位
  ctx.strokeStyle = 'rgba(255,255,255,0.05)';
  ctx.lineWidth = 1;
  for (let x = 0; x < CW; x += 64) {
    ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, CH); ctx.stroke();
  }
  for (let y = 0; y < CH; y += 64) {
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(CW, y); ctx.stroke();
  }

  // 传送门占位
  if (g.portal) {
    ctx.save();
    ctx.strokeStyle = '#8ef1c6';
    ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.arc(g.portal.x, g.portal.y, g.portal.r + Math.sin(g.time * 5) * 3, 0, Math.PI * 2);
    ctx.stroke();
    ctx.fillStyle = 'rgba(142,241,198,0.25)';
    ctx.fill();
    ctx.fillStyle = '#fff';
    ctx.font = '12px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('下一关', g.portal.x, g.portal.y + 4);
    ctx.restore();
  }

  // 拾取物
  for (const pk of g.pickups) {
    ctx.beginPath();
    ctx.arc(pk.x, pk.y, 6, 0, Math.PI * 2);
    ctx.fillStyle = pk.type === 'energy' ? '#f1c40f' : pk.type === 'hp' ? '#e74c3c' : '#f39c12';
    ctx.fill();
  }

  // 敌人占位（怪物模型预留）
  for (const e of g.enemies) {
    ctx.save();
    ctx.fillStyle = e.hitFlash > 0 ? '#fff' : (e.isBoss ? '#8e44ad' : '#c0392b');
    ctx.strokeStyle = '#111';
    ctx.lineWidth = 2;
    if (e.isBoss) {
      ctx.fillRect(e.x - e.r, e.y - e.r, e.r * 2, e.r * 2);
      ctx.strokeRect(e.x - e.r, e.y - e.r, e.r * 2, e.r * 2);
      ctx.fillStyle = '#fff';
      ctx.font = 'bold 13px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('Boss占位', e.x, e.y + 4);
    } else {
      ctx.beginPath();
      ctx.arc(e.x, e.y, e.r, 0, Math.PI * 2);
      ctx.fill(); ctx.stroke();
      ctx.fillStyle = '#fff';
      ctx.font = '10px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('怪', e.x, e.y + 3);
    }
    // 眩晕提示
    if (e.stun > 0) {
      ctx.fillStyle = '#f1c40f';
      ctx.font = '12px sans-serif';
      ctx.fillText('⚡', e.x, e.y - e.r - 6);
    }
    // 血条
    const w = e.r * 2.2;
    ctx.fillStyle = '#222';
    ctx.fillRect(e.x - w / 2, e.y - e.r - 12, w, 5);
    ctx.fillStyle = '#e74c3c';
    ctx.fillRect(e.x - w / 2, e.y - e.r - 12, w * Math.max(0, e.hp / e.maxHp), 5);
    ctx.restore();
  }

  // 玩家子弹
  ctx.fillStyle = '#ffe680';
  for (const b of g.bullets) {
    ctx.beginPath();
    ctx.arc(b.x, b.y, 5, 0, Math.PI * 2);
    ctx.fill();
  }

  // 敌方子弹
  ctx.fillStyle = '#ff6b6b';
  for (const b of g.enemyBullets) {
    ctx.beginPath();
    ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2);
    ctx.fill();
  }

  // 玩家占位（角色立绘预留）
  const p = g.player;
  ctx.save();
  if (p.invincible > 0 && Math.floor(g.time * 20) % 2 === 0) {
    ctx.globalAlpha = 0.45;
  }
  ctx.fillStyle = '#5dade2';
  ctx.strokeStyle = '#fff';
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
  ctx.fill(); ctx.stroke();
  ctx.fillStyle = '#fff';
  ctx.font = 'bold 11px sans-serif';
  ctx.textAlign = 'center';
  ctx.fillText(g.cfg.key + '立绘', p.x, p.y + 4);

  // 技能激活光环
  if (p.skillActive > 0) {
    ctx.strokeStyle = '#f1c40f';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r + 6, 0, Math.PI * 2);
    ctx.stroke();
  }
  ctx.restore();
}

function updateHUD() {
  const g = game;
  if (!g) return;
  const p = g.player;
  const skillReady = p.skillTimer <= 0;
  const skillText = skillReady
    ? (g.cfg.key + '技能就绪')
    : (g.cfg.key + '技能CD ' + Math.ceil(p.skillTimer) + 's');

  document.getElementById('hud').innerHTML = `
    <div><b>${g.charName}（${g.cfg.orig}）</b>　第${g.chapter}章 房间${g.room}　金币：${g.coins}</div>
    <div class="hud-bars">
      <span>生命</span>
      <div class="bar hp-bar"><i style="width:${(g.hp / g.maxHp) * 100}%"></i></div>
      <span>${Math.ceil(g.hp)}/${g.maxHp}</span>
      <span>护盾</span>
      <div class="bar shield-bar"><i style="width:${(g.shield / g.maxShield) * 100}%"></i></div>
      <span>${Math.ceil(g.shield)}/${g.maxShield}</span>
      <span>能量</span>
      <div class="bar energy-bar"><i style="width:${(g.energy / g.maxEnergy) * 100}%"></i></div>
      <span>${Math.ceil(g.energy)}/${g.maxEnergy}</span>
    </div>
    <div>${skillText}（点右下角技能键或按K触发）</div>
  `;
}

/* 键盘K触发技能 */
window.addEventListener('keydown', e => {
  if (e.key.toLowerCase() === 'k' && game && !game.paused && !game.over) {
    triggerSkill();
  }
});

/* 初始化角色详情默认显示 */
switchRoleDetail('剑修', document.querySelector('#detailTabs span'));
</script>
</body>
</html>
