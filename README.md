<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>টাকা জমানোর ক্যালেন্ডার</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Tiro+Bangla:ital@0;1&family=Hind+Siliguri:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --paper:      #F2ECD9;
    --paper-line: #DCD2AE;
    --ink:        #16283D;
    --ink-soft:   #46566B;
    --rule-red:   #8B2E2E;
    --brass:      #B08D2B;
    --brass-dim:  #C9AE6A;
    --green:      #2F5233;
    --green-soft: #E4ECE0;
    --white:      #FBF9F2;
    --shadow:     rgba(22,40,61,0.18);
  }

  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      repeating-linear-gradient(
        var(--paper) 0px, var(--paper) 33px,
        var(--paper-line) 33px, var(--paper-line) 34px
      );
    font-family:'Hind Siliguri', sans-serif;
    color:var(--ink);
    padding:28px 16px 60px;
    min-height:100vh;
  }

  .book{
    max-width:900px;
    margin:0 auto;
    position:relative;
  }

  /* ===== Header — passbook cover strip ===== */
  .cover{
    background:linear-gradient(135deg, var(--ink) 0%, #1e3a56 100%);
    color:var(--white);
    border-radius:14px;
    padding:26px 28px;
    box-shadow:0 10px 30px var(--shadow);
    position:relative;
    overflow:hidden;
    margin-bottom:22px;
  }
  .cover::before{
    content:"";
    position:absolute; inset:0;
    background:
      radial-gradient(circle at 88% -10%, rgba(176,141,43,0.35), transparent 55%);
    pointer-events:none;
  }
  .cover .eyebrow{
    font-family:'Space Mono', monospace;
    font-size:11px;
    letter-spacing:.18em;
    text-transform:uppercase;
    color:var(--brass-dim);
    margin:0 0 6px;
  }
  .cover h1{
    font-family:'Tiro Bangla', serif;
    font-weight:400;
    font-size:clamp(24px,4.2vw,34px);
    margin:0 0 6px;
    line-height:1.25;
  }
  .cover p{
    margin:0;
    font-size:14.5px;
    color:#cfd8e3;
    max-width:520px;
    line-height:1.6;
  }

  .goal-row{
    display:flex; gap:10px; align-items:center; flex-wrap:wrap;
    margin-top:18px;
    position:relative;
  }
  .goal-row label{
    font-size:13px; color:#cfd8e3;
  }
  .goal-row input{
    font-family:'Space Mono', monospace;
    background:rgba(255,255,255,0.08);
    border:1px solid rgba(255,255,255,0.25);
    color:var(--white);
    border-radius:7px;
    padding:7px 10px;
    width:130px;
    font-size:14px;
  }
  .goal-row input::placeholder{color:#8fa0b3;}

  /* ===== Overview — colorful passbook stamp cards ===== */
  .overview{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(140px,1fr));
    gap:12px;
    margin-bottom:24px;
  }
  .stamp{
    background:var(--white);
    border:1px solid var(--paper-line);
    border-left:5px solid var(--brass);
    border-radius:10px;
    padding:14px 14px;
    box-shadow:0 3px 10px rgba(22,40,61,0.06);
    opacity:0;
    transform:translateY(16px) scale(.96);
    animation:stampIn .55s cubic-bezier(.22,1,.36,1) forwards;
    transition:transform .25s ease, box-shadow .25s ease;
    cursor:default;
  }
  .stamp:nth-child(1){animation-delay:.04s;}
  .stamp:nth-child(2){animation-delay:.11s;}
  .stamp:nth-child(3){animation-delay:.18s;}
  .stamp:nth-child(4){animation-delay:.25s;}
  .stamp:nth-child(5){animation-delay:.32s;}
  .stamp:hover{
    transform:translateY(-5px) scale(1.035);
    box-shadow:0 14px 26px rgba(22,40,61,0.18);
  }
  @keyframes stampIn{
    to{ opacity:1; transform:translateY(0) scale(1); }
  }
  .stamp.pulse .value{
    animation:valuePulse .45s ease;
  }
  @keyframes valuePulse{
    0%{ transform:scale(1); }
    45%{ transform:scale(1.22); }
    100%{ transform:scale(1); }
  }
  .stamp .label{
    font-size:12px; color:var(--ink-soft);
    margin:0 0 4px;
    font-weight:600;
  }
  .stamp .value{
    font-family:'Space Mono', monospace;
    font-weight:700;
    font-size:19px;
    color:var(--ink);
  }
  .stamp.total{border-left-color:#2F5233;}
  .stamp.total .value{color:#2F5233;}
  .stamp.days{border-left-color:#1f6fa8;}
  .stamp.days .value{color:#1f6fa8;}
  .stamp.avg{border-left-color:#6a3f9e;}
  .stamp.avg .value{color:#6a3f9e;}
  .stamp.plan{border-left-color:#963816;}
  .stamp.plan .value{color:#963816; font-size:16px;}
  .stamp.status{border-left-color:#0e7c5a;}
  .stamp.status .value{color:#0e7c5a;}
  .stamp.status.behind{border-left-color:#B5451B;}
  .stamp.status.behind .value{color:#B5451B;}

  .progress-wrap{
    background:var(--white);
    border:1px solid var(--paper-line);
    border-radius:10px;
    padding:14px 16px;
    margin-bottom:26px;
    box-shadow:0 3px 10px rgba(22,40,61,0.06);
    display:none;
  }
  .progress-wrap.show{display:block;}
  .progress-wrap .prow{
    display:flex; justify-content:space-between; font-size:13px; color:var(--ink-soft); margin-bottom:8px;
    font-family:'Space Mono',monospace;
  }
  .progress-track{
    height:10px; border-radius:6px; background:var(--paper-line); overflow:hidden;
  }
  .progress-fill{
    height:100%; background:linear-gradient(90deg,var(--green),#4c7a52); border-radius:6px;
    transition:width .4s ease;
  }

  /* ===== Month blocks ===== */
  .month{
    background:var(--white);
    border:1px solid var(--paper-line);
    border-radius:12px;
    padding:20px 18px 22px;
    margin-bottom:22px;
    box-shadow:0 4px 14px rgba(22,40,61,0.07);
    position:relative;
  }
  .month::before{
    content:"";
    position:absolute; left:0; top:14px; bottom:14px; width:3px;
    background:var(--rule-red);
    border-radius:2px;
    opacity:.55;
  }
  .month-title{
    font-family:'Tiro Bangla', serif;
    font-size:20px;
    margin:0 0 14px 10px;
    color:var(--ink);
  }
  .weekdays{
    display:grid; grid-template-columns:repeat(7,1fr);
    gap:6px; margin:0 0 8px;
  }
  .weekdays span{
    text-align:center; font-size:11.5px; color:var(--ink-soft);
    font-weight:600;
  }
  .days{
    display:grid; grid-template-columns:repeat(7,1fr);
    gap:6px;
  }
  .day{
    aspect-ratio:1/0.92;
    border:1px solid var(--paper-line);
    border-radius:8px;
    background:var(--paper);
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    padding:4px 2px;
    position:relative;
    transition:background .25s, border-color .25s;
  }
  .day.blank{visibility:hidden;}
  .day .num{
    font-size:11.5px; color:var(--ink-soft); font-weight:600;
    position:absolute; top:4px; left:6px;
  }
  .day.today{border-color:var(--brass); border-width:1.5px;}
  .day input{
    width:88%;
    margin-top:12px;
    border:none;
    background:transparent;
    text-align:center;
    font-family:'Space Mono', monospace;
    font-size:12.5px;
    color:var(--ink);
    outline:none;
    -moz-appearance:textfield;
  }
  .day input::-webkit-outer-spin-button,
  .day input::-webkit-inner-spin-button{-webkit-appearance:none; margin:0;}
  .day input::placeholder{color:#b7ae94; font-size:11px;}
  .day.missed{
    background:#FBEAE2;
    border-color:#B5451B;
  }
  .day.missed .num{color:#B5451B;}
  .day.missed::after{
    content:"!";
    position:absolute; top:3px; right:6px;
    font-size:10px; font-weight:700; color:#B5451B;
    font-family:'Space Mono',monospace;
  }
  .day.saved{
    background:var(--green-soft) !important;
    border-color:var(--green) !important;
  }
  .day.saved .num{color:var(--ink-soft);}
  .day.saved::after{content:none;}
  .day.saved input{color:var(--green); font-weight:700;}
  .day.bonus{
    box-shadow:0 0 0 2px rgba(201,162,39,0.55) inset;
    border-color:#C9A227 !important;
  }
  .day.bonus::before{
    content:"★";
    position:absolute; top:3px; left:6px;
    font-size:9px; color:#C9A227;
  }

  .arrears-wrap{
    display:none;
    background:#FBEAE2;
    border:1px solid #E7B79E;
    border-left:4px solid #B5451B;
    border-radius:10px;
    padding:14px 16px;
    margin-bottom:26px;
  }
  .arrears-wrap.show{display:block;}
  .arrears-head{
    display:flex; align-items:center; gap:12px; flex-wrap:wrap;
  }
  .arrears-icon{font-size:20px; flex-shrink:0;}
  .arrears-title{
    margin:0; font-size:14.5px; font-weight:700; color:#7A2E12;
  }
  .arrears-sub{
    margin:3px 0 0; font-size:12.5px; color:#8a4a30;
  }
  .catchup-btn{
    margin-left:auto;
    background:#B5451B; color:var(--white); border:none;
    font-family:'Hind Siliguri', sans-serif; font-weight:600; font-size:12.5px;
    padding:8px 14px; border-radius:7px; cursor:pointer; white-space:nowrap;
  }
  .catchup-btn:hover{background:#963816;}
  .missed-chips{
    display:flex; flex-wrap:wrap; gap:6px; margin-top:12px;
  }
  .chip{
    font-family:'Space Mono', monospace; font-size:11px;
    background:#fff; border:1px solid #E7B79E; color:#B5451B;
    padding:3px 8px; border-radius:20px;
  }
  .chip.more{color:#8a4a30; border-style:dashed;}

  .footer-row{
    display:flex; justify-content:space-between; align-items:center;
    margin:20px 2px 0;
  }
  .footer-row .hint{font-size:12px; color:var(--ink-soft);}
  .reset-btn{
    background:none; border:1px solid var(--rule-red); color:var(--rule-red);
    font-family:'Hind Siliguri', sans-serif; font-size:12.5px; font-weight:600;
    padding:7px 14px; border-radius:7px; cursor:pointer;
  }
  .reset-btn:hover{background:var(--rule-red); color:var(--white);}

  @media (max-width:560px){
    .stamp .value{font-size:16px;}
    .day .num{font-size:10px;}
    .day input{font-size:11px;}
  }
</style>
</head>
<body>
<div class="book">

  <div class="cover">
    <p class="eyebrow">সেভিংস পাসবই</p>
    <h1>টাকা জমানোর ক্যালেন্ডার</h1>
    <p>প্রতিদিন যা জমাচ্ছেন তা এখানে লিখে রাখুন — দুই মাসের হিসাব একনজরে, আর নিচে পাসবইয়ের মতো জমার তালিকা।</p>
    <div class="goal-row">
      <label for="goalInput">🎯 লক্ষ্য (৳)</label>
      <input type="number" id="goalInput" placeholder="যেমন 7000" min="0">
      <label style="font-size:12px; color:#9fb0c2;">লক্ষ্য বসালেই নিচে প্রতিদিনের প্রয়োজনীয় পরিমাণ বসে যাবে</label>
    </div>
  </div>

  <div class="overview">
    <div class="stamp total">
      <p class="label">💰 মোট জমা</p>
      <p class="value" id="statTotal">৳ ০</p>
    </div>
    <div class="stamp days">
      <p class="label">📅 জমার দিন</p>
      <p class="value" id="statDays">০</p>
    </div>
    <div class="stamp avg">
      <p class="label">📊 দৈনিক গড়</p>
      <p class="value" id="statAvg">৳ ০</p>
    </div>
    <div class="stamp plan">
      <p class="label">🎯 আজ থেকে প্রতিদিন জমাতে হবে</p>
      <p class="value" id="statPlan">—</p>
    </div>
    <div class="stamp status" id="statStatusRing">
      <p class="label">⚡ অবস্থা (লক্ষ্যের তুলনায়)</p>
      <p class="value" id="statStatus">—</p>
    </div>
  </div>

  <div class="arrears-wrap" id="arrearsWrap">
    <div class="arrears-head">
      <span class="arrears-icon">⏰</span>
      <div>
        <p class="arrears-title" id="arrearsTitle"></p>
        <p class="arrears-sub" id="arrearsSub"></p>
      </div>
      <button class="catchup-btn" id="catchupBtn">আজ বকেয়াসহ জমা দিন</button>
    </div>
    <div class="missed-chips" id="missedChips"></div>
  </div>

  <div class="progress-wrap" id="progressWrap">
    <div class="prow">
      <span id="progressText">লক্ষ্যের দিকে অগ্রগতি</span>
      <span id="progressPct">০%</span>
    </div>
    <div class="progress-track"><div class="progress-fill" id="progressFill" style="width:0%"></div></div>
  </div>

  <div id="calendars"></div>

  <div class="footer-row">
    <span class="hint">তথ্য স্বয়ংক্রিয়ভাবে সংরক্ষিত হয়</span>
    <button class="reset-btn" id="resetBtn">সব মুছে ফেলুন</button>
  </div>

</div>

<script>
const banglaMonths = ["জানুয়ারি","ফেব্রুয়ারি","মার্চ","এপ্রিল","মে","জুন","জুলাই","আগস্ট","সেপ্টেম্বর","অক্টোবর","নভেম্বর","ডিসেম্বর"];
const weekdayLabels = ["রবি","সোম","মঙ্গল","বুধ","বৃহ","শুক্র","শনি"];

const STORAGE_KEY = "savings-entries";
const GOAL_KEY = "savings-goal";

let entries = {};   // { "2026-08-07": 100 }
let goal = null;
let currentDailyTarget = 0;
const TODAY_START = new Date();
TODAY_START.setHours(0,0,0,0);

const calendarsEl = document.getElementById('calendars');
const goalInput = document.getElementById('goalInput');

function pad(n){ return String(n).padStart(2,'0'); }
function dateKey(y,m,d){ return `${y}-${pad(m+1)}-${pad(d)}`; }
function fmtTaka(n){ return '৳ ' + Number(n).toLocaleString('en-US'); }

function todayKey(){
  const t = new Date();
  return dateKey(t.getFullYear(), t.getMonth(), t.getDate());
}

function buildMonthGrid(year, month){
  const wrap = document.createElement('div');
  wrap.className = 'month';

  const title = document.createElement('p');
  title.className = 'month-title';
  title.textContent = `${banglaMonths[month]} ${year}`;
  wrap.appendChild(title);

  const wd = document.createElement('div');
  wd.className = 'weekdays';
  weekdayLabels.forEach(w=>{
    const s = document.createElement('span');
    s.textContent = w;
    wd.appendChild(s);
  });
  wrap.appendChild(wd);

  const daysWrap = document.createElement('div');
  daysWrap.className = 'days';

  const firstDay = new Date(year, month, 1).getDay();
  const totalDays = new Date(year, month+1, 0).getDate();

  for(let i=0;i<firstDay;i++){
    const blank = document.createElement('div');
    blank.className = 'day blank';
    daysWrap.appendChild(blank);
  }

  for(let d=1; d<=totalDays; d++){
    const key = dateKey(year, month, d);
    const cell = document.createElement('div');
    cell.className = 'day';
    if(key === todayKey()) cell.classList.add('today');
    if(entries[key]){
      cell.classList.add('saved');
    } else {
      const cellDate = new Date(year, month, d);
      cellDate.setHours(0,0,0,0);
      if(cellDate < TODAY_START) cell.classList.add('missed');
    }

    const num = document.createElement('span');
    num.className = 'num';
    num.textContent = d;
    cell.appendChild(num);

    const input = document.createElement('input');
    input.type = 'number';
    input.min = '0';
    input.placeholder = '৳';
    input.dataset.key = key;
    input.value = entries[key] ? entries[key] : '';
    input.addEventListener('change', () => onEntryChange(key, input, cell));
    cell.appendChild(input);

    daysWrap.appendChild(cell);
  }

  wrap.appendChild(daysWrap);
  return wrap;
}

async function onEntryChange(key, input, cell){
  const val = parseFloat(input.value);
  if(!isNaN(val) && val > 0){
    entries[key] = val;
    cell.classList.remove('missed');
    cell.classList.add('saved');
  } else {
    delete entries[key];
    cell.classList.remove('saved');
    cell.classList.remove('bonus');
    input.value = '';
    const cellDate = new Date(key + 'T00:00:00');
    if(cellDate < TODAY_START) cell.classList.add('missed');
  }
  await saveEntries();
  renderOverview();
  renderPlan();
  renderArrears();
  renderBonusMarks();
}

async function saveEntries(){
  try{
    await window.storage.set(STORAGE_KEY, JSON.stringify(entries), false);
  }catch(e){ console.error('save failed', e); }
}

async function loadEntries(){
  try{
    const res = await window.storage.get(STORAGE_KEY, false);
    if(res && res.value) entries = JSON.parse(res.value);
  }catch(e){ entries = {}; }
}

async function saveGoal(){
  try{
    await window.storage.set(GOAL_KEY, String(goal ?? ''), false);
  }catch(e){ console.error('goal save failed', e); }
}

async function loadGoal(){
  try{
    const res = await window.storage.get(GOAL_KEY, false);
    if(res && res.value) goal = parseFloat(res.value) || null;
  }catch(e){ goal = null; }
}

function renderCalendars(){
  calendarsEl.innerHTML = '';
  const now = new Date();
  const y1 = now.getFullYear(), m1 = now.getMonth();
  const nextDate = new Date(y1, m1+1, 1);
  const y2 = nextDate.getFullYear(), m2 = nextDate.getMonth();

  calendarsEl.appendChild(buildMonthGrid(y1, m1));
  calendarsEl.appendChild(buildMonthGrid(y2, m2));
}

function renderOverview(){
  const keys = Object.keys(entries).sort();
  const values = keys.map(k => Number(entries[k])).filter(v => isFinite(v) && v > 0);
  const total = values.reduce((s,v)=>s+v, 0);
  const days = values.length;
  const avg = days ? total/days : 0;

  setStatValue('statTotal', fmtTaka(total));
  setStatValue('statDays', String(days));
  setStatValue('statAvg', fmtTaka(Math.round(avg)));

  const progressWrap = document.getElementById('progressWrap');
  if(goal && goal > 0){
    progressWrap.classList.add('show');
    const pct = Math.min(100, Math.round((total/goal)*100));
    document.getElementById('progressText').textContent = `লক্ষ্য ৳ ${goal.toLocaleString('en-US')} এর দিকে অগ্রগতি`;
    document.getElementById('progressPct').textContent = pct + '%';
    document.getElementById('progressFill').style.width = pct + '%';
  } else {
    progressWrap.classList.remove('show');
  }
}

function setStatValue(elId, text){
  const el = document.getElementById(elId);
  if(!el || el.textContent === text) return;
  el.textContent = text;
  const stamp = el.closest('.stamp');
  if(!stamp) return;
  stamp.classList.remove('pulse');
  void stamp.offsetWidth; // restart animation
  stamp.classList.add('pulse');
}

goalInput.addEventListener('change', async ()=>{
  const v = parseFloat(goalInput.value);
  goal = (!isNaN(v) && v > 0) ? v : null;
  await saveGoal();
  renderOverview();
  renderPlan();
  renderArrears();
  renderBonusMarks();
});

function daysBetweenInclusive(a,b){
  return Math.round((b-a)/86400000)+1;
}

function periodStartDate(){
  const now = new Date();
  return new Date(now.getFullYear(), now.getMonth(), 1);
}

function periodEndDate(){
  // last day of the second (next) month shown in the calendars
  const now = new Date();
  const next = new Date(now.getFullYear(), now.getMonth()+1, 1);
  return new Date(next.getFullYear(), next.getMonth()+1, 0);
}

function renderPlan(){
  // clear all placeholders first
  document.querySelectorAll('.day input').forEach(inp=>{ inp.placeholder = '৳'; });

  if(!goal || goal <= 0){
    setStatValue('statPlan', '—');
    currentDailyTarget = 0;
    return;
  }

  const today = new Date();
  today.setHours(0,0,0,0);
  const end = periodEndDate();

  const periodKeys = [];
  const cursor = new Date(today);
  while(cursor <= end){
    periodKeys.push(dateKey(cursor.getFullYear(), cursor.getMonth(), cursor.getDate()));
    cursor.setDate(cursor.getDate()+1);
  }

  const savedSoFar = periodKeys.reduce((s,k)=> s + (entries[k] || 0), 0);
  const emptyKeys = periodKeys.filter(k => !entries[k]);
  const remaining = Math.max(0, goal - savedSoFar);

  if(emptyKeys.length === 0){
    setStatValue('statPlan', remaining <= 0 ? '✓ লক্ষ্য পূরণ' : fmtTaka(Math.round(remaining)));
    currentDailyTarget = Math.round(remaining);
    return;
  }

  const dailyTarget = Math.round(remaining / emptyKeys.length);
  setStatValue('statPlan', fmtTaka(dailyTarget));
  currentDailyTarget = dailyTarget;

  emptyKeys.forEach(k=>{
    const inp = document.querySelector(`.day input[data-key="${k}"]`);
    if(inp) inp.placeholder = '৳' + dailyTarget;
  });
}

function renderArrears(){
  const wrap = document.getElementById('arrearsWrap');
  const statusRing = document.getElementById('statStatusRing');

  if(!goal || goal <= 0){
    wrap.classList.remove('show');
    statusRing.classList.remove('behind');
    setStatValue('statStatus', '—');
    return;
  }

  const start = periodStartDate();
  const end = periodEndDate();
  const totalDays = daysBetweenInclusive(start, end);
  const flatDaily = goal / totalDays;

  const yesterday = new Date(TODAY_START);
  yesterday.setDate(yesterday.getDate() - 1);

  if(yesterday < start){
    wrap.classList.remove('show');
    statusRing.classList.remove('behind');
    setStatValue('statStatus', 'শুরু');
    return;
  }

  const missed = [];
  let actual = 0;
  const cursor = new Date(start);
  while(cursor <= yesterday){
    const k = dateKey(cursor.getFullYear(), cursor.getMonth(), cursor.getDate());
    const v = Number(entries[k]) || 0;
    actual += v;
    if(v <= 0) missed.push(k);
    cursor.setDate(cursor.getDate() + 1);
  }

  const elapsed = daysBetweenInclusive(start, yesterday);
  const expected = flatDaily * elapsed;
  const diff = Math.round(actual - expected);

  if(diff >= 0){
    statusRing.classList.remove('behind');
    setStatValue('statStatus', diff === 0 ? 'ঠিক আছে' : ('+' + diff.toLocaleString('en-US')));
  } else {
    statusRing.classList.add('behind');
    setStatValue('statStatus', diff.toLocaleString('en-US'));
  }

  if(missed.length === 0){
    wrap.classList.remove('show');
    return;
  }

  const arrears = Math.round(flatDaily * missed.length);
  document.getElementById('arrearsTitle').textContent = `⚠️ ${missed.length} দিন জমা মিস হয়েছে`;
  document.getElementById('arrearsSub').textContent =
    `আনুমানিক বকেয়া ৳ ${arrears.toLocaleString('en-US')} — আজকের প্রস্তাবিত পরিমাণের মধ্যে এটা যোগ করাই আছে`;

  const chipsEl = document.getElementById('missedChips');
  chipsEl.innerHTML = '';
  missed.slice(-10).forEach(k=>{
    const d = new Date(k + 'T00:00:00');
    const chip = document.createElement('span');
    chip.className = 'chip';
    chip.textContent = `${pad(d.getDate())} ${banglaMonths[d.getMonth()]}`;
    chipsEl.appendChild(chip);
  });
  if(missed.length > 10){
    const more = document.createElement('span');
    more.className = 'chip more';
    more.textContent = `+${missed.length - 10} আরও`;
    chipsEl.appendChild(more);
  }

  wrap.classList.add('show');
}

function renderBonusMarks(){
  document.querySelectorAll('.day').forEach(cell => cell.classList.remove('bonus'));
  if(!goal || goal <= 0) return;
  const start = periodStartDate();
  const end = periodEndDate();
  const totalDays = daysBetweenInclusive(start, end);
  const flatDaily = goal / totalDays;
  document.querySelectorAll('.day input[data-key]').forEach(inp=>{
    const k = inp.dataset.key;
    const v = Number(entries[k]) || 0;
    if(v > flatDaily){
      inp.closest('.day').classList.add('bonus');
    }
  });
}

document.getElementById('catchupBtn').addEventListener('click', async ()=>{
  const key = todayKey();
  const inp = document.querySelector(`.day input[data-key="${key}"]`);
  if(!inp || !currentDailyTarget){ return; }
  inp.value = currentDailyTarget;
  const cell = inp.closest('.day');
  await onEntryChange(key, inp, cell);
});

document.getElementById('resetBtn').addEventListener('click', async ()=>{
  if(!confirm('সত্যিই সব জমার হিসাব মুছে ফেলতে চান? এই কাজটি ফিরিয়ে নেওয়া যাবে না।')) return;
  entries = {};
  goal = null;
  goalInput.value = '';
  await saveEntries();
  await saveGoal();
  renderCalendars();
  renderOverview();
  renderPlan();
  renderArrears();
  renderBonusMarks();
});

(async function init(){
  await loadEntries();
  await loadGoal();
  if(goal) goalInput.value = goal;
  renderCalendars();
  renderOverview();
  renderPlan();
  renderArrears();
  renderBonusMarks();
})();
</script>
</body>
</html>
