<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Duke's Daily Mean Reversion Scanner</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0a0c0f;
  --surface: #111318;
  --surface2: #181c23;
  --border: rgba(255,255,255,0.07);
  --border2: rgba(255,255,255,0.13);
  --accent: #00ff88;
  --accent2: #00ccff;
  --danger: #ff4757;
  --warning: #ffa502;
  --text: #e8eaf0;
  --muted: #6b7280;
  --mono: 'Space Mono', monospace;
  --sans: 'Syne', sans-serif;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { background: var(--bg); color: var(--text); font-family: var(--sans); min-height: 100vh; }
body { max-width: 980px; margin: 0 auto; padding: 2rem 1.5rem 4rem; }

.header { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 2rem; flex-wrap: wrap; gap: 1rem; }
.title { font-size: 24px; font-weight: 800; letter-spacing: -0.5px; color: #fff; }
.subtitle { font-size: 11px; font-family: var(--mono); color: var(--muted); margin-top: 4px; }
.date-block { font-family: var(--mono); font-size: 11px; color: var(--muted); text-align: right; line-height: 1.8; }

.run-btn {
  width: 100%; display: flex; align-items: center; justify-content: center; gap: 10px;
  background: var(--accent); color: #000; border: none; border-radius: 10px;
  padding: 18px 24px; font-family: var(--sans); font-size: 16px; font-weight: 800;
  cursor: pointer; letter-spacing: 0.02em; transition: all 0.18s; margin-bottom: 1.5rem;
}
.run-btn:hover:not(:disabled) { background: #00ffaa; transform: translateY(-1px); }
.run-btn:disabled { background: var(--surface2); color: var(--muted); cursor: not-allowed; border: 1px solid var(--border2); }
.spin { display: inline-block; animation: spin 1s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }

.progress-box { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 1.25rem 1.5rem; margin-bottom: 1.5rem; display: none; }
.progress-title { font-family: var(--mono); font-size: 10px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 1rem; }
.steps { display: flex; flex-direction: column; gap: 10px; }
.step { display: flex; align-items: center; gap: 10px; font-family: var(--mono); font-size: 11px; }
.si { width: 22px; height: 22px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 10px; flex-shrink: 0; transition: all 0.3s; }
.si.pending { background: var(--surface2); color: var(--muted); border: 1px solid var(--border); }
.si.active  { background: rgba(0,204,255,0.15); color: var(--accent2); border: 1px solid rgba(0,204,255,0.3); animation: pulse 0.8s infinite; }
.si.done    { background: rgba(0,255,136,0.15); color: var(--accent); border: 1px solid rgba(0,255,136,0.3); }
.si.error   { background: rgba(255,71,87,0.15); color: var(--danger); border: 1px solid rgba(255,71,87,0.3); }
.st.pending { color: var(--muted); }
.st.active  { color: var(--text); }
.st.done    { color: var(--accent); }
.st.error   { color: var(--danger); }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.3} }

.search-log { background: var(--surface2); border-radius: 8px; padding: 10px 14px; margin-top: 12px; font-family: var(--mono); font-size: 10px; color: var(--muted); line-height: 1.9; max-height: 100px; overflow-y: auto; display: none; }

.tab-row { display: flex; gap: 6px; margin-bottom: 1.5rem; }
.tab-btn { padding: 6px 16px; border-radius: 99px; font-family: var(--mono); font-size: 11px; cursor: pointer; border: 1px solid var(--border); background: transparent; color: var(--muted); transition: all 0.15s; }
.tab-btn.active { background: var(--accent); color: #000; border-color: var(--accent); font-weight: 700; }
.tab-btn:hover:not(.active) { border-color: var(--border2); color: var(--text); }

.output-area { display: none; }
.output-area.visible { display: block; }

.sec-label { font-family: var(--mono); font-size: 10px; color: var(--muted); letter-spacing: 0.12em; text-transform: uppercase; border-left: 2px solid var(--accent); padding-left: 10px; margin: 1.5rem 0 1rem; }

.regime-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px,1fr)); gap: 10px; margin-bottom: 1rem; }
.rp { background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 12px 14px; }
.rl { font-family: var(--mono); font-size: 9px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 5px; }
.rv { font-size: 13px; font-weight: 600; }
.rs { font-size: 10px; color: var(--muted); margin-top: 3px; font-family: var(--mono); }
.rv.green  { color: var(--accent); }
.rv.red    { color: var(--danger); }
.rv.yellow { color: var(--warning); }
.rv.blue   { color: var(--accent2); }

.verdict-bar { background: rgba(0,255,136,0.06); border: 1px solid rgba(0,255,136,0.15); border-radius: 8px; padding: 10px 14px; margin-bottom: 1rem; font-size: 12px; color: var(--accent); font-family: var(--mono); }

.stock-card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 1.25rem 1.5rem; margin-bottom: 12px; position: relative; overflow: hidden; transition: border-color 0.18s; }
.stock-card:hover { border-color: var(--border2); }
.stock-card::before { content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 3px; }
.stock-card.r1::before { background: var(--accent); }
.stock-card.r2::before { background: var(--accent2); }
.stock-card.r3::before { background: var(--warning); }
.stock-card.rn::before { background: var(--muted); }

.card-top { display: flex; align-items: flex-start; justify-content: space-between; gap: 12px; margin-bottom: 12px; }
.ticker-wrap { display: flex; align-items: center; gap: 10px; }
.rank-num { font-family: var(--mono); font-size: 11px; color: var(--muted); width: 20px; }
.ticker { font-size: 22px; font-weight: 800; color: #fff; letter-spacing: -0.5px; }
.co-name { font-size: 11px; color: var(--muted); margin-top: 2px; }
.score-wrap { text-align: right; }
.score-big { font-size: 28px; font-weight: 800; font-family: var(--mono); }
.score-big.high { color: var(--accent); }
.score-big.mid  { color: var(--warning); }
.score-sub { font-size: 9px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.08em; font-family: var(--mono); }

.live-badge { display: inline-block; padding: 1px 6px; border-radius: 99px; font-size: 9px; font-weight: 700; font-family: var(--mono); background: rgba(0,255,136,0.12); color: var(--accent); border: 1px solid rgba(0,255,136,0.25); margin-left: 6px; vertical-align: middle; }
.ytd-badge  { display: inline-block; padding: 1px 6px; border-radius: 99px; font-size: 9px; font-weight: 700; font-family: var(--mono); background: rgba(255,165,2,0.12); color: var(--warning); border: 1px solid rgba(255,165,2,0.25); margin-left: 4px; vertical-align: middle; }

.pill-row { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 10px; }
.pill  { padding: 3px 9px; border-radius: 99px; font-size: 11px; font-weight: 600; font-family: var(--mono); }
.p-drop { background: rgba(255,71,87,0.15); color: var(--danger); border: 1px solid rgba(255,71,87,0.25); }
.p-cat  { background: rgba(0,204,255,0.1);  color: var(--accent2); border: 1px solid rgba(0,204,255,0.2); }
.p-r3   { background: rgba(0,255,136,0.1);  color: var(--accent);  border: 1px solid rgba(0,255,136,0.2); }
.p-r2   { background: rgba(255,165,2,0.1);  color: var(--warning); border: 1px solid rgba(255,165,2,0.2); }
.p-low  { background: rgba(0,255,136,0.08); color: var(--accent);  border: 1px solid rgba(0,255,136,0.15); }
.p-med  { background: rgba(255,165,2,0.08); color: var(--warning); border: 1px solid rgba(255,165,2,0.15); }
.p-high { background: rgba(255,71,87,0.08); color: var(--danger);  border: 1px solid rgba(255,71,87,0.15); }

.levels-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 8px; margin-bottom: 8px; }
.level-box   { background: var(--surface2); border-radius: 6px; padding: 8px 10px; }
.level-label { font-family: var(--mono); font-size: 9px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.07em; margin-bottom: 4px; }
.level-val   { font-family: var(--mono); font-size: 13px; font-weight: 700; color: #fff; }
.level-val.red   { color: var(--danger); }
.level-val.green { color: var(--accent); }

.rr-row { background: var(--surface2); border-radius: 6px; padding: 8px 12px; margin-bottom: 10px; display: flex; gap: 20px; flex-wrap: wrap; }
.rr-val { font-family: var(--mono); font-size: 14px; font-weight: 700; color: var(--accent); }

.tech-notes { font-size: 12px; color: var(--muted); line-height: 1.75; border-top: 1px solid var(--border); padding-top: 10px; }
.tech-notes strong { color: var(--text); }

.excl-box   { background: rgba(255,71,87,0.05); border: 1px solid rgba(255,71,87,0.2); border-radius: 8px; padding: 1rem 1.25rem; margin-top: 1.5rem; }
.excl-title { font-family: var(--mono); font-size: 10px; color: var(--danger); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 8px; }
.excl-item  { font-size: 12px; color: var(--muted); margin-bottom: 4px; padding-left: 14px; position: relative; line-height: 1.6; }
.excl-item::before { content: '✕'; position: absolute; left: 0; color: var(--danger); font-size: 9px; top: 3px; }

.summary-box { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 1.25rem; margin-top: 1rem; font-size: 13px; color: var(--muted); line-height: 1.9; }
.summary-box strong { color: var(--text); }

.warn-box  { background: rgba(255,165,2,0.08); border: 1px solid rgba(255,165,2,0.25); border-radius: 8px; padding: 1rem 1.25rem; font-family: var(--mono); font-size: 12px; color: var(--warning); }
.error-box { background: rgba(255,71,87,0.08); border: 1px solid rgba(255,71,87,0.3); border-radius: 8px; padding: 1.25rem; color: var(--danger); font-family: var(--mono); font-size: 12px; line-height: 1.8; white-space: pre-wrap; }

.last-run { font-family: var(--mono); font-size: 10px; color: var(--muted); text-align: center; padding: 6px; margin-bottom: 1rem; display: none; }
.disclaimer { font-family: var(--mono); font-size: 10px; color: var(--muted); line-height: 1.8; margin-top: 2rem; border-top: 1px solid var(--border); padding-top: 1rem; }

.history-box { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 1.25rem; }
.stat-grid   { display: grid; grid-template-columns: repeat(auto-fit, minmax(110px,1fr)); gap: 8px; margin-bottom: 1rem; }
.stat-card   { background: var(--surface2); border-radius: 8px; padding: 12px; text-align: center; }
.stat-num    { font-family: var(--mono); font-size: 22px; font-weight: 700; color: #fff; }
.stat-num.g  { color: var(--accent); }
.stat-lbl    { font-size: 10px; color: var(--muted); margin-top: 3px; }
</style>
</head>
<body>

<div class="header">
  <div>
    <div class="title">DUKE'S <span style="color:var(--accent)">MEAN REVERSION</span> SCANNER</div>
    <div class="subtitle">// CLAUDE SONNET 4 + LIVE WEB SEARCH — NETLIFY EDITION</div>
  </div>
  <div class="date-block" id="datebox"></div>
</div>

<button class="run-btn" id="runBtn" onclick="startScan()">▶ RUN TODAY'S SCAN</button>

<div class="last-run" id="lastRun"></div>

<div class="tab-row">
  <button class="tab-btn active" id="tb-scan"    onclick="setTab('scan')">Daily Scan</button>
  <button class="tab-btn"        id="tb-history" onclick="setTab('history')">History</button>
  <button class="tab-btn"        id="tb-method"  onclick="setTab('method')">Methodology</button>
</div>

<!-- SCAN TAB -->
<div id="tab-scan">
  <div class="progress-box" id="progressBox">
    <div class="progress-title">// LIVE SCAN IN PROGRESS</div>
    <div class="steps">
      <div class="step"><div class="si pending" id="si0">1</div><div class="st pending" id="st0">Connecting to scanner...</div></div>
      <div class="step"><div class="si pending" id="si1">2</div><div class="st pending" id="st1">Claude searching live market data...</div></div>
      <div class="step"><div class="si pending" id="si2">3</div><div class="st pending" id="st2">Identifying today's biggest movers...</div></div>
      <div class="step"><div class="si pending" id="si3">4</div><div class="st pending" id="st3">Researching catalysts and volume...</div></div>
      <div class="step"><div class="si pending" id="si4">5</div><div class="st pending" id="st4">Scoring and ranking candidates...</div></div>
      <div class="step"><div class="si pending" id="si5">6</div><div class="st pending" id="st5">Rendering report...</div></div>
    </div>
    <div class="search-log" id="searchLog"></div>
  </div>
  <div class="output-area" id="outputArea"></div>
  <div class="disclaimer">⚠ FOR EDUCATIONAL USE ONLY. Not financial advice. All levels based on Claude's live web search. Verify independently before any trade. Past accuracy does not guarantee future results.</div>
</div>

<!-- HISTORY TAB -->
<div id="tab-history" style="display:none">
  <div class="history-box">
    <div class="sec-label" style="margin-top:0">Scan history</div>
    <div class="stat-grid">
      <div class="stat-card"><div class="stat-num g" id="h-total">0</div><div class="stat-lbl">Scans Run</div></div>
      <div class="stat-card"><div class="stat-num"   id="h-cands">0</div><div class="stat-lbl">Total Candidates</div></div>
      <div class="stat-card"><div class="stat-num"   id="h-avg">—</div><div class="stat-lbl">Avg Per Day</div></div>
    </div>
    <div id="historyList" style="font-family:var(--mono);font-size:11px;color:var(--muted);line-height:2.4;"></div>
  </div>
</div>

<!-- METHODOLOGY TAB -->
<div id="tab-method" style="display:none">
  <div class="sec-label" style="margin-top:0">Scoring model</div>
  <div style="font-family:var(--mono);font-size:11px;color:var(--muted);line-height:2.6;">
    <div>Recoverability (fundamental momentum) ........... <span style="color:var(--accent)">30%</span></div>
    <div>Trend health + structural integrity .............. <span style="color:var(--accent)">25%</span></div>
    <div>Macro regime fit .................................. <span style="color:var(--accent)">15%</span></div>
    <div>Technical exhaustion signals ...................... <span style="color:var(--accent)">15%</span></div>
    <div>Volume capitulation quality ....................... <span style="color:var(--accent)">10%</span></div>
    <div>Risk/reward ratio ................................. <span style="color:var(--accent)">5%</span></div>
  </div>
  <div class="sec-label">Hard exclusions</div>
  <div style="font-family:var(--mono);font-size:11px;color:var(--muted);line-height:2.4;">
    <div>Drop &gt;15% single session (non-crash)</div>
    <div>Down &gt;40% in last 30 days</div>
    <div>Earnings within next 3 trading days</div>
    <div>Market cap below $1B</div>
    <div>Avg daily volume below 1M shares</div>
    <div>Structural breakdown — fraud, dilution, existential risk</div>
    <div>Dividend suspension + guidance cut simultaneously</div>
    <div>Risk/reward ratio below 2:1</div>
  </div>
  <div class="sec-label">How it works</div>
  <div style="font-size:13px;color:var(--muted);line-height:1.9;">
    <p style="margin-bottom:0.75rem;">Claude Sonnet 4 with live web search searches the internet in real time for today's market data — SPY/QQQ/VIX levels, biggest movers, earnings catalysts, volume spikes — then scores every candidate using the model above.</p>
    <p style="margin-bottom:0.75rem;">The Netlify server-side function handles the API call, which means no CORS restrictions, no browser blocks, and no API keys exposed in your browser.</p>
    <p>Report auto-adapts to market conditions. Quiet days lower the threshold slightly and flag setups as lower conviction. High-volatility days only show the cleanest setups.</p>
  </div>
</div>

<script>
function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }

function updateDate() {
  const now = new Date();
  document.getElementById('datebox').innerHTML =
    `<span style="color:var(--accent)">▶</span> NETLIFY + CLAUDE<br>` +
    now.toLocaleDateString('en-US',{weekday:'short',month:'short',day:'numeric',year:'numeric'}) +
    '<br>' + now.toLocaleTimeString('en-US',{hour:'2-digit',minute:'2-digit'}) + ' ET';
}
updateDate();
setInterval(updateDate, 60000);

function setTab(t) {
  ['scan','history','method'].forEach(id => {
    document.getElementById('tab-'+id).style.display = id===t?'block':'none';
    document.getElementById('tb-'+id).classList.toggle('active', id===t);
  });
  if (t==='history') renderHistory();
}

function setStep(i, state, text) {
  const icon = document.getElementById('si'+i);
  const txt  = document.getElementById('st'+i);
  if (!icon||!txt) return;
  icon.className = 'si '+state;
  icon.textContent = state==='done'?'✓':state==='error'?'✗':(i+1);
  txt.className = 'st '+state;
  if (text) txt.textContent = text;
}

async function startScan() {
  const btn = document.getElementById('runBtn');
  btn.disabled = true;
  btn.innerHTML = '<span class="spin">◌</span>&nbsp; SCANNING MARKETS...';

  document.getElementById('progressBox').style.display = 'block';
  document.getElementById('outputArea').classList.remove('visible');
  document.getElementById('outputArea').innerHTML = '';
  document.getElementById('searchLog').style.display = 'none';
  document.getElementById('searchLog').textContent = '';
  for (let i=0;i<6;i++) setStep(i,'pending');

  setStep(0,'active','Connecting to scanner...');
  await sleep(300);
  setStep(0,'done','Connected to Netlify function ✓');

  setStep(1,'active','Claude searching live market data (this takes 20–40 seconds)...');

  try {
    // Call our Netlify function — no CORS, no browser blocks
    const res = await fetch('/.netlify/functions/scan', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' }
    });

    if (!res.ok) {
      const errData = await res.json();
      throw new Error(errData.error || `Server error ${res.status}`);
    }

    const data = await res.json();

    if (data.error) throw new Error(data.error);

    // Show what Claude searched
    if (data.searchQueries && data.searchQueries.length) {
      const sl = document.getElementById('searchLog');
      sl.style.display = 'block';
      sl.textContent = 'Web searches performed:\n' + data.searchQueries.map(q => '🔍 ' + q).join('\n');
    }

    setStep(1,'done',`Market data retrieved — ${data.searchCount} web search${data.searchCount!==1?'es':''} ✓`);
    setStep(2,'done','Movers identified ✓');
    setStep(3,'done','Catalysts researched ✓');
    setStep(4,'active','Scoring candidates...');
    await sleep(400);
    setStep(4,'done','Candidates scored and ranked ✓');
    setStep(5,'active','Rendering report...');
    await sleep(300);

    const candidateCount = (data.report.match(/### RANK/gi)||[]).length;
    saveHistory(candidateCount, data.searchCount||0);

    const lr = document.getElementById('lastRun');
    lr.style.display = 'block';
    lr.textContent = `Last scan: ${new Date().toLocaleString()} — ${candidateCount} candidates — ${data.searchCount} web searches`;

    setStep(5,'done','Report ready ✓');
    await sleep(400);
    document.getElementById('progressBox').style.display = 'none';
    renderReport(data.report);

  } catch(err) {
    for (let i=0;i<6;i++) {
      if (document.getElementById('si'+i).classList.contains('active')) {
        setStep(i,'error','Failed — see error below');
      }
    }
    document.getElementById('outputArea').classList.add('visible');
    document.getElementById('outputArea').innerHTML =
      `<div class="error-box">⚠ SCAN ERROR\n\n${err.message}\n\nIf this keeps happening, check that your ANTHROPIC_API_KEY is set correctly in Netlify → Site Settings → Environment Variables.</div>`;
  }

  btn.disabled = false;
  btn.innerHTML = '▶ RUN TODAY\'S SCAN';
}

function renderReport(text) {
  const output = document.getElementById('outputArea');
  output.classList.add('visible');

  const lines = text.split('\n');
  let html='', section='';
  let candidates=[], currentC=null;
  let excludedItems=[], summaryLines=[], regimeLines=[], verdictLines=[];

  function pushC() { if(currentC){candidates.push(currentC);currentC=null;} }

  for (const rawLine of lines) {
    const line = rawLine.trim();
    if (!line) continue;
    if      (line.startsWith('## MARKET REGIME'))  { pushC(); section='regime'; }
    else if (line.startsWith('## REGIME VERDICT')) { pushC(); section='verdict'; }
    else if (line.startsWith('## QUALIFIED'))      { pushC(); section='candidates'; }
    else if (line.startsWith('## EXCLUDED'))       { pushC(); section='excluded'; }
    else if (line.startsWith('## SCAN SUMMARY'))   { pushC(); section='summary'; }
    else if (line.startsWith('### RANK') && section==='candidates') {
      pushC();
      const rM=line.match(/RANK\s+(\d+)/i), tM=line.match(/—\s*([A-Z]+)\s*—/), sM=line.match(/Score:\s*(\d+)/i);
      currentC={rank:rM?parseInt(rM[1]):candidates.length+1, ticker:tM?tM[1]:'', score:sM?parseInt(sM[1]):0, f:{}};
    } else if (currentC && section==='candidates') {
      const FIELDS=['COMPANY','DROP','CATALYST','RECOVERABILITY','RSI','ENTRY ZONE','STOP-LOSS',
        'TARGET 1-5D','RISK/REWARD','RISK RATING','YTD STATUS','VOLUME NOTE','TECH NOTES','THESIS'];
      for (const f of FIELDS) {
        if (line.toUpperCase().startsWith(f+':')) { currentC.f[f]=line.substring(f.length+1).trim(); break; }
      }
    } else if (section==='regime'  && line.includes(':')) regimeLines.push(line);
    else if (section==='verdict')   verdictLines.push(line);
    else if (section==='excluded')  excludedItems.push(line.replace(/^[-•*]\s*/,''));
    else if (section==='summary')   summaryLines.push(line);
  }
  pushC();

  // REGIME
  if (regimeLines.length) {
    html+=`<div class="sec-label" style="margin-top:0">Live market regime — Claude web search</div><div class="regime-grid">`;
    regimeLines.forEach(rl=>{
      const ci=rl.indexOf(':'); if(ci===-1)return;
      const k=rl.substring(0,ci).replace(/[#*]/g,'').trim(), v=rl.substring(ci+1).trim();
      const [main,...notes]=v.split('—'), lc=main.toLowerCase();
      const cls=(lc.includes('bullish')||lc.includes('risk-on')||lc.includes(' low'))?'green'
        :(lc.includes('bearish')||lc.includes('risk-off'))?'red'
        :(lc.includes('neutral')||lc.includes('mixed')||lc.includes('elevated'))?'yellow':'blue';
      html+=`<div class="rp"><div class="rl">${k}</div><div class="rv ${cls}">${main.trim()}</div>${notes.length?'<div class="rs">'+notes.join('—').trim()+'</div>':''}</div>`;
    });
    html+='</div>';
  }

  if (verdictLines.length) html+=`<div class="verdict-bar">⬡ ${verdictLines.join(' ')}</div>`;

  // CANDIDATES
  if (candidates.length) {
    html+=`<div class="sec-label">Qualified bounce candidates <span style="color:var(--accent);font-size:10px">● LIVE WEB SEARCH</span></div>`;
    candidates.forEach(c=>{
      const f=c.f;
      const rC=c.rank===1?'r1':c.rank===2?'r2':c.rank===3?'r3':'rn';
      const sC=c.score>=78?'high':'mid';
      const recN=f['RECOVERABILITY']?.charAt(0)||'?', recC=recN==='3'?'p-r3':'p-r2';
      const rS=f['RISK RATING']||'';
      const rC2=rS.toLowerCase().includes('low')?'p-low':rS.toLowerCase().includes('high')?'p-high':'p-med';
      const isYtd=f['YTD STATUS']?.includes('DAMAGED');
      html+=`<div class="stock-card ${rC}">
        <div class="card-top">
          <div class="ticker-wrap">
            <div class="rank-num">#${c.rank}</div>
            <div>
              <div class="ticker">${c.ticker}<span class="live-badge">LIVE</span>${isYtd?'<span class="ytd-badge">⚠ YTD</span>':''}</div>
              <div class="co-name">${f['COMPANY']||''}</div>
            </div>
          </div>
          <div class="score-wrap"><div class="score-big ${sC}">${c.score}</div><div class="score-sub">/ 100</div></div>
        </div>
        <div class="pill-row">
          ${f['DROP']?`<span class="pill p-drop">↓ ${f['DROP']}</span>`:''}
          ${f['CATALYST']?`<span class="pill p-cat">${f['CATALYST']}</span>`:''}
          ${f['RECOVERABILITY']?`<span class="pill ${recC}">REC: ${recN}</span>`:''}
          ${rS?`<span class="pill ${rC2}">${rS}</span>`:''}
        </div>
        <div class="levels-grid">
          <div class="level-box"><div class="level-label">Entry zone</div><div class="level-val">${f['ENTRY ZONE']||'—'}</div></div>
          <div class="level-box"><div class="level-label">Stop-loss</div><div class="level-val red">${f['STOP-LOSS']||'—'}</div></div>
          <div class="level-box"><div class="level-label">Target 1–5D</div><div class="level-val green">${f['TARGET 1-5D']||'—'}</div></div>
        </div>
        ${f['RISK/REWARD']?`<div class="rr-row">
          <div><div class="level-label">Risk / Reward</div><div class="rr-val">${f['RISK/REWARD']} ✓</div></div>
          ${f['VOLUME NOTE']?`<div><div class="level-label">Volume signal</div><div style="font-size:12px;color:var(--text);font-family:var(--mono);margin-top:2px">${f['VOLUME NOTE']}</div></div>`:''}
        </div>`:''}
        <div class="tech-notes">
          ${f['TECH NOTES']?`<strong>Technical:</strong> ${f['TECH NOTES']}<br>`:''}
          ${f['THESIS']?`<strong>Thesis:</strong> ${f['THESIS']}`:''}
        </div>
      </div>`;
    });
  } else {
    html+=`<div class="warn-box">No candidates met the score threshold today. Market may be too quiet or green for forced selling setups. Check back tomorrow.</div>`;
  }

  // EXCLUSIONS
  if (excludedItems.length) {
    html+=`<div class="excl-box"><div class="excl-title">Did not qualify — exclusions applied</div>`;
    excludedItems.forEach(e=>{if(e)html+=`<div class="excl-item">${e}</div>`;});
    html+='</div>';
  }

  // SUMMARY
  if (summaryLines.length) html+=`<div class="sec-label">Scan summary</div><div class="summary-box">${summaryLines.join(' ')}</div>`;

  output.innerHTML = html;
}

function saveHistory(candidates, searches) {
  try {
    const runs=JSON.parse(localStorage.getItem('duke_netlify_runs')||'[]');
    runs.push({date:new Date().toLocaleString(),candidates,searches});
    if(runs.length>90)runs.shift();
    localStorage.setItem('duke_netlify_runs',JSON.stringify(runs));
    localStorage.setItem('duke_netlify_total',(parseInt(localStorage.getItem('duke_netlify_total')||0)+1)+'');
    localStorage.setItem('duke_netlify_cands',(parseInt(localStorage.getItem('duke_netlify_cands')||0)+candidates)+'');
  } catch(e){}
}

function renderHistory() {
  try {
    const total=parseInt(localStorage.getItem('duke_netlify_total')||0);
    const cands=parseInt(localStorage.getItem('duke_netlify_cands')||0);
    document.getElementById('h-total').textContent=total;
    document.getElementById('h-cands').textContent=cands;
    document.getElementById('h-avg').textContent=total>0?(cands/total).toFixed(1):'—';
    const runs=JSON.parse(localStorage.getItem('duke_netlify_runs')||'[]');
    const hist=document.getElementById('historyList');
    if(!runs.length){hist.innerHTML='<div style="color:var(--muted)">No scans run yet.</div>';return;}
    hist.innerHTML=runs.slice().reverse().map(r=>
      `<div style="border-bottom:1px solid var(--border);padding:6px 0;">${r.date} — <span style="color:var(--accent)">${r.candidates} qualified</span> — ${r.searches} searches</div>`
    ).join('');
  } catch(e){}
}
</script>
</body>
</html>
