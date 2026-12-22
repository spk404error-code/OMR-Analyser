[OMR Analyser.html](https://github.com/user-attachments/files/36695598/OMR.Analyser.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Custom OMR & Exam Analyzer (Mock Style)</title>
<style>
  body { font-family: system-ui, sans-serif; max-width: 900px; margin: 20px auto; padding: 0 15px; background: #f4f6f8; color: #222; }
  .card { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 20px; }
  h2 { margin-top: 0; }
  input, select, button { padding: 10px; font-size: 15px; border-radius: 6px; border: 1px solid #ccc; }
  input[type="text"] { width: 100%; max-width: 400px; box-sizing: border-box; }
  button { background: #2563eb; color: white; border: none; cursor: pointer; font-weight: bold; }
  button:hover { opacity: 0.9; }
  button.secondary { background: #64748b; }
  button.save-btn { background: #16a34a; }
  button.review-btn { background: #7e22ce; }
  button.submit-btn { background: #dc2626; }
  button.small-btn { padding: 5px 10px; font-size: 13px; }
  .hidden { display: none; }
  .timer { font-size: 24px; font-weight: bold; color: #dc2626; }
  .exam-top-bar { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
  .mode-group { display: flex; gap: 16px; flex-wrap: wrap; margin-top: 6px; }
  .mode-group label { display: inline-flex; align-items: center; gap: 6px; cursor: pointer; font-weight: 500; }

  /* Optional Custom Title / Motivational Quote Banner */
  .custom-banner {
    background: #eff6ff;
    border-left: 4px solid #2563eb;
    color: #1e3a8a;
    padding: 10px 15px;
    border-radius: 6px;
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 15px;
  }

  /* Live Question Status Counter Bar */
  .live-stats-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    padding: 10px 14px;
    border-radius: 8px;
    margin-bottom: 16px;
    font-size: 13px;
    font-weight: 600;
  }
  .stat-pill { display: inline-flex; align-items: center; gap: 6px; }
  .dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; }
  .dot.green { background: #16a34a; }
  .dot.red { background: #dc2626; }
  .dot.purple { background: #7e22ce; }
  .dot.purple-tick { background: #7e22ce; border: 2px solid #22c55e; width: 8px; height: 8px; }
  
  /* Question Palette Grid & CAT-style Status Colors */
  .q-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(45px, 1fr)); gap: 10px; margin: 15px 0; }
  .q-btn { position: relative; padding: 10px 5px; background: #e2e8f0; color: #1e293b; text-align: center; border-radius: 5px; cursor: pointer; font-weight: bold; border: 2px solid transparent; }
  .q-btn.active { border-color: #0f172a; box-shadow: 0 0 0 2px #93c5fd; }
  
  /* Status Classes */
  .q-btn.unattempted { background: #dc2626; color: white; }
  .q-btn.answered { background: #16a34a; color: white; }
  .q-btn.review { background: #7e22ce; color: white; }
  .q-btn.answered-review { background: #7e22ce; color: white; }
  .q-btn.answered-review::after {
    content: '✓';
    position: absolute;
    bottom: -4px;
    right: -4px;
    background: #22c55e;
    color: white;
    font-size: 10px;
    width: 16px;
    height: 16px;
    line-height: 16px;
    border-radius: 50%;
    border: 1px solid white;
  }

  /* Legend */
  .legend { display: flex; flex-wrap: wrap; gap: 15px; font-size: 13px; margin-top: 15px; padding-top: 12px; border-top: 1px solid #e2e8f0; }
  .legend-item { display: flex; align-items: center; gap: 6px; }
  .legend-box { width: 18px; height: 18px; border-radius: 4px; position: relative; display: inline-block; }
  .legend-box.not-visited { background: #e2e8f0; border: 1px solid #cbd5e1; }
  .legend-box.unattempted { background: #dc2626; }
  .legend-box.answered { background: #16a34a; }
  .legend-box.review { background: #7e22ce; }
  .legend-box.answered-review { background: #7e22ce; }
  .legend-box.answered-review::after {
    content: '✓';
    position: absolute;
    bottom: -3px;
    right: -3px;
    background: #22c55e;
    color: white;
    font-size: 9px;
    width: 12px;
    height: 12px;
    line-height: 12px;
    text-align: center;
    border-radius: 50%;
  }

  /* Vertical Layout for MCQ Options */
  .options { display: flex; flex-direction: column; gap: 10px; margin: 20px 0; max-width: 280px; }
  .opt-btn { width: 100%; padding: 13px 18px; font-size: 17px; background: #f1f5f9; color: #0f172a; border: 2px solid #cbd5e1; text-align: left; }
  .opt-btn.selected { background: #2563eb; color: white; border-color: #1d4ed8; }
  .opt-btn.clear-btn { text-align: center; font-size: 15px; padding: 10px; margin-top: 4px; }
  
  .nav-controls { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; justify-content: space-between; margin-top: 15px; }
  .nav-left { display: flex; flex-wrap: wrap; gap: 8px; }
  .action-row { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 15px; }

  table { width: 100%; border-collapse: collapse; margin-top: 15px; }
  th, td { border: 1px solid #cbd5e1; padding: 10px; text-align: center; }
  th { background: #f8fafc; }
  .correct { color: #16a34a; font-weight: bold; }
  .wrong { color: #dc2626; font-weight: bold; }
  .badge { padding: 3px 8px; border-radius: 12px; font-size: 12px; font-weight: bold; color: white; display: inline-block; }
  .badge.not-visited { background: #94a3b8; }
  .badge.unattempted { background: #dc2626; }
  .badge.answered { background: #16a34a; }
  .badge.review, .badge.answered-review { background: #7e22ce; }

  .history-header { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }
  .saved-note { color: #16a34a; font-size: 14px; font-weight: 600; margin-top: 8px; }

  :fullscreen { background: #f4f6f8; overflow-y: auto; padding: 20px; }
</style>
</head>
<body>

<!-- SCREEN 1: SETUP + SAVED HISTORY -->
<div id="setup-screen">
  <div class="card">
    <h2>1. Exam Setup</h2>
    <label>Number of Questions: <input type="number" id="num-q" value="30" min="1" max="200"></label><br><br>
    <label>Time Limit (Minutes): <input type="number" id="time-limit" value="180" min="1"></label><br><br>
    <label>Subject / Motivational Quote (Optional):<br>
      <input type="text" id="custom-title" placeholder="e.g., CAT Quantitative Aptitude or Stay Focused" style="margin-top: 6px;">
    </label><br><br>
    <div>
      <strong>Test Display Mode:</strong>
      <div class="mode-group">
        <label><input type="radio" name="display-mode" value="fullscreen" checked> Full Screen Mode (fewer tab distractions)</label>
        <label><input type="radio" name="display-mode" value="normal"> Normal Mode</label>
      </div>
    </div><br>
    <button onclick="startExam()">Start Exam</button>
  </div>

  <!-- SAVED TEST HISTORY -->
  <div id="history-card" class="card hidden">
    <div class="history-header">
      <h2 style="margin-bottom: 0;">Past Completed Tests</h2>
      <button class="submit-btn small-btn" onclick="clearAllHistory()">Clear All History</button>
    </div>
    <p style="font-size: 14px; color: #475569; margin: 6px 0 0 0;">Saved locally in this browser. Click any test to review its full analysis.</p>
    <div style="overflow-x: auto;">
      <table>
        <thead>
          <tr>
            <th>Date &amp; Time</th>
            <th>Title / Subject</th>
            <th>Score</th>
            <th>Accuracy</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody id="history-table"></tbody>
      </table>
    </div>
  </div>
</div>

<!-- SCREEN 2: EXAM OMR -->
<div id="exam-screen" class="card hidden">
  <div id="exam-banner" class="custom-banner hidden"></div>

  <div class="live-stats-bar">
    <span class="stat-pill"><span class="dot green"></span> Attempted: <strong id="count-answered">0</strong></span>
    <span class="stat-pill"><span class="dot red"></span> Unattempted: <strong id="count-unattempted">0</strong></span>
    <span class="stat-pill"><span class="dot purple"></span> Marked for Review: <strong id="count-review">0</strong></span>
    <span class="stat-pill"><span class="dot purple-tick"></span> Attempted &amp; Marked: <strong id="count-answered-review">0</strong></span>
  </div>

  <div class="exam-top-bar">
    <h2 id="q-title" style="margin: 0;">Question 1</h2>
    <div style="display: flex; align-items: center; gap: 12px;">
      <button id="fullscreen-toggle-btn" class="secondary small-btn" onclick="toggleFullscreen()">Enter Full Screen</button>
      <span class="timer" id="main-timer">00:00</span>
    </div>
  </div>
  <p>Time spent on this question: <strong id="q-timer">0s</strong></p>
  
  <div class="options">
    <button class="opt-btn" onclick="selectOption('A')" id="opt-A">A</button>
    <button class="opt-btn" onclick="selectOption('B')" id="opt-B">B</button>
    <button class="opt-btn" onclick="selectOption('C')" id="opt-C">C</button>
    <button class="opt-btn" onclick="selectOption('D')" id="opt-D">D</button>
    <button class="opt-btn secondary clear-btn" onclick="clearResponse()">Clear Selection</button>
  </div>

  <div class="nav-controls">
    <div class="nav-left">
      <button class="secondary" onclick="prevQ()">← Previous</button>
      <button onclick="nextQ()">Next →</button>
      <button class="save-btn" onclick="saveAndNext()">Save &amp; Next</button>
      <button class="review-btn" onclick="markForReview()">Mark for Review</button>
    </div>
    <button id="submit-btn" class="submit-btn hidden" onclick="openReviewSummary()">Submit Test</button>
  </div>

  <h4>Question Palette (Click to jump)</h4>
  <div class="q-grid" id="palette"></div>

  <div class="legend">
    <div class="legend-item"><span class="legend-box not-visited"></span> Not Visited</div>
    <div class="legend-item"><span class="legend-box unattempted"></span> Unattempted</div>
    <div class="legend-item"><span class="legend-box answered"></span> Answered</div>
    <div class="legend-item"><span class="legend-box review"></span> Marked for Review</div>
    <div class="legend-item"><span class="legend-box answered-review"></span> Answered &amp; Marked</div>
  </div>
</div>

<!-- SCREEN 2.5: PRE-SUBMIT REVIEW LIST -->
<div id="review-screen" class="card hidden">
  <h2>Review Your Responses Before Submitting</h2>
  <p id="review-counts" style="font-size: 15px; line-height: 1.6;"></p>
  <div style="max-height: 360px; overflow-y: auto; border: 1px solid #e2e8f0; border-radius: 6px;">
    <table style="margin-top: 0;">
      <thead>
        <tr>
          <th>Q.No</th>
          <th>Saved Answer</th>
          <th>Status</th>
          <th>Time Spent</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody id="review-table"></tbody>
    </table>
  </div>
  <br>
  <div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px;">
    <button class="secondary" onclick="backToExam()">← Back to Exam</button>
    <button class="submit-btn" onclick="confirmFinalSubmit()">Final Submit Test</button>
  </div>
</div>

<!-- SCREEN 3: ANSWER KEY -->
<div id="key-screen" class="card hidden">
  <h2>2. Enter Correct Answer Key</h2>
  <p>Select the correct option for each question (leave blank if dropped/unanswered):</p>
  <div id="key-inputs" style="display:grid; grid-template-columns: repeat(auto-fill, minmax(120px, 1fr)); gap:10px; margin-bottom:20px;"></div>
  <button onclick="calculateResults()">Generate Analysis</button>
</div>

<!-- SCREEN 4: ANALYSIS -->
<div id="result-screen" class="card hidden">
  <h2 id="result-heading">3. Performance Analysis</h2>
  <div id="summary-stats" style="font-size: 18px; line-height: 1.6;"></div>
  <div id="saved-status" class="saved-note hidden">✓ Saved to Past Completed Tests</div>
  <table>
    <thead>
      <tr>
        <th>Q.No</th>
        <th>Your Answer</th>
        <th>Correct Answer</th>
        <th>Status</th>
        <th>Marks</th>
        <th>Time Spent</th>
      </tr>
    </thead>
    <tbody id="result-table"></tbody>
  </table>
  <div class="action-row">
    <button id="edit-key-btn" class="secondary" onclick="editAnswerKey()">Edit Answer Key</button>
    <button onclick="goHome()">Back to Setup &amp; History</button>
  </div>
</div>

<script>
const STORAGE_KEY = 'omr_exam_history_v1';

let totalQ = 30, totalSeconds = 10800, currentQ = 0;
let userAnswers = [], savedAnswers = [], qStatus = [], timeSpent = [], timerInterval;
let currentTitle = '', currentTestId = null;

document.addEventListener('DOMContentLoaded', () => {
  renderHistory();
  document.addEventListener('fullscreenchange', updateFullscreenButton);
});

function getSelectedMode() {
  const checked = document.querySelector('input[name="display-mode"]:checked');
  return checked ? checked.value : 'normal';
}

function updateFullscreenButton() {
  const btn = document.getElementById('fullscreen-toggle-btn');
  if (!btn) return;
  btn.innerText = document.fullscreenElement ? 'Exit Full Screen' : 'Enter Full Screen';
}

function toggleFullscreen() {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen?.().catch(() => {});
  } else {
    document.exitFullscreen?.().catch(() => {});
  }
}

function exitFullscreenIfActive() {
  if (document.fullscreenElement) {
    document.exitFullscreen?.().catch(() => {});
  }
}

function getHistory() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
  } catch (e) {
    return [];
  }
}

function saveHistory(list) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
}

function renderHistory() {
  const history = getHistory();
  const card = document.getElementById('history-card');
  const tbody = document.getElementById('history-table');

  if (history.length === 0) {
    card.classList.add('hidden');
    return;
  }

  card.classList.remove('hidden');
  tbody.innerHTML = '';

  history.forEach((test) => {
    const row = document.createElement('tr');
    row.innerHTML = `
      <td>${test.date}</td>
      <td>${test.title ? escapeHtml(test.title) : '<em>Untitled Test</em>'}</td>
      <td><strong>${test.totalScore} / ${test.maxScore}</strong></td>
      <td>${test.accuracy}%</td>
      <td>
        <button class="small-btn" onclick="viewSavedTest(${test.id})">View Report</button>
        <button class="submit-btn small-btn" onclick="deleteSavedTest(${test.id})">Delete</button>
      </td>
    `;
    tbody.appendChild(row);
  });
}

function escapeHtml(str) {
  return str.replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]));
}

function startExam() {
  totalQ = parseInt(document.getElementById('num-q').value);
  totalSeconds = parseInt(document.getElementById('time-limit').value) * 60;
  userAnswers = new Array(totalQ).fill(null);
  savedAnswers = new Array(totalQ).fill(null);
  qStatus = new Array(totalQ).fill('not-visited');
  timeSpent = new Array(totalQ).fill(0);
  currentTestId = null;

  currentTitle = document.getElementById('custom-title').value.trim();
  const banner = document.getElementById('exam-banner');
  if (currentTitle) {
    banner.innerText = currentTitle;
    banner.classList.remove('hidden');
  } else {
    banner.classList.add('hidden');
  }

  document.getElementById('setup-screen').classList.add('hidden');
  document.getElementById('exam-screen').classList.remove('hidden');

  if (getSelectedMode() === 'fullscreen') {
    document.documentElement.requestFullscreen?.().catch(() => {});
  }
  updateFullscreenButton();
  
  loadQuestion(0);
  startTimer();
}

function startTimer() {
  clearInterval(timerInterval);
  timerInterval = setInterval(() => {
    totalSeconds--;
    timeSpent[currentQ]++;
    updateTimers();
    if (totalSeconds <= 0) finishExam();
  }, 1000);
}

function updateTimers() {
  let m = Math.floor(totalSeconds / 60).toString().padStart(2, '0');
  let s = (totalSeconds % 60).toString().padStart(2, '0');
  document.getElementById('main-timer').innerText = `${m}:${s}`;
  document.getElementById('q-timer').innerText = `${timeSpent[currentQ]}s`;
}

function updateLiveCounts() {
  let answered = 0, unattempted = 0, review = 0, answeredReview = 0;
  for (let i = 0; i < totalQ; i++) {
    if (qStatus[i] === 'answered') answered++;
    else if (qStatus[i] === 'review') review++;
    else if (qStatus[i] === 'answered-review') answeredReview++;
    else unattempted++;
  }
  document.getElementById('count-answered').innerText = answered;
  document.getElementById('count-unattempted').innerText = unattempted;
  document.getElementById('count-review').innerText = review;
  document.getElementById('count-answered-review').innerText = answeredReview;
}

function renderPalette() {
  const palette = document.getElementById('palette');
  palette.innerHTML = '';
  for (let i = 0; i < totalQ; i++) {
    let btn = document.createElement('div');
    let cls = 'q-btn';
    if (qStatus[i] !== 'not-visited') cls += ' ' + qStatus[i];
    if (i === currentQ) cls += ' active';
    btn.className = cls;
    btn.innerText = i + 1;
    btn.onclick = () => loadQuestion(i);
    palette.appendChild(btn);
  }
  updateLiveCounts();
}

function loadQuestion(index) {
  currentQ = index;
  if (qStatus[currentQ] === 'not-visited') {
    qStatus[currentQ] = 'unattempted';
  }
  document.getElementById('q-title').innerText = `Question ${currentQ + 1}`;
  document.getElementById('q-timer').innerText = `${timeSpent[currentQ]}s`;
  ['A','B','C','D'].forEach(opt => {
    document.getElementById(`opt-${opt}`).classList.toggle('selected', userAnswers[currentQ] === opt);
  });

  const submitBtn = document.getElementById('submit-btn');
  submitBtn.classList.toggle('hidden', currentQ !== totalQ - 1);

  renderPalette();
}

function selectOption(opt) {
  userAnswers[currentQ] = opt;
  savedAnswers[currentQ] = opt;
  qStatus[currentQ] = (qStatus[currentQ] === 'review' || qStatus[currentQ] === 'answered-review')
    ? 'answered-review'
    : 'answered';

  ['A','B','C','D'].forEach(o => {
    document.getElementById(`opt-${o}`).classList.toggle('selected', userAnswers[currentQ] === o);
  });
  renderPalette();
}

function clearResponse() {
  userAnswers[currentQ] = null;
  savedAnswers[currentQ] = null;
  qStatus[currentQ] = (qStatus[currentQ] === 'answered-review' || qStatus[currentQ] === 'review')
    ? 'review'
    : 'unattempted';
  loadQuestion(currentQ);
}

function prevQ() { if (currentQ > 0) loadQuestion(currentQ - 1); }
function nextQ() { if (currentQ < totalQ - 1) loadQuestion(currentQ + 1); }

function saveAndNext() {
  if (userAnswers[currentQ]) {
    savedAnswers[currentQ] = userAnswers[currentQ];
    qStatus[currentQ] = 'answered';
  } else {
    savedAnswers[currentQ] = null;
    qStatus[currentQ] = 'unattempted';
  }
  if (currentQ < totalQ - 1) loadQuestion(currentQ + 1);
  else renderPalette();
}

function markForReview() {
  if (userAnswers[currentQ]) {
    savedAnswers[currentQ] = userAnswers[currentQ];
    qStatus[currentQ] = 'answered-review';
  } else {
    savedAnswers[currentQ] = null;
    qStatus[currentQ] = 'review';
  }
  if (currentQ < totalQ - 1) loadQuestion(currentQ + 1);
  else renderPalette();
}

function openReviewSummary() {
  clearInterval(timerInterval);
  document.getElementById('exam-screen').classList.add('hidden');
  document.getElementById('review-screen').classList.remove('hidden');

  const statusLabels = {
    'not-visited': 'Not Visited',
    'unattempted': 'Unattempted',
    'answered': 'Answered',
    'review': 'Marked for Review',
    'answered-review': 'Answered & Marked ✓'
  };

  let counts = { 'not-visited': 0, 'unattempted': 0, 'answered': 0, 'review': 0, 'answered-review': 0 };
  const tbody = document.getElementById('review-table');
  tbody.innerHTML = '';

  for (let i = 0; i < totalQ; i++) {
    let st = qStatus[i];
    counts[st]++;
    tbody.innerHTML += `<tr>
      <td><strong>Q${i + 1}</strong></td>
      <td>${savedAnswers[i] || '-'}</td>
      <td><span class="badge ${st}">${statusLabels[st]}</span></td>
      <td>${timeSpent[i]}s</td>
      <td><button class="secondary small-btn" onclick="editQuestion(${i})">Go to Q${i + 1}</button></td>
    </tr>`;
  }

  document.getElementById('review-counts').innerHTML = `
    <strong>Answered:</strong> ${counts['answered']} |
    <strong>Answered &amp; Marked:</strong> ${counts['answered-review']} |
    <strong>Marked for Review:</strong> ${counts['review']} |
    <strong>Unattempted:</strong> ${counts['unattempted']} |
    <strong>Not Visited:</strong> ${counts['not-visited']}
  `;
}

function editQuestion(index) {
  document.getElementById('review-screen').classList.add('hidden');
  document.getElementById('exam-screen').classList.remove('hidden');
  loadQuestion(index);
  startTimer();
}

function backToExam() {
  document.getElementById('review-screen').classList.add('hidden');
  document.getElementById('exam-screen').classList.remove('hidden');
  startTimer();
}

function confirmFinalSubmit() {
  if (confirm("Are you sure you want to submit the test? You won't be able to change your answers after this.")) {
    finishExam();
  }
}

function finishExam() {
  clearInterval(timerInterval);
  exitFullscreenIfActive();
  document.getElementById('exam-screen').classList.add('hidden');
  document.getElementById('review-screen').classList.add('hidden');
  document.getElementById('key-screen').classList.remove('hidden');

  buildKeyInputs();
}

function buildKeyInputs(existingKey = []) {
  const keyDiv = document.getElementById('key-inputs');
  keyDiv.innerHTML = '';
  for (let i = 0; i < totalQ; i++) {
    const val = existingKey[i] || '';
    keyDiv.innerHTML += `<div>Q${i+1}: 
      <select id="key-${i}">
        <option value="" ${val === '' ? 'selected' : ''}>-</option>
        <option value="A" ${val === 'A' ? 'selected' : ''}>A</option>
        <option value="B" ${val === 'B' ? 'selected' : ''}>B</option>
        <option value="C" ${val === 'C' ? 'selected' : ''}>C</option>
        <option value="D" ${val === 'D' ? 'selected' : ''}>D</option>
      </select>
    </div>`;
  }
}

function editAnswerKey() {
  document.getElementById('result-screen').classList.add('hidden');
  document.getElementById('key-screen').classList.remove('hidden');
}

function calculateResults() {
  let correct = 0, wrong = 0, unattempted = 0, totalScore = 0;
  let answerKey = [];
  let details = [];

  for (let i = 0; i < totalQ; i++) {
    let uAns = savedAnswers[i];
    let cAns = document.getElementById(`key-${i}`).value || null;
    answerKey.push(cAns || '');

    let status = 'Unattempted', marks = 0, cls = '';
    if (!uAns) {
      unattempted++;
    } else if (uAns === cAns) {
      correct++;
      marks = 3;
      status = 'Correct';
      cls = 'correct';
    } else {
      wrong++;
      marks = -1;
      status = 'Wrong';
      cls = 'wrong';
    }
    totalScore += marks;

    details.push({ qNo: i + 1, uAns, cAns, status, marks, cls, time: timeSpent[i] });
  }

  let attempted = correct + wrong;
  let accuracy = attempted > 0 ? ((correct / attempted) * 100).toFixed(1) : '0';

  const history = getHistory();
  if (!currentTestId) currentTestId = Date.now();

  const record = {
    id: currentTestId,
    date: new Date().toLocaleString('en-IN', { dateStyle: 'medium', timeStyle: 'short' }),
    title: currentTitle,
    totalQ,
    totalScore,
    maxScore: totalQ * 3,
    accuracy,
    correct,
    wrong,
    unattempted,
    savedAnswers: [...savedAnswers],
    timeSpent: [...timeSpent],
    answerKey,
    details
  };

  const existingIdx = history.findIndex(item => item.id === currentTestId);
  if (existingIdx !== -1) history[existingIdx] = record;
  else history.unshift(record);

  saveHistory(history);

  document.getElementById('key-screen').classList.add('hidden');
  showReport(record, true);
}

function showReport(record, showSavedBadge) {
  document.getElementById('setup-screen').classList.add('hidden');
  document.getElementById('result-screen').classList.remove('hidden');

  document.getElementById('result-heading').innerText = record.title
    ? `Performance Analysis — ${record.title}`
    : '3. Performance Analysis';

  document.getElementById('saved-status').classList.toggle('hidden', !showSavedBadge);

  document.getElementById('summary-stats').innerHTML = `
    <strong>Date:</strong> ${record.date} <br>
    <strong>Total Score:</strong> ${record.totalScore} / ${record.maxScore} <br>
    <strong>Accuracy:</strong> ${record.accuracy}% <br>
    <span class="correct">Correct: ${record.correct} (+${record.correct * 3})</span> | 
    <span class="wrong">Wrong: ${record.wrong} (-${record.wrong})</span> | 
    <span>Unattempted: ${record.unattempted}</span>
  `;

  const tbody = document.getElementById('result-table');
  tbody.innerHTML = '';
  record.details.forEach(d => {
    tbody.innerHTML += `<tr>
      <td>${d.qNo}</td>
      <td>${d.uAns || '-'}</td>
      <td>${d.cAns || '-'}</td>
      <td class="${d.cls}">${d.status}</td>
      <td>${d.marks > 0 ? '+3' : d.marks}</td>
      <td>${d.time} sec</td>
    </tr>`;
  });
}

function viewSavedTest(id) {
  const test = getHistory().find(t => t.id === id);
  if (!test) return;

  currentTestId = test.id;
  currentTitle = test.title || '';
  totalQ = test.totalQ;
  savedAnswers = [...test.savedAnswers];
  timeSpent = [...test.timeSpent];
  buildKeyInputs(test.answerKey);

  showReport(test, false);
}

function deleteSavedTest(id) {
  if (!confirm('Delete this saved test report?')) return;
  saveHistory(getHistory().filter(t => t.id !== id));
  renderHistory();
}

function clearAllHistory() {
  if (!confirm('Are you sure you want to delete all saved test reports?')) return;
  localStorage.removeItem(STORAGE_KEY);
  renderHistory();
}

function goHome() {
  exitFullscreenIfActive();
  document.getElementById('result-screen').classList.add('hidden');
  document.getElementById('key-screen').classList.add('hidden');
  document.getElementById('setup-screen').classList.remove('hidden');
  renderHistory();
}
</script>
</body>
</html>
