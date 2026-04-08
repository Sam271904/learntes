# 答题系统实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个纯前端答题系统，单HTML文件，可从URL加载题库，支持答题、错题本、进度保存

**Architecture:** 单一 `index.html` 文件，内联CSS和JS，无外部依赖。模块化JS分为：题库加载器、答题引擎、进度管理、错题本

**Tech Stack:** 原生 HTML/CSS/JavaScript, localStorage, Fetch API

---

## 文件结构

```
E:\claude code\learntest\
├── index.html          ← 全部代码（HTML + CSS + JS）
├── docs/
│   └── superpowers/
│       ├── specs/2026-04-08-quiz-system-design.md
│       └── plans/2026-04-08-quiz-system-plan.md
```

---

## 验收测试标准

1. ✅ 输入URL后点击加载，系统获取JSON并显示题目
2. ✅ 题目随机排列，不重复
3. ✅ 选择答案后点击确认，显示对错和解析
4. ✅ 答错自动记录到错题本
5. ✅ 刷新页面进度保留（localStorage）
6. ✅ 最后一题点击"交卷"显示结算
7. ✅ 可进入错题本单独复习

---

## Task 1: HTML基础结构

**目标:** 创建index.html，包含所有必要的HTML元素

**Files:**
- Create: `index.html` - 基础HTML骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>答题系统</title>
</head>
<body>
  <div id="app">
    <!-- 配置区 -->
    <div id="config-panel">
      <input type="text" id="url-input" placeholder="输入题库URL">
      <button id="load-btn">加载题目</button>
    </div>

    <!-- 答题区 -->
    <div id="quiz-panel" class="hidden">
      <div id="status-bar">
        <span id="progress">第 1/10 题</span>
        <span id="accuracy">正确率: 0%</span>
        <span id="timer">用时: 0:00</span>
      </div>
      <div id="question-area">
        <p id="question-text"></p>
        <div id="options"></div>
      </div>
      <div id="action-bar">
        <button id="prev-btn">上一题</button>
        <button id="next-btn">下一题</button>
        <button id="submit-btn" class="hidden">交卷</button>
      </div>
      <div id="feedback" class="hidden"></div>
    </div>

    <!-- 结算区 -->
    <div id="result-panel" class="hidden">
      <h2>答题完成！</h2>
      <p id="final-score"></p>
      <p id="final-time"></p>
      <div id="wrong-list"></div>
      <button id="review-btn">复习错题</button>
      <button id="restart-btn">重新开始</button>
    </div>

    <!-- 错题本 -->
    <div id="wrong-panel" class="hidden">
      <h2>错题本</h2>
      <div id="wrong-questions"></div>
      <button id="back-btn">返回</button>
    </div>
  </div>
</body>
</html>
```

- [ ] **Step 1: 创建基础HTML文件**

- [ ] **Step 2: 验证HTML结构正确**

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: add HTML skeleton for quiz system"
```

---

## Task 2: CSS样式

**目标:** 添加CSS样式，使界面美观

**Files:**
- Modify: `index.html` - 添加 `<style>` 块

- [ ] **Step 1: 添加CSS样式**

```css
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: system-ui, sans-serif; max-width: 600px; margin: 40px auto; padding: 20px; background: #f5f5f5; }
  .hidden { display: none !important; }
  #config-panel { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
  #url-input { width: 70%; padding: 10px; border: 1px solid #ddd; border-radius: 4px; }
  #load-btn { padding: 10px 20px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer; }
  #quiz-panel, #result-panel, #wrong-panel { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-top: 20px; }
  #status-bar { display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid #eee; margin-bottom: 20px; }
  #question-text { font-size: 18px; margin-bottom: 20px; }
  .option { display: block; width: 100%; padding: 12px; margin: 8px 0; border: 2px solid #eee; border-radius: 6px; cursor: pointer; background: white; text-align: left; font-size: 16px; }
  .option:hover { border-color: #4CAF50; }
  .option.selected { border-color: #4CAF50; background: #e8f5e9; }
  .option.correct { border-color: #4CAF50; background: #c8e6c9; }
  .option.wrong { border-color: #f44336; background: #ffcdd2; }
  #action-bar { display: flex; gap: 10px; margin-top: 20px; }
  #prev-btn, #next-btn, #submit-btn, #review-btn, #restart-btn, #back-btn { flex: 1; padding: 12px; border: none; border-radius: 6px; cursor: pointer; font-size: 16px; }
  #prev-btn, #next-btn, #back-btn { background: #e0e0e0; color: #333; }
  #submit-btn, #review-btn { background: #4CAF50; color: white; }
  #restart-btn { background: #2196F3; color: white; }
  #feedback { margin-top: 15px; padding: 15px; border-radius: 6px; }
  #feedback.correct { background: #c8e6c9; color: #2e7d32; }
  #feedback.wrong { background: #ffcdd2; color: #c62828; }
  .wrong-item { padding: 10px; border-bottom: 1px solid #eee; cursor: pointer; }
  .wrong-item:hover { background: #f5f5f5; }
  #error-msg { color: #f44336; margin-top: 10px; }
</style>
```

- [ ] **Step 2: 验证样式正常应用**

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: add CSS styles"
```

---

## Task 3: JavaScript - 题库加载器

**目标:** 实现从URL加载JSON题库的逻辑

**Files:**
- Modify: `index.html` - 添加 JS 模块

- [ ] **Step 1: 编写题库加载器测试（内联验证）**

在浏览器控制台测试:
```javascript
// 预期行为：
// 1. 输入URL后点击加载，显示loading状态
// 2. 成功：切换到答题面板，显示第一题
// 3. 失败：显示错误信息
```

- [ ] **Step 2: 实现题库加载器**

```javascript
// State
let quizData = null;
let questions = [];
let currentIndex = 0;
let userAnswers = [];
let score = 0;
let startTime = null;

// DOM elements
const configPanel = document.getElementById('config-panel');
const quizPanel = document.getElementById('quiz-panel');
const resultPanel = document.getElementById('result-panel');
const wrongPanel = document.getElementById('wrong-panel');
const urlInput = document.getElementById('url-input');
const loadBtn = document.getElementById('load-btn');
const errorMsg = document.getElementById('error-msg') || createErrorMsg();

function createErrorMsg() {
  const el = document.createElement('p');
  el.id = 'error-msg';
  configPanel.appendChild(el);
  return el;
}

async function loadQuiz(url) {
  errorMsg.textContent = '';
  loadBtn.textContent = '加载中...';
  loadBtn.disabled = true;
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error('网络请求失败');
    const data = await response.json();
    if (!data.questions || !Array.isArray(data.questions)) {
      throw new Error('题库格式错误：缺少questions数组');
    }
    quizData = data;
    questions = shuffleArray([...data.questions]);
    currentIndex = 0;
    userAnswers = new Array(questions.length).fill(null);
    score = 0;
    startTime = Date.now();
    saveProgress();
    showQuizPanel();
  } catch (err) {
    errorMsg.textContent = '加载失败: ' + err.message;
  } finally {
    loadBtn.textContent = '加载题目';
    loadBtn.disabled = false;
  }
}

function shuffleArray(arr) {
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}

function showQuizPanel() {
  configPanel.classList.add('hidden');
  quizPanel.classList.remove('hidden');
  resultPanel.classList.add('hidden');
  wrongPanel.classList.add('hidden');
  renderQuestion();
}
```

- [ ] **Step 3: 在浏览器中测试加载功能**

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: implement quiz loader from URL"
```

---

## Task 4: JavaScript - 答题引擎

**目标:** 实现题目展示、答案选择、答案判断

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 实现renderQuestion函数**

```javascript
const questionText = document.getElementById('question-text');
const optionsContainer = document.getElementById('options');
const prevBtn = document.getElementById('prev-btn');
const nextBtn = document.getElementById('next-btn');
const submitBtn = document.getElementById('submit-btn');
const feedback = document.getElementById('feedback');

function renderQuestion() {
  const q = questions[currentIndex];
  document.getElementById('progress').textContent = `第 ${currentIndex + 1}/${questions.length} 题`;
  document.getElementById('accuracy').textContent = `正确率: ${calculateAccuracy()}%`;
  questionText.textContent = q.question;
  optionsContainer.innerHTML = '';
  feedback.classList.add('hidden');
  feedback.className = 'hidden';

  q.options.forEach((opt, idx) => {
    const btn = document.createElement('button');
    btn.className = 'option';
    btn.textContent = `${String.fromCharCode(65 + idx)}. ${opt}`;
    btn.onclick = () => selectOption(idx);
    optionsContainer.appendChild(btn);
  });

  // Restore previous answer if any
  if (userAnswers[currentIndex] !== null) {
    const btns = optionsContainer.querySelectorAll('.option');
    btns[userAnswers[currentIndex]].classList.add('selected');
    showFeedback(false);
  }

  prevBtn.disabled = currentIndex === 0;
  nextBtn.textContent = currentIndex === questions.length - 1 ? '交卷' : '下一题';
  nextBtn.classList.toggle('hidden', currentIndex === questions.length - 1);
  submitBtn.classList.toggle('hidden', currentIndex !== questions.length - 1);
}

function selectOption(idx) {
  userAnswers[currentIndex] = idx;
  const btns = optionsContainer.querySelectorAll('.option');
  btns.forEach((b, i) => {
    b.classList.remove('selected');
    if (i === idx) b.classList.add('selected');
  });
}

function calculateAccuracy() {
  const answered = userAnswers.filter(a => a !== null).length;
  if (answered === 0) return 0;
  const correct = userAnswers.filter((a, i) => a === questions[i].answer).length;
  return Math.round(correct / answered * 100);
}
```

- [ ] **Step 2: 实现答案提交和反馈**

```javascript
function submitAnswer() {
  if (userAnswers[currentIndex] === null) {
    alert('请选择答案');
    return;
  }
  showFeedback(true);
  saveProgress();
}

function showFeedback(show) {
  const q = questions[currentIndex];
  const userAns = userAnswers[currentIndex];
  const isCorrect = userAns === q.answer;

  feedback.classList.remove('hidden', 'correct', 'wrong');
  feedback.classList.add(isCorrect ? 'correct' : 'wrong');

  if (isCorrect) {
    score++;
    feedback.innerHTML = `<strong>回答正确！</strong>`;
  } else {
    addToWrongBook(q, userAns);
    feedback.innerHTML = `
      <strong>回答错误！</strong><br>
      正确答案是: ${String.fromCharCode(65 + q.answer)}. ${q.options[q.answer]}<br>
      <em>${q.explanation || ''}</em>
    `;
  }

  // Highlight options
  const btns = optionsContainer.querySelectorAll('.option');
  btns.forEach((b, i) => {
    b.classList.remove('correct', 'wrong');
    if (i === q.answer) b.classList.add('correct');
    else if (i === userAns && !isCorrect) b.classList.add('wrong');
    b.disabled = true;
  });
}

nextBtn.onclick = () => {
  if (currentIndex < questions.length - 1) {
    currentIndex++;
    renderQuestion();
  } else {
    submitQuiz();
  }
};

submitBtn.onclick = submitAnswer;
```

- [ ] **Step 3: 测试答题流程**

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: implement quiz engine with answer submission"
```

---

## Task 5: JavaScript - 错题本

**目标:** 实现错题记录和复习功能

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 实现错题本管理**

```javascript
const WRONG_BOOK_KEY = 'quiz_wrong';

function getWrongBook() {
  try {
    return JSON.parse(localStorage.getItem(WRONG_BOOK_KEY)) || [];
  } catch {
    return [];
  }
}

function addToWrongBook(question, wrongAnswer) {
  const wrong = getWrongBook();
  // Avoid duplicates
  if (!wrong.find(w => w.id === question.id)) {
    wrong.push({
      id: question.id,
      question: question.question,
      options: question.options,
      answer: question.answer,
      wrongAnswer: wrongAnswer,
      explanation: question.explanation
    });
    localStorage.setItem(WRONG_BOOK_KEY, JSON.stringify(wrong));
  }
}

function showWrongBook() {
  quizPanel.classList.add('hidden');
  wrongPanel.classList.remove('hidden');
  const container = document.getElementById('wrong-questions');
  const wrong = getWrongBook();

  if (wrong.length === 0) {
    container.innerHTML = '<p>暂无错题，太棒了！</p>';
    return;
  }

  container.innerHTML = '';
  wrong.forEach((q, idx) => {
    const div = document.createElement('div');
    div.className = 'wrong-item';
    div.innerHTML = `
      <p><strong>${idx + 1}. ${q.question}</strong></p>
      <p>你的答案: ${String.fromCharCode(65 + q.wrongAnswer)}. ${q.options[q.wrongAnswer]}</p>
      <p>正确答案: ${String.fromCharCode(65 + q.answer)}. ${q.options[q.answer]}</p>
      <p><em>${q.explanation || ''}</em></p>
    `;
    container.appendChild(div);
  });
}
```

- [ ] **Step 2: 绑定错题本按钮**

- [ ] **Step 3: 测试错题本功能**

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: implement wrong answer notebook"
```

---

## Task 6: JavaScript - 进度保存与结算

**目标:** 实现localStorage进度保存和交卷结算

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 实现进度保存/恢复**

```javascript
const PROGRESS_KEY = 'quiz_progress';

function saveProgress() {
  const data = {
    url: urlInput.value,
    currentIndex,
    userAnswers,
    score,
    startTime
  };
  localStorage.setItem(PROGRESS_KEY, JSON.stringify(data));
}

function loadProgress() {
  try {
    const data = JSON.parse(localStorage.getItem(PROGRESS_KEY));
    if (data && data.url) {
      urlInput.value = data.url;
      // Auto-load on page refresh if data exists
      return data;
    }
  } catch {}
  return null;
}

function restoreSession(data) {
  // Fetch and restore
  loadQuiz(data.url).then(() => {
    currentIndex = data.currentIndex;
    userAnswers = data.userAnswers;
    score = data.score;
    startTime = data.startTime;
    showQuizPanel();
  });
}
```

- [ ] **Step 2: 实现交卷结算**

```javascript
function submitQuiz() {
  quizPanel.classList.add('hidden');
  resultPanel.classList.remove('hidden');

  const elapsed = Math.floor((Date.now() - startTime) / 1000);
  const mins = Math.floor(elapsed / 60);
  const secs = elapsed % 60;

  document.getElementById('final-score').textContent =
    `正确率: ${score}/${questions.length} (${calculateAccuracy()}%)`;
  document.getElementById('final-time').textContent =
    `用时: ${mins}:${secs.toString().padStart(2, '0')}`;

  // Show wrong answers
  const wrongList = document.getElementById('wrong-list');
  const wrong = getWrongBook();
  if (wrong.length > 0) {
    wrongList.innerHTML = `<h3>错题 (${wrong.length}道):</h3>` + wrong.map(w =>
      `<p>• ${w.question} <span style="color:#f44336">✗</span></p>`
    ).join('');
  } else {
    wrongList.innerHTML = '<p>太棒了！全部答对！</p>';
  }

  // Clear progress after quiz completion
  localStorage.removeItem(PROGRESS_KEY);
}
```

- [ ] **Step 3: 绑定结算页面按钮**

```javascript
document.getElementById('review-btn').onclick = showWrongBook;
document.getElementById('restart-btn').onclick = () => location.reload();
document.getElementById('back-btn').onclick = () => {
  wrongPanel.classList.add('hidden');
  resultPanel.classList.remove('hidden');
};

// On page load
loadBtn.onclick = () => loadQuiz(urlInput.value);

// Check for saved session
const saved = loadProgress();
if (saved) {
  // Optionally auto-restore or just show "resume" option
}
```

- [ ] **Step 4: 测试完整流程**

- [ ] **Step 5: Commit**
```bash
git add index.html
git commit -m "feat: implement progress persistence and quiz completion"
```

---

## Task 7: 计时器

**目标:** 添加计时器功能

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 添加计时器逻辑**

```javascript
let timerInterval = null;

function startTimer() {
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime) / 1000);
    const mins = Math.floor(elapsed / 60);
    const secs = elapsed % 60;
    document.getElementById('timer').textContent =
      `用时: ${mins}:${secs.toString().padStart(2, '0')}`;
  }, 1000);
}

function stopTimer() {
  if (timerInterval) {
    clearInterval(timerInterval);
    timerInterval = null;
  }
}

// Update showQuizPanel to start timer
function showQuizPanel() {
  // ... existing code ...
  startTimer();
}

// Update submitQuiz to stop timer
function submitQuiz() {
  stopTimer();
  // ... existing code ...
}
```

- [ ] **Step 2: 测试计时器**

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: add timer functionality"
```

---

## Task 8: 整合测试与验证

**目标:** 完整测试所有功能

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 创建测试题库JSON文件用于本地测试**

```json
{
  "title": "测试题库",
  "questions": [
    {
      "id": 1,
      "question": "Python中如何定义列表？",
      "options": ["[1, 2, 3]", "{1, 2, 3}", "(1, 2, 3)", "{'a': 1}"],
      "answer": 0,
      "explanation": "Python列表使用方括号[]定义"
    },
    {
      "id": 2,
      "question": "JavaScript中let和var的区别是什么？",
      "options": ["let是块级作用域", "var是块级作用域", "没有区别", "let不能用于函数内部"],
      "answer": 0,
      "explanation": "let是块级作用域，var是函数级作用域"
    }
  ]
}
```

- [ ] **Step 2: 启动本地服务器测试**

```bash
# 方法1: Python
python -m http.server 8080

# 方法2: Node.js
npx serve .
```

- [ ] **Step 3: 验证所有功能**
1. 输入题库URL加载题目
2. 答题并验证对错反馈
3. 检查错题是否正确记录
4. 刷新页面验证进度恢复
5. 交卷验证结算页面
6. 进入错题本验证复习功能

- [ ] **Step 4: 最终Commit**
```bash
git add index.html
git commit -m "feat: complete quiz system - all features implemented"
```

---

## 执行选项

**1. Subagent-Driven (推荐)** - 每个Task由独立subagent执行，快速迭代

**2. Inline Execution** - 当前session内批量执行

选择哪个方式？
