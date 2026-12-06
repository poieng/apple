<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="工作台" />
  <title>个人工作台 · Workspace</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --bg: #F5F5F7;
      --card: #FFFFFF;
      --text-main: #1D1D1F;
      --text-sub: #86868B;
      --border: #E5E5EA;
      --accent: #0071E3;
      --accent-soft: #E8F2FC;
      --danger: #FF3B30;
      --success: #34C759;
      --warn: #FF9500;
      --radius: 18px;
      --shadow: 0 4px 20px rgba(0, 0, 0, 0.035);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Helvetica Neue", sans-serif;
      background-color: var(--bg);
      color: var(--text-main);
      line-height: 1.5;
      padding: env(safe-area-inset-top) 16px 40px 16px;
    }

    .container { max-width: 1080px; margin: 0 auto; }

    /* 顶部导航栏 */
    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 20px 0 18px 0;
    }

    .date-bar { display: flex; align-items: center; gap: 10px; }
    .date-bar h1 { font-size: 22px; font-weight: 700; letter-spacing: -0.5px; }
    .date-bar input[type="date"] {
      border: 1px solid var(--border);
      background: var(--card);
      padding: 6px 10px;
      border-radius: 10px;
      font-size: 13px;
      color: var(--text-main);
      font-family: inherit;
    }
    .btn-today {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 6px 12px;
      border-radius: 10px;
      font-size: 13px;
      cursor: pointer;
      color: var(--accent);
      font-weight: 500;
    }

    /* 视图切换分段控制器 */
    .segmented-control {
      display: inline-flex;
      background: #E5E5EA;
      padding: 3px;
      border-radius: 12px;
    }
    .segmented-control button {
      border: none;
      background: transparent;
      padding: 7px 18px;
      border-radius: 9px;
      font-size: 14px;
      font-weight: 600;
      color: var(--text-sub);
      cursor: pointer;
      transition: all 0.2s ease;
    }
    .segmented-control button.active {
      background: var(--card);
      color: var(--text-main);
      box-shadow: 0 2px 6px rgba(0,0,0,0.08);
    }

    .sync-status { font-size: 12px; color: var(--text-sub); display: flex; align-items: center; gap: 6px; }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--success); }
    .dot.syncing { background: var(--warn); }

    /* Bento Grid 四宫格 */
    .bento-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
    }
    @media (max-width: 768px) {
      .bento-grid { grid-template-columns: 1fr; }
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .card-title { font-size: 16px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
    .badge {
      font-size: 12px;
      background: var(--bg);
      color: var(--text-sub);
      padding: 2px 8px;
      border-radius: 20px;
      font-weight: 500;
    }

    /* 输入框组合 */
    .input-row { display: flex; gap: 8px; }
    .input-row input, .input-row select {
      flex: 1;
      border: 1px solid var(--border);
      background: var(--bg);
      padding: 10px 12px;
      border-radius: 12px;
      font-size: 14px;
      outline: none;
      transition: border 0.2s;
    }
    .input-row input:focus { border-color: var(--accent); background: #fff; }
    .btn-add {
      background: var(--text-main);
      color: #fff;
      border: none;
      padding: 0 16px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }
    .btn-add:active { opacity: 0.8; }

    /* 任务列表 */
    .item-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
    .item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 12px;
      background: var(--bg);
      border-radius: 12px;
      gap: 10px;
      transition: opacity 0.2s;
    }
    .item.done { opacity: 0.5; }
    .item.done .item-text { text-decoration: line-through; }
    .item-left { display: flex; align-items: center; gap: 10px; flex: 1; cursor: pointer; }
    .checkbox {
      width: 20px; height: 20px;
      border-radius: 6px;
      border: 2px solid #C7C7CC;
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
    }
    .item.done .checkbox { background: var(--accent); border-color: var(--accent); }
    .item.done .checkbox::after { content: "✓"; color: #fff; font-size: 12px; font-weight: bold; }
    .item-text { font-size: 14px; word-break: break-all; }
    .item-meta { font-size: 12px; color: var(--accent); background: var(--accent-soft); padding: 2px 7px; border-radius: 6px; white-space: nowrap; }
    .btn-del {
      border: none; background: transparent; color: #AEAEB2;
      font-size: 16px; cursor: pointer; padding: 2px 6px;
    }
    .btn-del:hover { color: var(--danger); }

    /* 运动快捷按钮 */
    .workout-tags { display: flex; flex-wrap: wrap; gap: 8px; }
    .tag-btn {
      border: 1px solid var(--border);
      background: var(--bg);
      padding: 7px 14px;
      border-radius: 20px;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      color: var(--text-main);
    }
    .tag-btn.selected {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    /* 日记视图 */
    .journal-layout {
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 16px;
    }
    @media (max-width: 768px) {
      .journal-layout { grid-template-columns: 1fr; }
    }
    .mood-bar { display: flex; gap: 8px; flex-wrap: wrap; }
    .mood-chip {
      padding: 6px 12px; border-radius: 20px; font-size: 13px;
      background: var(--bg); border: 1px solid var(--border); cursor: pointer;
    }
    .mood-chip.active { background: var(--text-main); color: #fff; border-color: var(--text-main); }
    textarea.journal-editor {
      width: 100%;
      min-height: 360px;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      font-size: 15px;
      line-height: 1.75;
      font-family: inherit;
      resize: vertical;
      outline: none;
      background: #FAFAFC;
    }
    textarea.journal-editor:focus { background: #fff; border-color: var(--accent); }
    .history-item {
      padding: 10px 12px; border-radius: 12px; cursor: pointer;
      border: 1px solid transparent; background: var(--bg); margin-bottom: 8px;
    }
    .history-item.active { border-color: var(--accent); background: var(--accent-soft); }
    .history-date { font-size: 13px; font-weight: 700; }
    .history-preview { font-size: 12px; color: var(--text-sub); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; margin-top: 2px; }

    /* 密码锁遮罩 */
    #lock-screen {
      position: fixed; inset: 0; background: rgba(245, 245, 247, 0.96);
      backdrop-filter: blur(12px); z-index: 9999;
      display: flex; align-items: center; justify-content: center; padding: 20px;
    }
    .lock-box {
      background: var(--card); padding: 32px 24px; border-radius: 24px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.08); width: 100%; max-width: 340px; text-align: center;
    }
    .lock-box h2 { font-size: 18px; margin-bottom: 8px; }
    .lock-box p { font-size: 13px; color: var(--text-sub); margin-bottom: 20px; }
    .lock-box input {
      width: 100%; padding: 12px; border-radius: 12px; border: 1px solid var(--border);
      font-size: 16px; text-align: center; margin-bottom: 12px; outline: none;
    }
    .lock-box button {
      width: 100%; padding: 12px; border-radius: 12px; border: none;
      background: var(--text-main); color: #fff; font-size: 15px; font-weight: 600; cursor: pointer;
    }
    .hidden { display: none !important; }
  </style>
</head>
<body>

  <!-- 访问密码弹窗 -->
  <div id="lock-screen">
    <div class="lock-box">
      <h2>个人工作台</h2>
      <p>首次访问请输入你的专属口令<br>验证后当前设备将自动记住</p>
      <input type="password" id="passcode-input" placeholder="输入访问密码" onkeypress="if(event.key==='Enter') unlockApp()" />
      <button onclick="unlockApp()">进入工作台</button>
    </div>
  </div>

  <div class="container">
    <header>
      <div class="date-bar">
        <h1 id="display-date-title">工作台</h1>
        <input type="date" id="date-picker" onchange="changeDate(this.value)" />
        <button class="btn-today" onclick="goToday()">今天</button>
      </div>

      <div class="segmented-control">
        <button id="tab-board" class="active" onclick="switchTab('board')">个人工作台</button>
        <button id="tab-journal" onclick="switchTab('journal')">每日日记</button>
      </div>

      <div class="sync-status">
        <span class="dot" id="sync-dot"></span>
        <span id="sync-text">云端已同步</span>
      </div>
    </header>

    <!-- 视图一：个人工作台 -->
    <main id="view-board" class="bento-grid">
      <!-- 1. 工作任务 -->
      <section class="card">
        <div class="card-header">
          <div class="card-title">💼 工作任务</div>
          <span class="badge" id="count-work">0 待办</span>
        </div>
        <div class="input-row">
          <input type="text" id="input-work" placeholder="添加核心工作推进项..." onkeypress="if(event.key==='Enter') addItem('work')" />
          <button class="btn-add" onclick="addItem('work')">添加</button>
        </div>
        <ul class="item-list" id="list-work"></ul>
      </section>

      <!-- 2. 生活待办 -->
      <section class="card">
        <div class="card-header">
          <div class="card-title">🌿 其他生活待办</div>
          <span class="badge" id="count-life">0 待办</span>
        </div>
        <div class="input-row">
          <input type="text" id="input-life" placeholder="采购、宠物、日常琐事..." onkeypress="if(event.key==='Enter') addItem('life')" />
          <button class="btn-add" onclick="addItem('life')">添加</button>
        </div>
        <ul class="item-list" id="list-life"></ul>
      </section>

      <!-- 3. 其他提醒 -->
      <section class="card">
        <div class="card-header">
          <div class="card-title">⏰ 其他提醒</div>
          <span class="badge" id="count-remind">0 项</span>
        </div>
        <div class="input-row">
          <input type="text" id="input-remind" placeholder="重要节点 / 缴费 / 预约..." onkeypress="if(event.key==='Enter') addItem('remind')" />
          <input type="text" id="input-remind-tag" placeholder="时间标签(选填)" style="max-width: 115px;" onkeypress="if(event.key==='Enter') addItem('remind')" />
          <button class="btn-add" onclick="addItem('remind')">添加</button>
        </div>
        <ul class="item-list" id="list-remind"></ul>
      </section>

      <!-- 4. 运动记录 -->
      <section class="card">
        <div class="card-header">
          <div class="card-title">🏋️ 运动记录</div>
          <span class="badge" id="count-workout">今日记录</span>
        </div>
        <div class="workout-tags" id="workout-presets">
          <button class="tag-btn selected" onclick="selectWorkoutType(this, '力量训练')">力量训练</button>
          <button class="tag-btn" onclick="selectWorkoutType(this, '普拉提')">普拉提</button>
          <button class="tag-btn" onclick="selectWorkoutType(this, '跑步/有氧')">跑步/有氧</button>
          <button class="tag-btn" onclick="selectWorkoutType(this, '休息日')">休息日</button>
        </div>
        <div class="input-row">
          <input type="text" id="input-workout-note" placeholder="备注时长或部位（如：练背+跑步45min）" onkeypress="if(event.key==='Enter') addWorkout()" />
          <button class="btn-add" onclick="addWorkout()">打卡</button>
        </div>
        <ul class="item-list" id="list-workout"></ul>
      </section>
    </main>

    <!-- 视图二：每日日记 -->
    <main id="view-journal" class="journal-layout hidden">
      <aside class="card">
        <div class="card-header">
          <div class="card-title">📅 近期日记归档</div>
        </div>
        <div id="journal-history-list"></div>
      </aside>

      <section class="card">
        <div class="card-header">
          <div class="card-title" id="journal-current-date">今日随笔</div>
          <span class="badge" id="journal-save-tip">自动保存至云端</span>
        </div>
        <div class="mood-bar" id="mood-bar">
          <span class="mood-chip" onclick="setMood('专注高效')">🎯 专注高效</span>
          <span class="mood-chip" onclick="setMood('松弛平静')">☕️ 松弛平静</span>
          <span class="mood-chip" onclick="setMood('充实满足')">✨ 充实满足</span>
          <span class="mood-chip" onclick="setMood('略感疲惫')">🔋 略感疲惫</span>
        </div>
        <textarea class="journal-editor" id="journal-content" placeholder="记录今天的思考、创作灵感、或者单纯想留下的几句话..." oninput="debounceSaveJournal()"></textarea>
      </section>
    </main>
  </div>

  <script>
    // ==========================================
    // 【核心配置区】已配置完成
    // ==========================================
    const SUPABASE_URL = 'https://aygwcgidxcudbecsyash.supabase.co';
    const SUPABASE_ANON_KEY = 'sb_publishable_NikjOdhbGATUIh3PVCQPDg_7da5r__h';
    const ACCESS_PASSCODE = '021011'; // 建议改成你自己的访问密码
    // ==========================================

    const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    let currentDate = getTodayStr();
    let selectedWorkoutType = '力量训练';
    let appData = {
      work: [],
      life: [],
      remind: [],
      workouts: {},
      journals: {}
    };
    let saveTimer = null;

    function getTodayStr() {
      const d = new Date();
      return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
    }

    function formatFriendlyDate(dateStr) {
      const [y, m, d] = dateStr.split('-').map(Number);
      const dateObj = new Date(y, m - 1, d);
      const weeks = ['周日', '周一', '周二', '周三', '周四', '周五', '周六'];
      return `${m}月${d}日 · ${weeks[dateObj.getDay()]}`;
    }

    function checkAuth() {
      if (localStorage.getItem('ws_unlocked') === ACCESS_PASSCODE) {
        document.getElementById('lock-screen').classList.add('hidden');
        initApp();
      }
    }

    function unlockApp() {
      const val = document.getElementById('passcode-input').value;
      if (val === ACCESS_PASSCODE) {
        localStorage.setItem('ws_unlocked', ACCESS_PASSCODE);
        document.getElementById('lock-screen').classList.add('hidden');
        initApp();
      } else {
        alert('口令不正确，请重新输入');
      }
    }

    async function initApp() {
      document.getElementById('date-picker').value = currentDate;
      updateDateDisplay();
      await loadFromCloud();

      sb.channel('workspace-sync')
        .on('postgres_changes', { event: '*', schema: 'public', table: 'workspace_records' }, payload => {
          if (payload.new && payload.new.id === 'main_data') {
            appData = { ...appData, ...payload.new.content };
            renderAll();
            setSyncState('云端实时已同步', false);
          }
        })
        .subscribe();
    }

    async function loadFromCloud() {
      setSyncState('正在拉取云端数据...', true);
      const { data, error } = await sb
        .from('workspace_records')
        .select('content')
        .eq('id', 'main_data')
        .single();

      if (data && data.content) {
        appData = { ...appData, ...data.content };
      } else if (error && error.code === 'PGRST116') {
        await saveToCloud();
      }
      renderAll();
      setSyncState('云端已同步', false);
    }

    async function saveToCloud() {
      setSyncState('同步中...', true);
      await sb.from('workspace_records').upsert({
        id: 'main_data',
        content: appData,
        updated_at: new Date().toISOString()
      });
      setSyncState('云端已同步', false);
    }

    function setSyncState(text, syncing) {
      document.getElementById('sync-text').innerText = text;
      const dot = document.getElementById('sync-dot');
      syncing ? dot.classList.add('syncing') : dot.classList.remove('syncing');
    }

    function switchTab(tab) {
      document.getElementById('tab-board').classList.toggle('active', tab === 'board');
      document.getElementById('tab-journal').classList.toggle('active', tab === 'journal');
      document.getElementById('view-board').classList.toggle('hidden', tab !== 'board');
      document.getElementById('view-journal').classList.toggle('hidden', tab !== 'journal');
      if (tab === 'journal') renderJournal();
    }

    function changeDate(val) {
      if (!val) return;
      currentDate = val;
      updateDateDisplay();
      renderAll();
    }

    function goToday() {
      currentDate = getTodayStr();
      document.getElementById('date-picker').value = currentDate;
      updateDateDisplay();
      renderAll();
    }

    function updateDateDisplay() {
      document.getElementById('display-date-title').innerText = formatFriendlyDate(currentDate);
      document.getElementById('journal-current-date').innerText = `${currentDate} · 日记`;
    }

    function addItem(category) {
      const input = document.getElementById(`input-${category}`);
      const text = input.value.trim();
      if (!text) return;

      const newItem = {
        id: Date.now().toString(),
        text,
        done: false,
        date: currentDate
      };

      if (category === 'remind') {
        const tagInput = document.getElementById('input-remind-tag');
        newItem.tag = tagInput.value.trim();
        tagInput.value = '';
      }

      appData[category].unshift(newItem);
      input.value = '';
      renderAll();
      saveToCloud();
    }

    function toggleItem(category, id) {
      const target = appData[category].find(i => i.id === id);
      if (target) {
        target.done = !target.done;
        target.doneDate = target.done ? currentDate : null;
        renderAll();
        saveToCloud();
      }
    }

    function deleteItem(category, id) {
      appData[category] = appData[category].filter(i => i.id !== id);
      renderAll();
      saveToCloud();
    }

    function selectWorkoutType(btn, type) {
      document.querySelectorAll('#workout-presets .tag-btn').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      selectedWorkoutType = type;
    }

    function addWorkout() {
      const noteInput = document.getElementById('input-workout-note');
      const note = noteInput.value.trim();
      if (!appData.workouts[currentDate]) appData.workouts[currentDate] = [];

      appData.workouts[currentDate].push({
        id: Date.now().toString(),
        type: selectedWorkoutType,
        note: note || '已完成打卡'
      });

      noteInput.value = '';
      renderWorkouts();
      saveToCloud();
    }

    function deleteWorkout(id) {
      if (!appData.workouts[currentDate]) return;
      appData.workouts[currentDate] = appData.workouts[currentDate].filter(w => w.id !== id);
      renderWorkouts();
      saveToCloud();
    }

    function setMood(mood) {
      if (!appData.journals[currentDate]) appData.journals[currentDate] = { mood: '', text: '' };
      appData.journals[currentDate].mood = mood;
      renderJournal();
      saveToCloud();
    }

    function debounceSaveJournal() {
      document.getElementById('journal-save-tip').innerText = '正在保存...';
      if (!appData.journals[currentDate]) appData.journals[currentDate] = { mood: '', text: '' };
      appData.journals[currentDate].text = document.getElementById('journal-content').value;

      clearTimeout(saveTimer);
      saveTimer = setTimeout(async () => {
        await saveToCloud();
        document.getElementById('journal-save-tip').innerText = '已保存至云端';
        renderJournalHistory();
      }, 800);
    }

    function renderAll() {
      renderList('work');
      renderList('life');
      renderList('remind');
      renderWorkouts();
      renderJournal();
    }

    function renderList(category) {
      const listEl = document.getElementById(`list-${category}`);
      const visibleItems = appData[category].filter(item => !item.done || item.doneDate === currentDate);
      const pendingCount = visibleItems.filter(i => !i.done).length;
      document.getElementById(`count-${category}`).innerText = `${pendingCount} 待办`;

      listEl.innerHTML = visibleItems.map(item => `
        <li class="item ${item.done ? 'done' : ''}">
          <div class="item-left" onclick="toggleItem('${category}', '${item.id}')">
            <div class="checkbox"></div>
            <span class="item-text">${escapeHtml(item.text)}</span>
            ${item.tag ? `<span class="item-meta">${escapeHtml(item.tag)}</span>` : ''}
          </div>
          <button class="btn-del" onclick="deleteItem('${category}', '${item.id}')">×</button>
        </li>
      `).join('');
    }

    function renderWorkouts() {
      const listEl = document.getElementById('list-workout');
      const todayWorkouts = appData.workouts[currentDate] || [];
      document.getElementById('count-workout').innerText = `${todayWorkouts.length} 条记录`;

      listEl.innerHTML = todayWorkouts.map(w => `
        <li class="item">
          <div class="item-left" style="cursor: default;">
            <span class="item-meta">${escapeHtml(w.type)}</span>
            <span class="item-text">${escapeHtml(w.note)}</span>
          </div>
          <button class="btn-del" onclick="deleteWorkout('${w.id}')">×</button>
        </li>
      `).join('');
    }

    function renderJournal() {
      const entry = appData.journals[currentDate] || { mood: '', text: '' };
      document.getElementById('journal-content').value = entry.text || '';

      document.querySelectorAll('.mood-chip').forEach(chip => {
        chip.classList.toggle('active', chip.innerText.includes(entry.mood) && entry.mood !== '');
      });
      renderJournalHistory();
    }

    function renderJournalHistory() {
      const historyEl = document.getElementById('journal-history-list');
      const dates = Object.keys(appData.journals)
        .filter(d => appData.journals[d].text || appData.journals[d].mood)
        .sort((a, b) => b.localeCompare(a));

      if (dates.length === 0) {
        historyEl.innerHTML = `<p style="font-size:13px; color:var(--text-sub);">暂无历史日记，写下今天的第一篇吧。</p>`;
        return;
      }

      historyEl.innerHTML = dates.map(d => {
        const j = appData.journals[d];
        return `
          <div class="history-item ${d === currentDate ? 'active' : ''}" onclick="changeDate('${d}')">
            <div class="history-date">${formatFriendlyDate(d)} ${j.mood ? '· ' + j.mood : ''}</div>
            <div class="history-preview">${escapeHtml(j.text || '（仅记录了心情状态）')}</div>
          </div>
        `;
      }).join('');
    }

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    checkAuth();
  </script>
</body>
</html>
