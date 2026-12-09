---
title: 高频词汇
description: 单词
icon: simple/v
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

    .footer { width: 100%; margin-top: 12px; display: flex; justify-content: space-between; align-items: center; font-size: 13px; color: var(--md-default-fg-color--light, #718096); gap: 8px; }
    .status { flex: 1; text-align: center; }
    .action-btn { 
      background: transparent; border: 1px solid var(--md-default-fg-color--lightest, #e0e0e0); 
      color: var(--md-default-fg-color--light, #718096); font-size: 12px; 
      padding: 4px 10px; border-radius: 4px; cursor: pointer; 
      flex: none; font-weight: normal; transition: all 0.2s;
    }
    .action-btn:hover { background: var(--md-default-fg-color--lightest, #e2e8f0); color: var(--md-default-fg-color, #1a202c); }
    
    [data-md-color-scheme="slate"] .card { background: var(--md-default-bg-color, #1e1e1e); border-color: var(--md-default-fg-color--lightest, #333); }
    [data-md-color-scheme="slate"] .speak-btn { background: #333; }
    [data-md-color-scheme="slate"] .speak-btn:hover { background: #444; }
    [data-md-color-scheme="slate"] .btns button { background: #333; color: #eee; }
    [data-md-color-scheme="slate"] .action-btn { border-color: #444; color: #aaa; }
    [data-md-color-scheme="slate"] .action-btn:hover { background: #333; color: #fff; }
    [data-md-color-scheme="slate"] .examples-container { border-color: #333; }
    [data-md-color-scheme="slate"] .example-item { background: #2a2a2a; border-color: #444; }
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
    <div class="footer">
      <button class="action-btn" id="resetBtn">重置进度</button>
      <div class="status" id="status"></div>
      <button class="action-btn" id="updateBtn">更新词库</button>
    </div>
  `;
  shadow.appendChild(container);

  const $cardContent = shadow.getElementById('cardContent');
  const $flipBtn = shadow.getElementById('flipBtn');
  const $answerBtns = shadow.getElementById('answerBtns');
  const $status = shadow.getElementById('status');
  const $resetBtn = shadow.getElementById('resetBtn');
  const $updateBtn = shadow.getElementById('updateBtn');

  // ---------- 数据层 ----------
  const STORAGE_KEY = "vn_vocab_v1";

  function todayStr() { const d = new Date(); return d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0") + "-" + String(d.getDate()).padStart(2,"0"); }
  function addDays(n) { const d = new Date(); d.setDate(d.getDate() + n); return d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0") + "-" + String(d.getDate()).padStart(2,"0"); }
  function saveWords(words) { localStorage.setItem(STORAGE_KEY, JSON.stringify(words)); }
  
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
    if (correct) w.level = Math.min(w.level + 1, 5);
    else { w.level = 0; w.wrong_count += 1; }
    w.next_review = addDays(INTERVALS[w.level]);
  }

  // 改为 fetch 异步请求，强制不走缓存
  async function fetchVocabFromJSON() {
    const response = await fetch('../words.json?t=' + new Date().getTime(), { cache: 'no-store' });
    if (!response.ok) throw new Error("网络请求失败");
    const jsonData = await response.json();
    
    return jsonData.map(w => ({
      ...w, 
      level: 0, 
      next_review: todayStr(), 
      wrong_count: 0 
    }));
  }

  async function loadWords() {
    const raw = localStorage.getItem(STORAGE_KEY);
    // 优先读取本地进度
    if (raw) return JSON.parse(raw); 

    // 本地无进度则去拉取 JSON
    try {
      const initializedWords = await fetchVocabFromJSON();
      saveWords(initializedWords);
      return initializedWords;
    } catch (error) {
      console.error("读取词库失败:", error);
      return [
        { word: "lỗi", meaning: "读取文件出错", example: "Vui lòng kiểm tra file words.json.", example_zh: "请检查 words.json 是否存在。", level: 0, next_review: todayStr(), wrong_count: 0 }
      ];
    }
  }

  // ---------- 发音功能 ----------
  function speak(text) {
    if (!('speechSynthesis' in window)) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = 'vi-VN';
    utterance.rate = 0.9;
    utterance.pitch = 1;
    const voices = window.speechSynthesis.getVoices();
    const viVoice = voices.find(v => v.lang.includes('vi') || v.lang.includes('VI'));
    if (viVoice) utterance.voice = viVoice;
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
      <div class="word-container">
        <div class="word">${current.word}</div>
        <button class="speak-btn" id="btn-speak-word" title="朗读发音">🔊</button>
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

    // 1. 提取多例句 (example1, example2...)
    let i = 1;
    while (current[`example${i}`]) {
      exampleCount++;
      const viText = current[`example${i}`];
      const zhText = current[`example${i}_zh`] || '';
      const btnId = `btn-speak-ex-${exampleCount}`;
      
      examplesHTML += `
        <div class="example-item">
          <div class="example-vi">
            <span>${viText}</span>
            <button class="speak-btn small" id="${btnId}" title="朗读例句">🔊</button>
          </div>
          ${zhText ? `<div class="example-zh">${zhText}</div>` : ''}
        </div>
      `;
      i++;
    }

    // 2. 提取单例句 (example) - 前提是前面没有提取到多例句
    if (exampleCount === 0 && current['example']) {
      exampleCount++;
      const viText = current['example'];
      const zhText = current['example_zh'] || '';
      const btnId = `btn-speak-ex-${exampleCount}`;
      
      examplesHTML += `
        <div class="example-item">
          <div class="example-vi">
            <span>${viText}</span>
            <button class="speak-btn small" id="${btnId}" title="朗读例句">🔊</button>
          </div>
          ${zhText ? `<div class="example-zh">${zhText}</div>` : ''}
        </div>
      `;
    }

    const showExamples = examplesHTML ? `<div class="examples-container">${examplesHTML}</div>` : '';

    $cardContent.innerHTML = `
      <div style="display: flex; flex-direction: column; align-items: center; width: 100%;">
        <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 4px;">
          <div class="word">${current.word}</div>
          <button class="speak-btn" id="btn-speak-word" title="朗读发音">🔊</button>
        </div>
        <div class="meaning">${current.meaning}</div>
        ${showExamples}
      </div>
    `;

    bindSpeakBtn('btn-speak-word', current.word);
    
    // 绑定例句发音
    for (let j = 1; j <= exampleCount; j++) {
      let viTextToSpeak = "";
      if (current[`example${j}`]) {
        viTextToSpeak = current[`example${j}`];
      } else if (current['example'] && j === 1) {
        viTextToSpeak = current['example'];
      }
      
      if (viTextToSpeak) {
        bindSpeakBtn(`btn-speak-ex-${j}`, viTextToSpeak);
      }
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

  $resetBtn.addEventListener('click', () => {
    if (confirm("确定要重置当前词库的学习进度吗？")) {
      words.forEach(w => { w.level = 0; w.wrong_count = 0; w.next_review = todayStr(); });
      saveWords(words);
      queue = getDueWords(words);
      nextCard();
    }
  });

  // 强制更新词库按钮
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

  // ---------- 初始化执行 ----------
  (async function initApp() {
    $cardContent.innerHTML = '<div class="word">正在加载词库...</div>';
    $flipBtn.style.display = "none";
    
    // 异步等待读取完成
    words = await loadWords();
    queue = getDueWords(words);
    
    $flipBtn.style.display = "";
    nextCard();
  })();

})();
</script>