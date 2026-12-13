---
title: 高频词汇
description: 单词
icon: simple/bookstack
tags:
    - Vietnamese
    - vocabulary
# date: 2026-09-29 10:19:00
# authors:
#     - PAlex
hide:
    - toc
    - feedback
---
<div id="vn-vocab-app" style="width: 100%; max-width: 640px; margin: 0 auto;"></div>

<script>
(function() {
  const host = document.getElementById('vn-vocab-app');
  if (!host) return;

  const shadow = host.attachShadow({ mode: 'open' });

  // 1. 注入样式
  const style = document.createElement('style');
  style.textContent = `
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    .app-container {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", sans-serif;
      display: flex; flex-direction: column; align-items: center;
      width: 100%;
    }
    .card {
      width: 100%; background: var(--md-default-bg-color, #fff);
      border-radius: 12px; border: 1px solid var(--md-default-fg-color--lightest, #e0e0e0);
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      padding: 24px 20px; text-align: center; min-height: 160px;
      display: flex; flex-direction: column; justify-content: center; position: relative;
      transition: background-color 0.3s, border-color 0.3s;
    }
    .word-container {
      display: flex; align-items: center; justify-content: center; gap: 12px;
      flex-wrap: wrap; width: 100%;
    }
    .word {
      font-size: 28px; font-weight: 600; color: var(--md-default-fg-color, #1a202c);
      word-break: break-word; line-height: 1.4;
    }
    .pos-tag {
      display: inline-block; font-size: 12px; color: var(--md-default-fg-color--light, #718096);
      background: var(--md-default-fg-color--lightest, #f0f0f0);
      padding: 2px 8px; border-radius: 12px; margin-top: 6px;
      font-weight: normal; font-family: monospace;
    }
    .speak-btn {
      background: var(--md-default-fg-color--lightest, #f0f0f0);
      border: none; border-radius: 50%;
      width: 36px; height: 36px;
      display: flex; align-items: center; justify-content: center;
      cursor: pointer; font-size: 18px; transition: background 0.2s, transform 0.1s;
      flex: none; padding: 0;
    }
    .speak-btn:hover { background: var(--md-default-fg-color--light, #e0e0e0); }
    .speak-btn:active { transform: scale(0.9); }
    .speak-btn.small { width: 26px; height: 26px; font-size: 14px; }

    .meaning {
      font-size: 20px; color: var(--md-default-fg-color, #4a5568);
      margin-top: 8px; line-height: 1.5; width: 100%; font-weight: 500;
    }

    .examples-container {
      margin-top: 20px; padding-top: 16px;
      border-top: 1px dashed var(--md-default-fg-color--lightest, #e0e0e0);
      width: 100%; display: flex; flex-direction: column; gap: 12px; text-align: left;
    }
    .example-item {
      display: flex; flex-direction: column; gap: 4px;
      background: var(--md-default-bg-color, #fafafa);
      padding: 10px 12px; border-radius: 8px;
      border: 1px solid var(--md-default-fg-color--lightest, #eee);
    }
    .example-vi {
      font-size: 15px; color: var(--md-default-fg-color, #2d3748); font-style: italic;
      display: flex; align-items: flex-start; gap: 8px; justify-content: space-between;
    }
    .example-vi span { flex: 1; }
    .example-zh {
      font-size: 13px; color: var(--md-default-fg-color--light, #718096);
      padding-left: 2px;
    }

    .done { font-size: 20px; color: #38a169; font-weight: 600; padding: 20px 0; }
    [data-md-color-scheme="slate"] .done { color: #68d391; }

    .btns { width: 100%; margin-top: 20px; display: flex; gap: 12px; }
    .btns button {
      flex: 1; padding: 14px 0; border: none; border-radius: 8px;
      font-size: 16px; font-weight: 600; cursor: pointer;
      transition: transform 0.1s; font-family: inherit;
      background: var(--md-default-fg-color--lightest, #e2e8f0);
      color: var(--md-default-fg-color, #2d3748);
    }
    .btns button:active { transform: scale(0.97); }
    .btn-flip { flex: 100% !important; }
    .btn-right { background: #9ae6b4 !important; color: #22543d !important; }
    .btn-wrong { background: #feb2b2 !important; color: #742a2a !important; }

    /* --- 修复：发音设置文字颜色 --- */
    .settings-toggle {
      width: 100%; text-align: center; margin-top: 16px; cursor: pointer;
      font-size: 13px;
      color: #2c7a7b; /* 固定主题青绿色，防融合 */
      display: flex; align-items: center; justify-content: center; gap: 4px;
      user-select: none; font-weight: 600;
    }
    .settings-toggle:hover { text-decoration: underline; }
    [data-md-color-scheme="slate"] .settings-toggle { color: #68d391; } /* 暗色模式调亮 */

    .settings-panel {
      display: none; width: 100%; background: var(--md-default-fg-color--lightest, #f8f9fa);
      border-radius: 8px; padding: 16px; margin-top: 10px; text-align: left;
      font-size: 14px; color: var(--md-default-fg-color, #2d3748);
      flex-direction: column; gap: 12px;
      border: 1px solid var(--md-default-fg-color--lightest, #eee);
    }
    .settings-panel.show { display: flex; }
    .setting-row { display: flex; flex-direction: column; gap: 6px; }
    .setting-row label { font-weight: 600; font-size: 13px; color: var(--md-default-fg-color--light, #718096); }
    .setting-row select, .setting-row input[type="range"] {
      width: 100%; padding: 8px; border-radius: 6px;
      border: 1px solid var(--md-default-fg-color--lightest, #ccc);
      background: var(--md-default-bg-color, #fff);
      color: var(--md-default-fg-color, #1a202c);
      font-family: inherit; font-size: 14px;
    }
    .slider-val { font-size: 12px; color: #2c7a7b; text-align: right; margin-top: -4px; }

    .footer { width: 100%; margin-top: 12px; display: flex; justify-content: space-between; align-items: center; font-size: 13px; color: var(--md-default-fg-color--light, #718096); gap: 8px; }
    .status { flex: 1; text-align: center; }

    .action-btn {
      background: transparent; border: 1px solid var(--md-default-fg-color--lightest, #e0e0e0);
      color: var(--md-default-fg-color--light, #718096); font-size: 12px;
      padding: 4px 10px; border-radius: 4px; cursor: pointer;
      flex: none; font-weight: normal; transition: all 0.2s;
    }
    .action-btn:hover { background: var(--md-default-fg-color--lightest, #e2e8f0); color: var(--md-default-fg-color, #1a202c); }

    /* 修复：今日统计按钮，固定显眼颜色 */
    .action-btn.stats-btn-color {
      color: #2c7a7b !important;
      border-color: #2c7a7b !important;
      font-weight: 600 !important;
    }
    [data-md-color-scheme="slate"] .action-btn.stats-btn-color {
      color: #68d391 !important;
      border-color: #68d391 !important;
    }

    /* 统计弹窗样式 */
    .stats-overlay {
      display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0;
      background: rgba(0,0,0,0.5); z-index: 1000; justify-content: center; align-items: center;
      padding: 20px;
    }
    .stats-overlay.show { display: flex; }
    .stats-modal {
      background: var(--md-default-bg-color, #fff); border-radius: 16px;
      width: 100%; max-width: 320px; padding: 24px; text-align: center;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
      animation: popIn 0.3s ease-out;
      color: var(--md-default-fg-color, #1a202c);
    }
    .stats-title { font-size: 20px; font-weight: 600; margin-bottom: 20px; }
    .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 20px; }
    .stat-box {
      background: var(--md-default-fg-color--lightest, #f8f9fa); border-radius: 8px; padding: 12px;
    }
    .stat-num { font-size: 24px; font-weight: 700; margin-top: 4px; }
    .stat-num.green { color: #38a169; }
    .stat-num.red { color: #e53e3e; }
    .stat-label { font-size: 12px; color: var(--md-default-fg-color--light, #718096); }
    .stat-row { margin-bottom: 12px; font-size: 14px; color: var(--md-default-fg-color--light, #4a5568); }
    .stat-row strong { color: var(--md-default-fg-color, #1a202c); font-size: 16px; margin-left: 6px; }
    .stats-close {
      width: 100%; padding: 12px; border: none; border-radius: 8px;
      background: #2c7a7b; color: white; font-weight: 600;
      cursor: pointer; font-size: 15px; margin-top: 10px;
    }
    [data-md-color-scheme="slate"] .stats-close { background: #319795; }
    @keyframes popIn { from { transform: scale(0.95); opacity: 0; } to { transform: scale(1); opacity: 1; } }

    [data-md-color-scheme="slate"] .card { background: var(--md-default-bg-color, #1e1e1e); border-color: var(--md-default-fg-color--lightest, #333); }
    [data-md-color-scheme="slate"] .speak-btn { background: #333; }
    [data-md-color-scheme="slate"] .speak-btn:hover { background: #444; }
    [data-md-color-scheme="slate"] .btns button { background: #333; color: #eee; }
    [data-md-color-scheme="slate"] .action-btn { border-color: #444; color: #aaa; }
    [data-md-color-scheme="slate"] .action-btn:hover { background: #333; color: #fff; }
    [data-md-color-scheme="slate"] .examples-container { border-color: #333; }
    [data-md-color-scheme="slate"] .example-item { background: #2a2a2a; border-color: #444; }
    [data-md-color-scheme="slate"] .settings-panel { background: #2a2a2a; border-color: #444; }
    [data-md-color-scheme="slate"] .setting-row select { border-color: #555; }
    [data-md-color-scheme="slate"] .pos-tag { background: #333; color: #aaa; }
    [data-md-color-scheme="slate"] .stats-modal { background: #1e1e1e; }
    [data-md-color-scheme="slate"] .stat-box { background: #2a2a2a; }
  `;
  shadow.appendChild(style);

  const container = document.createElement('div');
  container.className = 'app-container';
  container.innerHTML = `
    <div class="card"><div id="cardContent"></div></div>
    <div class="btns" id="buttons"><button class="btn-flip" id="flipBtn">👁 查看释义</button></div>
    <div class="btns" id="answerBtns" style="display:none">
      <button class="btn-wrong">😵 不认识</button>
      <button class="btn-right">😎 认识</button>
    </div>

    <div class="settings-toggle" id="settingsToggle">⚙️ 发音设置</div>
    <div class="settings-panel" id="settingsPanel">
      <div class="setting-row">
        <label>朗读人 (需系统支持越南语)</label>
        <select id="voiceSelect"><option value="">加载语音中...</option></select>
      </div>
      <div class="setting-row">
        <label>语速</label>
        <input type="range" id="rateSlider" min="0.5" max="1.5" step="0.1" value="0.9">
        <div class="slider-val" id="rateVal">0.9x</div>
      </div>
      <div class="setting-row">
        <label>音调 (高低)</label>
        <input type="range" id="pitchSlider" min="0.5" max="1.5" step="0.1" value="1">
        <div class="slider-val" id="pitchVal">1.0x</div>
      </div>
    </div>

    <div class="footer">
      <button class="action-btn" id="resetBtn">重置进度</button>
      <div class="status" id="status"></div>
      <button class="action-btn stats-btn-color" id="statsBtn">📊 今日统计</button>
      <button class="action-btn" id="updateBtn">更新词库</button>
    </div>

    <!-- 统计弹窗 -->
    <div class="stats-overlay" id="statsOverlay">
      <div class="stats-modal">
        <div class="stats-title">📊 今日学习统计</div>
        <div class="stats-grid">
          <div class="stat-box">
            <div class="stat-label">认识</div>
            <div class="stat-num green" id="statCorrect">0</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">不认识</div>
            <div class="stat-num red" id="statWrong">0</div>
          </div>
        </div>
        <div class="stat-row">今日已学：<strong id="statTotal">0</strong> 词</div>
        <div class="stat-row">认识率：<strong id="statRate">0%</strong></div>
        <button class="stats-close" id="statsClose">关闭</button>
      </div>
    </div>
  `;
  shadow.appendChild(container);

  const $cardContent = shadow.getElementById('cardContent');
  const $flipBtn = shadow.getElementById('flipBtn');
  const $answerBtns = shadow.getElementById('answerBtns');
  const $status = shadow.getElementById('status');
  const $resetBtn = shadow.getElementById('resetBtn');
  const $updateBtn = shadow.getElementById('updateBtn');
  const $statsBtn = shadow.getElementById('statsBtn');
  const $statsOverlay = shadow.getElementById('statsOverlay');
  const $statsClose = shadow.getElementById('statsClose');

  // 设置面板元素
  const $settingsToggle = shadow.getElementById('settingsToggle');
  const $settingsPanel = shadow.getElementById('settingsPanel');
  const $voiceSelect = shadow.getElementById('voiceSelect');
  const $rateSlider = shadow.getElementById('rateSlider');
  const $rateVal = shadow.getElementById('rateVal');
  const $pitchSlider = shadow.getElementById('pitchSlider');
  const $pitchVal = shadow.getElementById('pitchVal');

  // ---------- 设置面板逻辑 ----------
  let selectedVoiceURI = localStorage.getItem('vn_tts_voice') || "";
  let ttsRate = parseFloat(localStorage.getItem('vn_tts_rate')) || 0.9;
  let ttsPitch = parseFloat(localStorage.getItem('vn_tts_pitch')) || 1.0;

  $rateSlider.value = ttsRate;
  $rateVal.textContent = ttsRate.toFixed(1) + "x";
  $pitchSlider.value = ttsPitch;
  $pitchVal.textContent = ttsPitch.toFixed(1) + "x";

  $settingsToggle.addEventListener('click', () => { $settingsPanel.classList.toggle('show'); });
  $rateSlider.addEventListener('input', (e) => { ttsRate = parseFloat(e.target.value); $rateVal.textContent = ttsRate.toFixed(1) + "x"; localStorage.setItem('vn_tts_rate', ttsRate); });
  $pitchSlider.addEventListener('input', (e) => { ttsPitch = parseFloat(e.target.value); $pitchVal.textContent = ttsPitch.toFixed(1) + "x"; localStorage.setItem('vn_tts_pitch', ttsPitch); });

  function populateVoices() {
    if (!('speechSynthesis' in window)) return;
    const voices = window.speechSynthesis.getVoices();
    $voiceSelect.innerHTML = '';
    const viVoices = voices.filter(v => v.lang.toLowerCase().includes('vi'));
    if (viVoices.length === 0) {
      $voiceSelect.innerHTML = '<option value="">系统未安装越南语语音包</option>'; return;
    }
    viVoices.forEach(v => {
      const opt = document.createElement('option');
      opt.value = v.voiceURI; opt.textContent = `${v.name} (${v.lang})`;
      if (v.voiceURI === selectedVoiceURI) opt.selected = true;
      $voiceSelect.appendChild(opt);
    });
    if (!selectedVoiceURI) { selectedVoiceURI = viVoices[0].voiceURI; $voiceSelect.value = selectedVoiceURI; localStorage.setItem('vn_tts_voice', selectedVoiceURI); }
  }
  if ('speechSynthesis' in window) { populateVoices(); window.speechSynthesis.onvoiceschanged = populateVoices; }
  $voiceSelect.addEventListener('change', (e) => { selectedVoiceURI = e.target.value; localStorage.setItem('vn_tts_voice', selectedVoiceURI); });

  // ---------- 数据层 ----------
  const STORAGE_KEY = "vn_vocab_v1";

  function todayStr() { const d = new Date(); return d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0") + "-" + String(d.getDate()).padStart(2,"0"); }
  function addDays(n) { const d = new Date(); d.setDate(d.getDate() + n); return d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0") + "-" + String(d.getDate()).padStart(2,"0"); }
  function saveWords(words) { localStorage.setItem(STORAGE_KEY, JSON.stringify(words)); }

  function resetTodayStats(words) {
    const today = todayStr();
    const lastDate = localStorage.getItem('vn_last_date');
    if (lastDate !== today) {
      words.forEach(w => { w.today_correct = 0; w.today_wrong = 0; });
      saveWords(words);
      localStorage.setItem('vn_last_date', today);
    }
    return words;
  }
  
  function getDueWords(words) {
    const today = todayStr();
    const due = words.filter(w => w.next_review <= today);
    for (let i = due.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [due[i], due[j]] = [due[j], due[i]];
    }
    return due;
  }
  
  const INTERVALS = { 0: 1, 1: 2, 2: 4, 3: 8, 4: 16, 5: 30 };
  function updateWord(w, correct) {
    if (!w.today_correct) w.today_correct = 0;
    if (!w.today_wrong) w.today_wrong = 0;

    if (correct) {
      w.today_correct++;
      w.level = Math.min(w.level + 1, 5);
    } else {
      w.today_wrong++;
      w.level = 0;
      w.wrong_count = (w.wrong_count || 0) + 1;
    }
    w.next_review = addDays(INTERVALS[w.level]);
  }

  async function fetchVocabFromJSON() {
    const response = await fetch('../words.json?t=' + new Date().getTime(), { cache: 'no-store' });
    if (!response.ok) throw new Error("网络请求失败");
    const jsonData = await response.json();

    return jsonData.map(item => {
      const originalWord = item.word || "";
      const match = originalWord.match(/[\u4e00-\u9fa5]+/g);
      let pos = "";
      let pureWord = originalWord;
      if (match) {
        pos = match.join("");
        pureWord = originalWord.replace(/[\u4e00-\u9fa5]+/g, "").trim();
      }
      return { ...item, word: pureWord, pos: pos, level: 0, next_review: todayStr(), wrong_count: 0, today_correct: 0, today_wrong: 0 };
    });
  }

  async function loadWords() {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      let data = JSON.parse(raw);
      return resetTodayStats(data);
    }
    try {
      const initializedWords = await fetchVocabFromJSON();
      saveWords(initializedWords);
      localStorage.setItem('vn_last_date', todayStr());
      return initializedWords;
    } catch (error) {
      console.error("读取词库失败:", error);
      return [{ word: "lỗi", meaning: "读取文件出错", level: 0, next_review: todayStr(), wrong_count: 0, today_correct: 0, today_wrong: 0 }];
    }
  }

  // ---------- 发音功能 ----------
  function speak(text) {
    if (!('speechSynthesis' in window)) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = 'vi-VN';
    utterance.rate = ttsRate;
    utterance.pitch = ttsPitch;
    if (selectedVoiceURI) {
      const voices = window.speechSynthesis.getVoices();
      const selectedVoice = voices.find(v => v.voiceURI === selectedVoiceURI);
      if (selectedVoice) utterance.voice = selectedVoice;
    }
    window.speechSynthesis.speak(utterance);
  }

  function bindSpeakBtn(elementId, textToSpeak) {
    const btn = shadow.getElementById(elementId);
    if (btn) {
      btn.addEventListener('click', (e) => {
        e.stopPropagation();
        speak(textToSpeak);
      });
    }
  }

  // ---------- 状态与交互 ----------
  let words = [];
  let queue = [];
  let current = null;
  let flipped = false;

  function nextCard() {
    if (queue.length === 0) {
      $cardContent.innerHTML = '<div class="done">今天的单词复习完啦！🎉</div>';
      $flipBtn.style.display = "none";
      $answerBtns.style.display = "none";
      $status.textContent = `共 ${words.length} 个单词`;
      return;
    }

    current = queue.shift();
    flipped = false;

    $cardContent.innerHTML = `
      <div style="display: flex; flex-direction: column; align-items: center; justify-content: center; width: 100%;">
        <div class="word-container">
          <div class="word">${current.word}</div>
          <button class="speak-btn" id="btn-speak-word" title="朗读发音">🔊</button>
        </div>
        ${current.pos ? `<div class="pos-tag">${current.pos}</div>` : ''}
      </div>
    `;
    bindSpeakBtn('btn-speak-word', current.word);

    $flipBtn.textContent = "👁 查看释义";
    $flipBtn.style.display = "";
    $answerBtns.style.display = "none";
    $status.textContent = `剩余 ${queue.length}`;
  }

  $flipBtn.addEventListener('click', () => {
    if (flipped || !current) return;

    let examplesHTML = '';
    let exampleCount = 0;
    let i = 1;
    while (current[`example${i}`]) {
      exampleCount++;
      const viText = current[`example${i}`];
      const zhText = current[`example${i}_zh`] || '';
      const btnId = `btn-speak-ex-${exampleCount}`;
      examplesHTML += `
        <div class="example-item">
          <div class="example-vi"><span>${viText}</span><button class="speak-btn small" id="${btnId}">🔊</button></div>
          ${zhText ? `<div class="example-zh">${zhText}</div>` : ''}
        </div>`;
      i++;
    }
    if (exampleCount === 0 && current['example']) {
      exampleCount++;
      const viText = current['example'];
      const zhText = current['example_zh'] || '';
      const btnId = `btn-speak-ex-${exampleCount}`;
      examplesHTML += `
        <div class="example-item">
          <div class="example-vi"><span>${viText}</span><button class="speak-btn small" id="${btnId}">🔊</button></div>
          ${zhText ? `<div class="example-zh">${zhText}</div>` : ''}
        </div>`;
    }
    const showExamples = examplesHTML ? `<div class="examples-container">${examplesHTML}</div>` : '';

    $cardContent.innerHTML = `
      <div style="display: flex; flex-direction: column; align-items: center; width: 100%;">
        <div style="display: flex; align-items: center; gap: 12px;">
          <div class="word">${current.word}</div>
          <button class="speak-btn" id="btn-speak-word">🔊</button>
          ${current.pos ? `<span class="pos-tag" style="margin-top:0;">${current.pos}</span>` : ''}
        </div>
        <div class="meaning">${current.meaning}</div>
        ${showExamples}
      </div>
    `;

    bindSpeakBtn('btn-speak-word', current.word);
    for (let j = 1; j <= exampleCount; j++) {
      let viTextToSpeak = "";
      if (current[`example${j}`]) viTextToSpeak = current[`example${j}`];
      else if (current['example'] && j === 1) viTextToSpeak = current['example'];
      if (viTextToSpeak) bindSpeakBtn(`btn-speak-ex-${j}`, viTextToSpeak);
    }

    flipped = true;
    $flipBtn.style.display = "none";
    $answerBtns.style.display = "flex";
  });

  $answerBtns.children[0].addEventListener('click', () => {
    if (!current) return;
    updateWord(current, false);
    saveWords(words);
    nextCard();
  });

  $answerBtns.children[1].addEventListener('click', () => {
    if (!current) return;
    updateWord(current, true);
    saveWords(words);
    nextCard();
  });

  // ---------- 统计功能 ----------
  $statsBtn.addEventListener('click', () => {
    let totalCorrect = 0;
    let totalWrong = 0;

    words.forEach(w => {
      totalCorrect += (w.today_correct || 0);
      totalWrong += (w.today_wrong || 0);
    });

    const totalStudied = totalCorrect + totalWrong;
    const rate = totalStudied === 0 ? 0 : Math.round((totalCorrect / totalStudied) * 100);

    shadow.getElementById('statCorrect').textContent = totalCorrect;
    shadow.getElementById('statWrong').textContent = totalWrong;
    shadow.getElementById('statTotal').textContent = totalStudied;
    shadow.getElementById('statRate').textContent = rate + '%';

    $statsOverlay.classList.add('show');
  });

  $statsClose.addEventListener('click', () => {
    $statsOverlay.classList.remove('show');
  });
  
  $statsOverlay.addEventListener('click', (e) => {
    if (e.target === $statsOverlay) $statsOverlay.classList.remove('show');
  });

  // ---------- 其他操作 ----------
  $resetBtn.addEventListener('click', () => {
    if (confirm("确定要重置当前词库的学习进度吗？")) {
      words.forEach(w => { w.level = 0; w.wrong_count = 0; w.next_review = todayStr(); w.today_correct = 0; w.today_wrong = 0; });
      saveWords(words);
      queue = getDueWords(words);
      nextCard();
    }
  });

  $updateBtn.addEventListener('click', async () => {
    if (confirm("更新词库将丢失所有现有的学习进度！\n确认要从文件重新加载吗？")) {
      $cardContent.innerHTML = '<div class="word">正在拉取新词库...</div>';
      $flipBtn.style.display = "none";
      $answerBtns.style.display = "none";
      try {
        const newWords = await fetchVocabFromJSON();
        saveWords(newWords);
        words = newWords;
        queue = getDueWords(words);
        nextCard();
        alert(`更新成功！共加载了 ${words.length} 个单词。`);
      } catch (error) {
        alert("更新失败，请检查网络或 words.json 文件是否存在。\n" + error.message);
        queue = getDueWords(words);
        nextCard();
      }
    }
  });

  (async function initApp() {
    $cardContent.innerHTML = '<div class="word">正在加载词库...</div>';
    $flipBtn.style.display = "none";

    words = await loadWords();
    queue = getDueWords(words);

    $flipBtn.style.display = "";
    nextCard();
  })();

})();
</script>
