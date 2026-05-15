[index.html.html](https://github.com/user-attachments/files/27811663/index.html.html)
# Indiana-State-Accountability-Forecasting-Tool<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Indiana Accountability — Student Points</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --navy: #0B1F45; --navy2: #162d5e; --gold: #F5C300; --gold-soft: #FFF8D6;
  --white: #FFFFFF; --surface: #F2F4F8; --border: #DDE3EE;
  --text: #0B1F45; --muted: #6B7A99;
  --green: #1A7F54; --green-bg: #E8F7EE;
  --amber: #C47800; --amber-bg: #FFF4D6;
  --red: #C0392B; --red-bg: #FDECEA;
  --blue: #1A5EBF; --blue-bg: #E8F0FC;
  --r: 10px;
}
body { font-family: 'DM Sans', sans-serif; background: var(--surface); color: var(--text); min-height: 100vh; font-size: 14px; line-height: 1.5; }

.header { background: var(--navy); color: white; padding: 0 28px; display: flex; align-items: center; justify-content: space-between; height: 56px; position: sticky; top: 0; z-index: 100; border-bottom: 3px solid var(--gold); }
.header-left { display: flex; align-items: center; gap: 12px; }
.header-badge { background: var(--gold); color: var(--navy); font-weight: 700; font-size: 11px; padding: 3px 9px; border-radius: 4px; letter-spacing: .04em; text-transform: uppercase; }
.header h1 { font-size: 15px; font-weight: 600; color: white; }
.header-right { font-size: 12px; color: #8A9CC4; }

.main { padding: 24px 28px; max-width: 1180px; margin: 0 auto; }

.tabs { display: flex; gap: 4px; margin-bottom: 20px; background: white; border-radius: 10px; padding: 5px; border: 1px solid var(--border); width: fit-content; }
.tab { padding: 8px 20px; border-radius: 7px; border: none; background: transparent; font-family: inherit; font-size: 13px; font-weight: 500; cursor: pointer; color: var(--muted); transition: all .15s; }
.tab.active { background: var(--navy); color: white; }
.tab:not(.active):hover { background: var(--surface); color: var(--text); }

.band-row { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; align-items: center; }
.band-btn { padding: 7px 18px; border-radius: 8px; border: 2px solid var(--border); background: white; font-family: inherit; font-size: 13px; font-weight: 600; cursor: pointer; color: var(--muted); transition: all .15s; }
.band-btn.active { border-color: var(--navy); background: var(--navy); color: white; }
.band-btn:not(.active):hover { border-color: var(--navy); color: var(--navy); }

/* Score strip — points only, no grades */
.score-strip { display: flex; gap: 14px; margin-bottom: 24px; flex-wrap: wrap; }
.score-card { background: white; border: 1px solid var(--border); border-radius: var(--r); padding: 16px 20px; flex: 1; min-width: 140px; position: relative; overflow: hidden; }
.score-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px; background: var(--navy); }
.score-card .sc-label { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); margin-bottom: 6px; }
.score-card .sc-value { font-size: 34px; font-weight: 700; font-family: 'DM Mono', monospace; line-height: 1; color: var(--navy); }
.score-card .sc-sub { font-size: 11px; color: var(--muted); margin-top: 5px; }

/* What-if */
.whatif-panel { background: white; border: 1px solid var(--border); border-radius: var(--r); padding: 20px 24px; margin-bottom: 24px; }
.whatif-title { font-size: 13px; font-weight: 700; color: var(--navy); margin-bottom: 4px; display: flex; align-items: center; gap: 8px; }
.whatif-sub { font-size: 12px; color: var(--muted); margin-bottom: 16px; }
.whatif-tag { font-size: 10px; font-weight: 700; background: var(--amber-bg); color: var(--amber); padding: 2px 7px; border-radius: 4px; text-transform: uppercase; letter-spacing: .04em; }
.slider-row { display: flex; gap: 24px; flex-wrap: wrap; }
.slider-group { flex: 1; min-width: 200px; }
.slider-label { font-size: 12px; font-weight: 600; color: var(--text); margin-bottom: 6px; display: flex; justify-content: space-between; }
.slider-label span { font-family: 'DM Mono', monospace; font-size: 13px; font-weight: 700; color: var(--navy); }
input[type=range] { width: 100%; accent-color: var(--navy); height: 6px; cursor: pointer; }
.slider-hints { display: flex; justify-content: space-between; font-size: 10px; color: var(--muted); margin-top: 3px; }
.whatif-result { margin-top: 14px; padding: 12px 16px; background: var(--gold-soft); border-radius: 8px; border-left: 4px solid var(--gold); font-size: 13px; color: var(--navy); display: flex; gap: 28px; flex-wrap: wrap; align-items: center; }
.wi-item { display: flex; flex-direction: column; gap: 2px; }
.wi-item .wi-label { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .04em; color: var(--muted); }
.wi-item .wi-val { font-size: 20px; font-weight: 700; font-family: 'DM Mono', monospace; color: var(--navy); }
.wi-arrow { font-size: 22px; color: var(--gold); align-self: center; }

/* Table */
.section-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; flex-wrap: wrap; gap: 10px; }
.section-title { font-size: 15px; font-weight: 700; color: var(--navy); }
.section-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }
.add-student-btn { background: var(--navy); color: white; border: none; border-radius: 7px; padding: 8px 16px; font-family: inherit; font-size: 13px; font-weight: 600; cursor: pointer; }
.add-student-btn:hover { background: var(--navy2); }

.table-wrap { background: white; border: 1px solid var(--border); border-radius: var(--r); overflow: hidden; }
table { width: 100%; border-collapse: collapse; }
thead th { background: #F8FAFF; font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: .04em; color: var(--muted); padding: 10px 12px; text-align: left; border-bottom: 1px solid var(--border); white-space: nowrap; }
tbody tr { border-bottom: 1px solid #F0F3FA; }
tbody tr:last-child { border-bottom: none; }
tbody tr:hover { background: #FAFBFF; }
tbody td { padding: 7px 10px; vertical-align: middle; }

.cell-select, .cell-input { border: 1px solid var(--border); border-radius: 5px; padding: 4px 7px; font-family: inherit; font-size: 12px; color: var(--text); background: white; width: 100%; }
.cell-select:focus, .cell-input:focus { outline: 2px solid var(--navy); border-color: transparent; }
.cell-name input { font-weight: 600; min-width: 130px; }
.ssi-check { width: 16px; height: 16px; accent-color: var(--navy); cursor: pointer; }

/* Points badge — heat-mapped purely by value, no grade reference */
.pt-badge { display: inline-block; font-family: 'DM Mono', monospace; font-size: 13px; font-weight: 700; padding: 3px 10px; border-radius: 6px; min-width: 46px; text-align: center; }
.pt-high   { background: var(--green-bg); color: var(--green); }
.pt-mid    { background: var(--blue-bg);  color: var(--blue); }
.pt-low    { background: var(--amber-bg); color: var(--amber); }
.pt-floor  { background: var(--red-bg);   color: var(--red); }

.del-btn { background: none; border: none; cursor: pointer; color: #BCC5D8; font-size: 16px; padding: 2px 6px; border-radius: 4px; }
.del-btn:hover { color: var(--red); background: var(--red-bg); }

/* Summary */
.summary-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 20px; }
@media(max-width:640px){ .summary-grid { grid-template-columns: 1fr; } }
.summary-card { background: white; border: 1px solid var(--border); border-radius: var(--r); padding: 18px 20px; }
.summary-card h3 { font-size: 13px; font-weight: 700; color: var(--navy); margin-bottom: 12px; }

/* Distribution: points buckets, labeled by point ranges not grades */
.dist-bar { display: flex; height: 16px; border-radius: 8px; overflow: hidden; gap: 2px; margin-bottom: 10px; }
.db-seg { transition: flex .4s; min-width: 0; border-radius: 3px; }
.dist-legend { display: flex; flex-wrap: wrap; gap: 10px; }
.dl-item { display: flex; align-items: center; gap: 5px; font-size: 11px; }
.dl-dot { width: 9px; height: 9px; border-radius: 50%; flex-shrink: 0; }

/* Student risk list — no grade label, just the points and why */
.risk-list { display: flex; flex-direction: column; gap: 6px; }
.risk-item { display: flex; align-items: center; gap: 10px; padding: 8px 10px; border-radius: 7px; background: var(--red-bg); font-size: 12px; }
.risk-item .ri-name { font-weight: 600; flex: 1; color: var(--text); }
.risk-item .ri-pts { font-family: 'DM Mono', monospace; font-weight: 700; color: var(--red); font-size: 14px; }
.risk-item .ri-pts-label { font-size: 10px; color: var(--muted); }
.risk-item .ri-why { color: var(--muted); font-size: 11px; }

.band-breakdown { display: flex; flex-direction: column; gap: 10px; }
.bb-row { display: flex; align-items: center; gap: 10px; }
.bb-label { font-size: 12px; font-weight: 500; width: 100px; color: var(--text); flex-shrink: 0; }
.bb-bar-wrap { flex: 1; background: var(--surface); border-radius: 4px; height: 24px; overflow: hidden; }
.bb-bar { height: 100%; border-radius: 4px; display: flex; align-items: center; padding: 0 8px; transition: width .5s; }
.bb-bar span { font-family: 'DM Mono', monospace; font-size: 12px; font-weight: 700; color: white; }
.bb-pts { font-family: 'DM Mono', monospace; font-size: 13px; font-weight: 700; width: 44px; text-align: right; color: var(--navy); }

.note-banner { background: var(--blue-bg); border-left: 4px solid var(--blue); padding: 10px 14px; border-radius: 8px; font-size: 12px; color: #1a3b7a; margin-bottom: 16px; line-height: 1.6; }
.count-pill { background: var(--surface); border: 1px solid var(--border); border-radius: 20px; font-size: 11px; font-weight: 600; padding: 3px 10px; color: var(--muted); }
.empty-state { text-align: center; padding: 40px 20px; color: var(--muted); }
.empty-state .es-icon { font-size: 40px; margin-bottom: 10px; opacity: .4; }

/* Scale reference — shown once, plain, at the bottom */
.scale-ref { background: white; border: 1px solid var(--border); border-radius: var(--r); padding: 14px 20px; margin-top: 20px; font-size: 12px; color: var(--muted); line-height: 1.8; }
.scale-ref strong { color: var(--text); }
</style>
</head>
<body>

<div class="header">
  <div class="header-left">
    <div class="header-badge">IDOE</div>
    <h1>Student Point Estimator</h1>
  </div>
  <div class="header-right">511 IAC 6.2-12 · 2025–2026</div>
</div>

<div class="main" id="app"></div>

<script>
// ── POINT MATRICES (exact per rule) ──────────────────────────

function gr3Points(mastery, iread, att, wida, offTrack) {
  if (mastery === 'iam-above') return 100;
  if (mastery === 'iam-approx') return 75;
  if (!iread) {
    if (wida) return mastery === 'above' ? 85 : mastery === 'approaching' ? 75 : 45;
    return mastery === 'above' ? 75 : mastery === 'approaching' ? 65 : 0;
  }
  let ssi = 0;
  if (att) ssi++;
  if (wida) ssi++;
  if (offTrack) ssi++; // off-track gr2, passes gr3 = 2 SSIs (counts as double)
  if (ssi >= 1) {
    return mastery === 'above' ? 100 : mastery === 'approaching' ? 95 : 75;
  } else {
    return mastery === 'above' ? 95 : mastery === 'approaching' ? 85 : 65;
  }
}

function gr48Points(mastery, sgpTier, nonGrowthSSIs) {
  // sgpTier: 0=none/<45, 1=≥45, 2=≥65, 3=met-target (below/approaching only → 3 SSIs)
  let ssi = nonGrowthSSIs;
  if (sgpTier === 1) ssi += 1;
  else if (sgpTier === 2) ssi += 2;
  else if (sgpTier === 3) ssi += (mastery === 'above' ? 2 : 3);
  const col = Math.min(ssi, 3);
  const m = {
    above:      [90, 95, 95, 100],
    approaching:[45, 65, 80,  90],
    below:      [ 0, 45, 65,  75]
  };
  return (m[mastery] || m.below)[col];
}

function gr10Points(status, ssi) {
  const col = Math.min(ssi, 3);
  const m = {
    above:[75, 85, 95, 100],
    at:   [65, 75, 85,  95],
    below:[ 0, 25, 55,  65]
  };
  return (m[status] || m.below)[col];
}

function gr12Points(diploma, ssi) {
  const col = Math.min(ssi, 3);
  const m = {
    'honors-plus':  [null, null, 95, 100],
    'honors':       [null,   75, 85,  90],
    'core40-honors':[null,   75, 85, 100],
    'core40':       [  55,   65, 75,  85],
    'general':      [  25,   55, 65,  75],
    'alt':          [  25,   55, 65,  75]
  };
  return (m[diploma] || m.general)[col] ?? 0;
}

function avg(arr) {
  const v = arr.filter(x => x !== null && !isNaN(x));
  return v.length ? v.reduce((a,b)=>a+b,0)/v.length : null;
}

// Point range → display heat (no grade labels)
function ptClass(pts) {
  if (pts === null || isNaN(pts)) return 'pt-floor';
  if (pts >= 90) return 'pt-high';
  if (pts >= 75) return 'pt-mid';
  if (pts >= 55) return 'pt-low';
  return 'pt-floor';
}

// ── STATE ────────────────────────────────────────────────────
const state = {
  tab: 'students',
  band: 'gr48',
  whatif: { pct45: 30, pct65: 15, pctMT: 10 },
  students: {
    gr3: [
      {id:1, name:'Emma Rodriguez',   elaM:'above',      mathM:'above',      iread:true,  att:true,  wida:false, offTrack:false},
      {id:2, name:'Marcus Thompson',  elaM:'approaching', mathM:'approaching',iread:true,  att:true,  wida:true,  offTrack:true},
      {id:3, name:'Sofia Lopez',      elaM:'approaching', mathM:'below',      iread:false, att:false, wida:false, offTrack:false},
      {id:4, name:'Priya Nair',       elaM:'below',      mathM:'below',      iread:true,  att:true,  wida:false, offTrack:false},
      {id:5, name:'Destiny Williams', elaM:'below',      mathM:'below',      iread:false, att:false, wida:false, offTrack:false},
    ],
    gr48: [
      {id:1, name:'Carlos Mendez',    grade:7, elaM:'approaching', mathM:'approaching', elaSGP:1, mathSGP:0, att:true,  sci:true,  ss:true,  gradPlan:true,  advCW:false, wida:false},
      {id:2, name:'Jordan Brooks',    grade:8, elaM:'below',       mathM:'approaching', elaSGP:3, mathSGP:2, att:true,  sci:true,  ss:true,  gradPlan:false, advCW:true,  wida:false},
      {id:3, name:'Lily Chen',        grade:5, elaM:'above',       mathM:'above',       elaSGP:2, mathSGP:2, att:true,  sci:true,  ss:true,  gradPlan:false, advCW:false, wida:false},
      {id:4, name:'Devon Harris',     grade:6, elaM:'approaching', mathM:'below',       elaSGP:1, mathSGP:0, att:true,  sci:false, ss:false, gradPlan:false, advCW:false, wida:false},
      {id:5, name:'Priya Nair',       grade:7, elaM:'below',       mathM:'below',       elaSGP:0, mathSGP:0, att:false, sci:true,  ss:true,  gradPlan:true,  advCW:false, wida:false},
      {id:6, name:'Zoe Patterson',    grade:8, elaM:'above',       mathM:'approaching', elaSGP:2, mathSGP:1, att:true,  sci:true,  ss:true,  gradPlan:false, advCW:true,  wida:false},
    ],
    gr10: [
      {id:1, name:'Tyler Peters',     onTrack:'below', att:false, psat:false, bio:false, dualAP:false, advCTE:false, wida:false},
      {id:2, name:'Nina Vasquez',     onTrack:'at',    att:true,  psat:true,  bio:true,  dualAP:false, advCTE:false, wida:false},
      {id:3, name:'Maya Singh',       onTrack:'above', att:true,  psat:true,  bio:true,  dualAP:false, advCTE:false, wida:false},
      {id:4, name:'Brendan Cho',      onTrack:'at',    att:true,  psat:true,  bio:true,  dualAP:false, advCTE:false, wida:false},
      {id:5, name:'Fatima Al-Hassan', onTrack:'above', att:true,  psat:true,  bio:true,  dualAP:true,  advCTE:true,  wida:true},
    ],
    gr12: [
      {id:1, name:'Olivia Santos',    diploma:'honors-plus',  actMath:false, actELA:false, bio:false, usGov:false, att:false, ccCW:false, wbl:false, cred:false, wida:false},
      {id:2, name:'Ethan Walsh',      diploma:'core40-honors',actMath:true,  actELA:true,  bio:true,  usGov:true,  att:false, ccCW:false, wbl:false, cred:false, wida:false},
      {id:3, name:'Jasmine Davis',    diploma:'core40',       actMath:true,  actELA:true,  bio:false, usGov:true,  att:false, ccCW:false, wbl:false, cred:false, wida:false},
      {id:4, name:'Ryan Park',        diploma:'honors',       actMath:true,  actELA:true,  bio:true,  usGov:true,  att:false, ccCW:false, wbl:false, cred:false, wida:false},
    ]
  },
  nextId: {gr3:10, gr48:10, gr10:10, gr12:10}
};

// ── SCORE CALCULATORS ────────────────────────────────────────
function calcGr3(s) {
  const e = gr3Points(s.elaM, s.iread, s.att, s.wida, s.offTrack);
  const m = gr3Points(s.mathM, s.iread, s.att, s.wida, s.offTrack);
  return { elaP:e, mathP:m, score:(e+m)/2 };
}
function ngSSI(s) {
  let n=0;
  if(s.att) n++; if(s.sci) n++; if(s.ss) n++;
  if(s.grade===7 && s.gradPlan) n++;
  if(s.grade===8 && s.advCW) n++;
  if(s.wida) n++;
  return n;
}
function calcGr48(s) {
  const ng = ngSSI(s);
  const e = gr48Points(s.elaM, s.elaSGP, ng);
  const m = gr48Points(s.mathM, s.mathSGP, ng);
  return { elaP:e, mathP:m, score:(e+m)/2, ng };
}
function calcGr10(s) {
  let ssi=0;
  if(s.att) ssi++; if(s.psat) ssi++; if(s.bio) ssi++;
  if(s.dualAP) ssi++; if(s.advCTE) ssi++; if(s.wida) ssi++;
  return { pts: gr10Points(s.onTrack, ssi), ssi };
}
function calcGr12(s) {
  let ssi=0;
  if(s.actMath) ssi++; if(s.actELA) ssi++; if(s.bio) ssi++;
  if(s.usGov) ssi++; if(s.att) ssi++; if(s.ccCW) ssi++;
  if(s.wbl) ssi++; if(s.cred) ssi++; if(s.wida) ssi++;
  return { pts: gr12Points(s.diploma, ssi), ssi };
}
function bandAvg(band) {
  const ss = state.students[band];
  if (!ss.length) return null;
  const scores = ss.map(s => {
    if (band==='gr3')  return calcGr3(s).score;
    if (band==='gr48') return calcGr48(s).score;
    if (band==='gr10') return calcGr10(s).pts;
    if (band==='gr12') return calcGr12(s).pts;
  });
  return avg(scores);
}
function whatifAvg() {
  const ss = state.students.gr48;
  if (!ss.length) return null;
  const {pct45, pct65, pctMT} = state.whatif;
  const n = ss.length;
  const sorted = [...ss].map((s,i)=>({s,cur:calcGr48(s)})).sort((a,b)=>a.cur.score-b.cur.score);
  const nMT = Math.round(n*pctMT/100), nG65 = Math.round(n*pct65/100), nG45 = Math.round(n*pct45/100);
  const scores = sorted.map((item,rank) => {
    const s = item.s; const ng = ngSSI(s);
    let es = s.elaSGP, ms = s.mathSGP;
    if (es===0) { if(rank<nMT&&(s.elaM==='below'||s.elaM==='approaching')) es=3; else if(rank<nG65) es=2; else if(rank<nG45) es=1; }
    if (ms===0) { if(rank<nMT&&(s.mathM==='below'||s.mathM==='approaching')) ms=3; else if(rank<nG65) ms=2; else if(rank<nG45) ms=1; }
    return (gr48Points(s.elaM,es,ng)+gr48Points(s.mathM,ms,ng))/2;
  });
  return avg(scores);
}

// ── DOM HELPERS ──────────────────────────────────────────────
function h(tag, attrs, ...kids) {
  const el = document.createElement(tag);
  if (attrs) Object.entries(attrs).forEach(([k,v]) => {
    if (k==='class') el.className=v;
    else if (k==='style') el.style.cssText=v;
    else if (k.startsWith('on')) el.addEventListener(k.slice(2).toLowerCase(), v);
    else el.setAttribute(k,v);
  });
  kids.flat().forEach(c => { if(c==null) return; el.appendChild(typeof c==='string'||typeof c==='number' ? document.createTextNode(c) : c); });
  return el;
}

// ── RENDER ───────────────────────────────────────────────────
function render() {
  const app = document.getElementById('app');
  app.innerHTML = '';
  app.appendChild(buildTabs());
  app.appendChild(buildBandRow());
  app.appendChild(buildScoreStrip());
  if (state.band==='gr48') app.appendChild(buildWhatIf());
  app.appendChild(state.tab==='students' ? buildStudents() : buildSummary());
  app.appendChild(buildScaleRef());
}

const BANDS = [{id:'gr3',label:'Grade 3'},{id:'gr48',label:'Grades 4–8'},{id:'gr10',label:'Grade 10'},{id:'gr12',label:'Grade 12'}];

function buildTabs() {
  return h('div',{class:'tabs'},
    tb('students','👤 Students'), tb('summary','📊 School Summary')
  );
}
function tb(id,label) {
  const b = h('button',{class:'tab'+(state.tab===id?' active':'')},label);
  b.onclick = ()=>{ state.tab=id; render(); }; return b;
}
function buildBandRow() {
  const row = h('div',{class:'band-row'});
  BANDS.forEach(b => {
    const cnt = state.students[b.id].length;
    const btn = h('button',{class:'band-btn'+(state.band===b.id?' active':'')}, b.label);
    if (cnt) btn.appendChild(h('span',{class:'count-pill',style:'margin-left:7px;'},cnt+''));
    btn.onclick = ()=>{ state.band=b.id; render(); };
    row.appendChild(btn);
  });
  return row;
}
function buildScoreStrip() {
  const strip = h('div',{class:'score-strip'});
  BANDS.forEach(b => {
    const sc = bandAvg(b.id);
    const card = h('div',{class:'score-card'},
      h('div',{class:'sc-label'}, b.label+' — band average'),
      h('div',{class:'sc-value'}, sc!==null ? sc.toFixed(1) : '—'),
      h('div',{class:'sc-sub'}, sc!==null
        ? state.students[b.id].length+' students · avg of individual point totals'
        : 'No students entered yet')
    );
    strip.appendChild(card);
  });
  return strip;
}

// ── WHAT-IF ──────────────────────────────────────────────────
function buildWhatIf() {
  const wi = state.whatif;
  const base = bandAvg('gr48'), proj = whatifAvg();
  const diff = proj!==null&&base!==null ? proj-base : 0;
  return h('div',{class:'whatif-panel'},
    h('div',{class:'whatif-title'}, '📈 Growth What-If — Grades 4–8', h('span',{class:'whatif-tag'},'SGP arrives Sept')),
    h('div',{class:'whatif-sub'}, 'SGP data arrives in September. Estimate: if X% of students hit each growth threshold, what would your band average be?'),
    h('div',{class:'slider-row'},
      mkSlider('pct45','% of students SGP ≥ 45 (adds 1 SSI)',wi.pct45,0,100),
      mkSlider('pct65','% of students SGP ≥ 65 (adds 2 SSIs)',wi.pct65,0,100),
      mkSlider('pctMT','% Below/Approaching meeting growth target (adds 3 SSIs)',wi.pctMT,0,60)
    ),
    h('div',{class:'whatif-result'},
      h('div',{class:'wi-item'}, h('div',{class:'wi-label'},'Current (no SGP)'), h('div',{class:'wi-val'}, base!==null?base.toFixed(1):'—')),
      h('div',{class:'wi-arrow'},'→'),
      h('div',{class:'wi-item'}, h('div',{class:'wi-label'},'With growth'), h('div',{class:'wi-val',style:`color:${diff>=0?'var(--green)':'var(--red)'}`}, proj!==null?proj.toFixed(1):'—')),
      h('div',{class:'wi-item'}, h('div',{class:'wi-label'},'Change'), h('div',{class:'wi-val',style:`color:${diff>=0?'var(--green)':'var(--red)'}`}, (diff>=0?'+':'')+diff.toFixed(1)+' pts'))
    )
  );
}
function mkSlider(key,label,val,min,max) {
  const wrap = h('div',{class:'slider-group'});
  const lrow = h('div',{class:'slider-label'}, label, h('span',{},val+'%'));
  const sl = h('input',{type:'range',min,max,value:val,step:5});
  sl.oninput = e=>{ state.whatif[key]=+e.target.value; render(); };
  wrap.appendChild(lrow); wrap.appendChild(sl);
  wrap.appendChild(h('div',{class:'slider-hints'},h('span',{},'0%'),h('span',{},max+'%')));
  return wrap;
}

// ── STUDENT TABLE ────────────────────────────────────────────
function buildStudents() {
  const frag = document.createDocumentFragment();
  frag.appendChild(h('div',{class:'section-header'},
    h('div',{},
      h('div',{class:'section-title'}, bandLabel()+' — Students & Points'),
      h('div',{class:'section-sub'}, 'Each row is one student\'s point total. The band average is the sum of all these divided by student count.')
    ),
    addBtn()
  ));
  if (state.band==='gr3') frag.appendChild(h('div',{class:'note-banner'},'⚠️ <b>IREAD-3 is the gateway in Grade 3.</b> A student must pass IREAD before Attendance or other indicators add points. Score shown is (ELA pts + Math pts) ÷ 2.'));
  if (state.band==='gr48') frag.appendChild(h('div',{class:'note-banner'},'ℹ️ <b>SGP data is not yet available.</b> Set each student\'s SGP tier to "No SGP" for now, then update in September. Use the What-If sliders above to scenario-plan.'));
  frag.appendChild(buildTable());
  return frag;
}
function bandLabel() { return BANDS.find(b=>b.id===state.band)?.label||''; }
function addBtn() {
  const btn = h('button',{class:'add-student-btn'},'＋ Add Student');
  btn.onclick = () => {
    const id = state.nextId[state.band]++;
    const ss = state.students[state.band];
    if (state.band==='gr3')  ss.push({id,name:'New Student',elaM:'approaching',mathM:'approaching',iread:false,att:false,wida:false,offTrack:false});
    if (state.band==='gr48') ss.push({id,name:'New Student',grade:7,elaM:'approaching',mathM:'approaching',elaSGP:0,mathSGP:0,att:false,sci:false,ss:false,gradPlan:false,advCW:false,wida:false});
    if (state.band==='gr10') ss.push({id,name:'New Student',onTrack:'at',att:false,psat:false,bio:false,dualAP:false,advCTE:false,wida:false});
    if (state.band==='gr12') ss.push({id,name:'New Student',diploma:'core40',actMath:false,actELA:false,bio:false,usGov:false,att:false,ccCW:false,wbl:false,cred:false,wida:false});
    render();
  };
  return btn;
}
function buildTable() {
  const wrap = h('div',{class:'table-wrap'});
  const tbl = h('table',{});
  tbl.appendChild(buildThead());
  tbl.appendChild(buildTbody());
  wrap.appendChild(tbl); return wrap;
}
function buildThead() {
  const b = state.band;
  const ths =
    b==='gr3'  ? ['Student','ELA Mastery','Math Mastery','IREAD-3 ✓','Attend ≥94%','WIDA Growth','Off-Track Gr2?','ELA Pts','Math Pts','Student Score',''] :
    b==='gr48' ? ['Student','Grade','ELA Mastery','Math Mastery','ELA SGP','Math SGP','Attend','Sci EOC','SS EOC','Grad Plan (Gr7)','Adv CW (Gr8)','WIDA','Student Score',''] :
    b==='gr10' ? ['Student','On-Track Status','Attend (Gr9/10)','PSAT ≥910','Biology EOC','Dual/AP (2 cr)','Adv CTE (3 crs)','WIDA (Gr9/10)','SSI Count','Student Points',''] :
                 ['Student','Diploma Type','ACT Math','ACT ELA','Bio EOC','US Gov','Attend (11/12)','CC Coursework','WBL 150h','Credential','WIDA (11/12)','SSI Count','Student Points',''];
  return h('thead',{}, h('tr',{},...ths.map(t=>h('th',{},t))));
}
function buildTbody() {
  const tbody = h('tbody',{});
  const ss = state.students[state.band];
  if (!ss.length) {
    tbody.appendChild(h('tr',{},h('td',{colspan:14},h('div',{class:'empty-state'},h('div',{class:'es-icon'},'👤'),h('p',{},'No students yet. Click "+ Add Student" to begin.')))));
    return tbody;
  }
  ss.forEach((s,i) => tbody.appendChild(buildRow(s,i)));
  return tbody;
}
function buildRow(s,idx) {
  const b = state.band; const tr = h('tr',{});
  const ntd = h('td',{class:'cell-name'});
  const ni = h('input',{class:'cell-input',type:'text',value:s.name});
  ni.onchange = e=>{ s.name=e.target.value; };
  ntd.appendChild(ni); tr.appendChild(ntd);

  if (b==='gr3') {
    tr.appendChild(mastSel(s,'elaM')); tr.appendChild(mastSel(s,'mathM'));
    tr.appendChild(chk(s,'iread')); tr.appendChild(chk(s,'att')); tr.appendChild(chk(s,'wida')); tr.appendChild(chk(s,'offTrack'));
    const c = calcGr3(s);
    tr.appendChild(ptTd(c.elaP)); tr.appendChild(ptTd(c.mathP));
    tr.appendChild(scoreTd(c.score));
  } else if (b==='gr48') {
    tr.appendChild(gradeSel(s)); tr.appendChild(mastSel(s,'elaM')); tr.appendChild(mastSel(s,'mathM'));
    tr.appendChild(sgpSel(s,'elaSGP',s.elaM)); tr.appendChild(sgpSel(s,'mathSGP',s.mathM));
    tr.appendChild(chk(s,'att')); tr.appendChild(chk(s,'sci')); tr.appendChild(chk(s,'ss'));
    tr.appendChild(chkGrade(s,'gradPlan',7)); tr.appendChild(chkGrade(s,'advCW',8)); tr.appendChild(chk(s,'wida'));
    const c = calcGr48(s); tr.appendChild(scoreTd(c.score));
  } else if (b==='gr10') {
    tr.appendChild(otSel(s));
    tr.appendChild(chk(s,'att')); tr.appendChild(chk(s,'psat')); tr.appendChild(chk(s,'bio')); tr.appendChild(chk(s,'dualAP')); tr.appendChild(chk(s,'advCTE')); tr.appendChild(chk(s,'wida'));
    const c = calcGr10(s);
    tr.appendChild(h('td',{style:'text-align:center'},h('span',{class:'pt-badge '+ptClass(c.pts)},c.ssi+' SSI'+(c.ssi!==1?'s':''))));
    tr.appendChild(scoreTd(c.pts));
  } else if (b==='gr12') {
    tr.appendChild(diplSel(s));
    tr.appendChild(chk(s,'actMath')); tr.appendChild(chk(s,'actELA')); tr.appendChild(chk(s,'bio')); tr.appendChild(chk(s,'usGov')); tr.appendChild(chk(s,'att')); tr.appendChild(chk(s,'ccCW')); tr.appendChild(chk(s,'wbl')); tr.appendChild(chk(s,'cred')); tr.appendChild(chk(s,'wida'));
    const c = calcGr12(s);
    tr.appendChild(h('td',{style:'text-align:center'},h('span',{class:'pt-badge '+ptClass(c.pts)},c.ssi+' SSI'+(c.ssi!==1?'s':''))));
    tr.appendChild(scoreTd(c.pts));
  }
  const dtd = h('td',{}); const db = h('button',{class:'del-btn'},'✕');
  db.onclick = ()=>{ state.students[state.band].splice(idx,1); render(); };
  dtd.appendChild(db); tr.appendChild(dtd);
  return tr;
}
function mastSel(s,key) {
  const td = h('td',{}); const sel = h('select',{class:'cell-select'},
    h('option',{value:'above'},'At/Above'),h('option',{value:'approaching'},'Approaching'),h('option',{value:'below'},'Below'),
    h('option',{value:'iam-above'},'I AM At/Above'),h('option',{value:'iam-approx'},'I AM Approaching')
  );
  sel.value=s[key]; sel.onchange=e=>{ s[key]=e.target.value; render(); }; td.appendChild(sel); return td;
}
function sgpSel(s,key,mastery) {
  const td = h('td',{}); const sel = h('select',{class:'cell-select'},
    h('option',{value:'0'},'No SGP / <45'),h('option',{value:'1'},'≥45 (1 SSI)'),h('option',{value:'2'},'≥65 (2 SSIs)'),
    ...(mastery==='below'||mastery==='approaching' ? [h('option',{value:'3'},'Met Target (3 SSIs)')] : [])
  );
  sel.value=String(s[key]); sel.onchange=e=>{ s[key]=+e.target.value; render(); }; td.appendChild(sel); return td;
}
function gradeSel(s) {
  const td = h('td',{}); const sel = h('select',{class:'cell-select'});
  [4,5,6,7,8].forEach(g=>sel.appendChild(h('option',{value:g},'Gr '+g)));
  sel.value=s.grade; sel.onchange=e=>{ s.grade=+e.target.value; render(); }; td.appendChild(sel); return td;
}
function otSel(s) {
  const td = h('td',{}); const sel = h('select',{class:'cell-select'},
    h('option',{value:'above'},'Above (14+ cr)'),h('option',{value:'at'},'At (10–13 cr)'),h('option',{value:'below'},'Below (<10 cr)')
  );
  sel.value=s.onTrack; sel.onchange=e=>{ s.onTrack=e.target.value; render(); }; td.appendChild(sel); return td;
}
function diplSel(s) {
  const td = h('td',{}); const sel = h('select',{class:'cell-select'},
    h('option',{value:'honors-plus'},'Honors Plus Seal'),h('option',{value:'honors'},'Honors Seal'),
    h('option',{value:'core40-honors'},'Core 40 w/ Honors'),h('option',{value:'core40'},'Core 40'),
    h('option',{value:'general'},'General Diploma'),h('option',{value:'alt'},'Alt Diploma')
  );
  sel.value=s.diploma; sel.onchange=e=>{ s.diploma=e.target.value; render(); }; td.appendChild(sel); return td;
}
function chk(s,key) {
  const td = h('td',{style:'text-align:center'}); const cb = h('input',{type:'checkbox',class:'ssi-check'});
  cb.checked=!!s[key]; cb.onchange=e=>{ s[key]=e.target.checked; render(); }; td.appendChild(cb); return td;
}
function chkGrade(s,key,req) {
  const td = h('td',{style:'text-align:center'});
  if (s.grade===req) { const cb=h('input',{type:'checkbox',class:'ssi-check'}); cb.checked=!!s[key]; cb.onchange=e=>{ s[key]=e.target.checked; render(); }; td.appendChild(cb); }
  else td.appendChild(h('span',{style:'color:#BCC5D8;font-size:11px;'},'n/a'));
  return td;
}
function ptTd(pts) { return h('td',{},h('span',{class:'pt-badge '+ptClass(pts)},pts)); }
function scoreTd(sc) {
  const rounded = Math.round(sc*10)/10;
  return h('td',{},h('span',{class:'pt-badge '+ptClass(sc),style:'font-size:15px;min-width:54px;'},rounded.toFixed(1)));
}

// ── SUMMARY ──────────────────────────────────────────────────
function buildSummary() {
  const frag = document.createDocumentFragment();
  frag.appendChild(h('div',{class:'section-header'},
    h('div',{},
      h('div',{class:'section-title'},bandLabel()+' — Point Distribution'),
      h('div',{class:'section-sub'},'Grouped by point ranges. Your school determines what these mean.')
    )
  ));
  const grid = h('div',{class:'summary-grid'});
  grid.appendChild(buildDistCard());
  grid.appendChild(buildLowPointsCard());
  frag.appendChild(grid);
  frag.appendChild(buildBandCard());
  return frag;
}

function getScores() {
  const b=state.band, ss=state.students[b];
  if(b==='gr3')  return ss.map(s=>calcGr3(s).score);
  if(b==='gr48') return ss.map(s=>calcGr48(s).score);
  if(b==='gr10') return ss.map(s=>calcGr10(s).pts);
  if(b==='gr12') return ss.map(s=>calcGr12(s).pts);
  return [];
}

function buildDistCard() {
  const scores = getScores();
  // Bucket by point ranges — labeled as point ranges, not grades
  const buckets = [
    {label:'90–100 pts', min:90, max:100, color:'var(--green)'},
    {label:'75–89 pts',  min:75, max:89,  color:'var(--blue)'},
    {label:'55–74 pts',  min:55, max:74,  color:'var(--amber)'},
    {label:'1–54 pts',   min:1,  max:54,  color:'#E07000'},
    {label:'0 pts',      min:0,  max:0,   color:'var(--red)'},
  ];
  buckets.forEach(bk => { bk.count = scores.filter(sc => sc >= bk.min && sc <= bk.max).length; });
  const total = scores.length || 1;
  const schoolAvg = avg(scores);

  const card = h('div',{class:'summary-card'},
    h('h3',{},'Point Distribution — '+bandLabel())
  );
  const bar = h('div',{class:'dist-bar'});
  buckets.forEach(bk => {
    if(!bk.count) return;
    const seg = h('div',{class:'db-seg',style:`flex:${bk.count};background:${bk.color};`});
    seg.title = bk.label+': '+bk.count+' students'; bar.appendChild(seg);
  });
  card.appendChild(bar);
  const leg = h('div',{class:'dist-legend'});
  buckets.forEach(bk => {
    if(!bk.count) return;
    leg.appendChild(h('div',{class:'dl-item'},
      h('div',{class:'dl-dot',style:`background:${bk.color}`}),
      bk.label+': '+bk.count+' ('+Math.round(bk.count/total*100)+'%)'
    ));
  });
  card.appendChild(leg);
  if (schoolAvg!==null) {
    card.appendChild(h('div',{style:'margin-top:14px;padding:10px 14px;background:var(--surface);border-radius:8px;'},
      h('div',{style:'font-size:11px;font-weight:600;text-transform:uppercase;letter-spacing:.04em;color:var(--muted);margin-bottom:4px;'},'Band Average (sum of student points ÷ students)'),
      h('div',{style:'font-size:30px;font-weight:700;font-family:"DM Mono",monospace;color:var(--navy);'}, schoolAvg.toFixed(1),' pts')
    ));
  }
  return card;
}

function buildLowPointsCard() {
  const ss = state.students[state.band];
  let items = [];
  if(state.band==='gr3')  items = ss.map(s=>{ const c=calcGr3(s);  return {name:s.name, pts:c.score, why:why3(s)}; });
  if(state.band==='gr48') items = ss.map(s=>{ const c=calcGr48(s); return {name:s.name, pts:c.score, why:why48(s)}; });
  if(state.band==='gr10') items = ss.map(s=>{ const c=calcGr10(s); return {name:s.name, pts:c.pts,   why:why10(s)}; });
  if(state.band==='gr12') items = ss.map(s=>{ const c=calcGr12(s); return {name:s.name, pts:c.pts,   why:why12(s)}; });
  const low = items.filter(i=>i.pts<65).sort((a,b)=>a.pts-b.pts);

  const card = h('div',{class:'summary-card'}, h('h3',{},'⚠️ Students Below 65 Points'));
  if (!low.length) {
    card.appendChild(h('div',{style:'padding:20px;text-align:center;color:var(--green);font-weight:600;font-size:13px;'},'✅ All students are at 65 points or above.'));
    return card;
  }
  const list = h('div',{class:'risk-list'});
  low.forEach(item => {
    list.appendChild(h('div',{class:'risk-item'},
      h('div',{class:'ri-name'},item.name),
      h('div',{},h('div',{class:'ri-pts'},item.pts.toFixed(0)),h('div',{class:'ri-pts-label'},'pts')),
      h('div',{class:'ri-why'},item.why)
    ));
  });
  card.appendChild(list);
  return card;
}

function buildBandCard() {
  const card = h('div',{class:'summary-card'},h('h3',{},'All Grade Bands — Average Points'));
  const wrap = h('div',{class:'band-breakdown'});
  const colors = {gr3:'#0B1F45',gr48:'#1A5EBF',gr10:'#1A7F54',gr12:'#C47800'};
  BANDS.forEach(b=>{
    if(!state.students[b.id].length) return;
    const sc = bandAvg(b.id);
    const pct = sc!==null ? Math.max(sc,2) : 2;
    wrap.appendChild(h('div',{class:'bb-row'},
      h('div',{class:'bb-label'},b.label),
      h('div',{class:'bb-bar-wrap'},h('div',{class:'bb-bar',style:`width:${pct}%;background:${colors[b.id]};`},h('span',{},sc!==null?sc.toFixed(1):'—'))),
      h('div',{class:'bb-pts'},sc!==null?sc.toFixed(1):'—')
    ));
  });
  card.appendChild(wrap); return card;
}

function why3(s)  { if(!s.iread) return 'Did not pass IREAD-3 — gateway not met'; if(s.elaM==='below'||s.mathM==='below') return 'Below Expectations in ELA or Math'; return 'Limited SSIs'; }
function why48(s) { if(s.elaM==='below'&&s.mathM==='below'&&s.elaSGP===0&&s.mathSGP===0) return 'Below Expectations, no SGP yet'; if(s.elaSGP===0&&s.mathSGP===0) return 'No growth data yet — revisit in September'; return 'Below Expectations, limited SSIs'; }
function why10(s) { if(s.onTrack==='below') return 'Below on-track status (<10 credits)'; return 'At Expectations, no SSIs earned'; }
function why12(s) { const c=calcGr12(s); if(c.ssi<2&&(s.diploma==='honors-plus'||s.diploma==='honors')) return 'Honors seal requires 2+ SSIs to earn any points'; return 'Low diploma/SSI combination'; }

// ── SCALE REFERENCE (bottom, plain, no emphasis) ─────────────
function buildScaleRef() {
  return h('div',{class:'scale-ref'},
    h('strong',{},'Point scale reference (511 IAC 6.2-12): '),
    '85–100 = A · 75–84.99 = B · 65–74.99 = C · 55–64.99 = D · 0–54.99 = F. ',
    'This tool reports points only. Your school converts to categories.'
  );
}

render();
</script>
</body>
</html>
