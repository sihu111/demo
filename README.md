# demo[index.html](https://github.com/user-attachments/files/27580971/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Seoul Film Fest — 입장 관리</title>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #0d0d0d;
    --surface: #1a1a1a;
    --surface2: #242424;
    --border: rgba(255,255,255,0.08);
    --border2: rgba(255,255,255,0.14);
    --text: #f0f0f0;
    --text2: #999;
    --text3: #555;
    --red: #e8453c;
    --red-dim: rgba(232,69,60,0.15);
    --green: #2ecc8a;
    --green-dim: rgba(46,204,138,0.12);
    --gold: #f0a500;
    --gold-dim: rgba(240,165,0,0.12);
    --radius: 14px;
    --radius-sm: 8px;
  }

  html, body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, 'Apple SD Gothic Neo', BlinkMacSystemFont, 'Segoe UI', sans-serif;
    min-height: 100vh;
    -webkit-font-smoothing: antialiased;
  }

  .app {
    max-width: 480px;
    margin: 0 auto;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  /* ── Header ── */
  .header {
    padding: 52px 20px 20px;
    background: linear-gradient(180deg, #1a1a1a 0%, var(--bg) 100%);
    position: relative;
  }
  .header-strip {
    display: flex; gap: 5px; margin-bottom: 10px;
  }
  .strip-hole {
    width: 8px; height: 8px;
    border-radius: 2px;
    background: var(--red);
    opacity: 0.7;
  }
  .header h1 {
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--red);
    margin-bottom: 3px;
  }
  .header p {
    font-size: 22px;
    font-weight: 700;
    color: var(--text);
    letter-spacing: -0.01em;
  }
  .header-badge {
    position: absolute;
    top: 52px; right: 20px;
    background: var(--red-dim);
    border: 1px solid var(--red);
    color: var(--red);
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.06em;
    padding: 4px 10px;
    border-radius: 20px;
  }
  .live-dot {
    display: inline-block;
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--red);
    margin-right: 5px;
    animation: pulse 1.5s infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  /* ── Tab bar ── */
  .tab-bar {
    display: flex;
    background: var(--surface);
    border-radius: var(--radius);
    padding: 5px;
    margin: 0 16px 20px;
    gap: 4px;
  }
  .tab {
    flex: 1;
    padding: 9px 4px 8px;
    border: none;
    background: transparent;
    border-radius: var(--radius-sm);
    color: var(--text3);
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.04em;
    cursor: pointer;
    display: flex; flex-direction: column; align-items: center; gap: 4px;
    transition: all 0.18s;
    -webkit-tap-highlight-color: transparent;
  }
  .tab svg { width: 20px; height: 20px; }
  .tab.active {
    background: var(--surface2);
    color: var(--text);
  }

  /* ── Panels ── */
  .panel { display: none; flex: 1; padding: 0 16px 100px; }
  .panel.active { display: block; }

  /* ── Section label ── */
  .label {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text3);
    margin-bottom: 10px;
    margin-top: 6px;
  }

  /* ── Card ── */
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px;
    margin-bottom: 12px;
  }

  /* ── Scanner ── */
  .scanner-wrap {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    margin-bottom: 12px;
    position: relative;
  }
  #qr-reader {
    width: 100% !important;
    border: none !important;
  }
  #qr-reader video {
    border-radius: 0 !important;
    width: 100% !important;
    object-fit: cover;
  }
  #qr-reader img { display: none !important; }
  #qr-reader__scan_region { border: none !important; }
  #qr-reader__dashboard { display: none !important; }

  .scanner-overlay {
    position: absolute; inset: 0;
    pointer-events: none;
    display: flex; align-items: center; justify-content: center;
  }
  .scanner-frame-svg { width: 200px; height: 200px; }

  .scanner-idle {
    display: flex; flex-direction: column; align-items: center;
    justify-content: center;
    padding: 48px 24px;
    gap: 14px;
  }
  .scanner-idle svg { width: 56px; height: 56px; opacity: 0.3; }
  .scanner-idle p { font-size: 14px; color: var(--text3); text-align: center; line-height: 1.5; }

  .scan-btn {
    width: 100%;
    padding: 14px;
    background: var(--red);
    color: #fff;
    border: none;
    border-radius: var(--radius);
    font-size: 15px;
    font-weight: 700;
    letter-spacing: 0.04em;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center; gap: 8px;
    -webkit-tap-highlight-color: transparent;
    transition: opacity 0.1s;
    margin-bottom: 12px;
  }
  .scan-btn:active { opacity: 0.8; }
  .scan-btn.stop {
    background: var(--surface2);
    color: var(--text2);
    border: 1px solid var(--border2);
  }
  .scan-btn svg { width: 20px; height: 20px; }

  /* ── Result ── */
  .result-bar {
    border-radius: var(--radius);
    padding: 16px;
    display: none;
    align-items: center;
    gap: 14px;
    margin-bottom: 12px;
    animation: slideIn 0.2s ease;
  }
  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-8px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .result-bar.success { background: var(--green-dim); border: 1px solid var(--green); display: flex; }
  .result-bar.fail    { background: var(--red-dim);   border: 1px solid var(--red);   display: flex; }
  .result-bar.warn    { background: var(--gold-dim);  border: 1px solid var(--gold);  display: flex; }
  .result-icon-wrap {
    width: 44px; height: 44px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
  }
  .result-bar.success .result-icon-wrap { background: rgba(46,204,138,0.2); }
  .result-bar.fail    .result-icon-wrap { background: rgba(232,69,60,0.2); }
  .result-bar.warn    .result-icon-wrap { background: rgba(240,165,0,0.2); }
  .result-icon-wrap svg { width: 24px; height: 24px; }
  .result-info { flex: 1; }
  .result-info strong { font-size: 15px; font-weight: 700; display: block; }
  .result-info span { font-size: 13px; color: var(--text2); }
  .result-bar.success .result-info strong { color: var(--green); }
  .result-bar.fail    .result-info strong { color: var(--red); }
  .result-bar.warn    .result-info strong { color: var(--gold); }

  /* ── Stats ── */
  .stats-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px;
  }
  .stat {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 14px;
  }
  .stat-label { font-size: 11px; color: var(--text3); font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase; margin-bottom: 6px; }
  .stat-value { font-size: 28px; font-weight: 700; letter-spacing: -0.02em; }
  .stat-value.green { color: var(--green); }
  .stat-value.red   { color: var(--red); }
  .stat-value.gold  { color: var(--gold); }

  .prog-row { margin-bottom: 14px; }
  .prog-row:last-child { margin-bottom: 0; }
  .prog-meta { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 6px; }
  .prog-meta span:last-child { color: var(--text3); }
  .prog-track { height: 5px; background: var(--surface2); border-radius: 3px; overflow: hidden; }
  .prog-fill { height: 100%; background: var(--red); border-radius: 3px; transition: width 0.6s cubic-bezier(0.4,0,0.2,1); }

  /* ── Tickets ── */
  .ticket-item {
    display: flex; align-items: center; gap: 12px;
    padding: 12px 0;
    border-bottom: 1px solid var(--border);
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
  }
  .ticket-item:last-child { border-bottom: none; padding-bottom: 0; }
  .ticket-item:first-child { padding-top: 0; }
  .avatar {
    width: 40px; height: 40px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; font-weight: 700; flex-shrink: 0;
  }
  .ticket-info { flex: 1; min-width: 0; }
  .ticket-name { font-size: 14px; font-weight: 600; }
  .ticket-meta { font-size: 12px; color: var(--text3); margin-top: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .badge {
    font-size: 11px; font-weight: 600; padding: 3px 9px;
    border-radius: 20px; flex-shrink: 0;
  }
  .badge-ok   { background: var(--green-dim); color: var(--green); }
  .badge-used { background: var(--surface2); color: var(--text3); }
  .badge-vip  { background: var(--gold-dim); color: var(--gold); }

  /* ── Log ── */
  .log-item {
    display: flex; align-items: center; gap: 10px;
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    font-size: 13px;
  }
  .log-item:last-child { border-bottom: none; padding-bottom: 0; }
  .log-item:first-child { padding-top: 0; }
  .log-dot { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; }
  .log-dot.ok   { background: var(--green); }
  .log-dot.fail { background: var(--red); }
  .log-body { flex: 1; }
  .log-who  { color: var(--text); font-weight: 500; }
  .log-when { font-size: 11px; color: var(--text3); margin-top: 1px; }
  .log-status { font-size: 11px; font-weight: 600; }
  .log-status.ok   { color: var(--green); }
  .log-status.fail { color: var(--red); }

  /* ── QR Modal ── */
  .modal-bg {
    display: none; position: fixed; inset: 0;
    background: rgba(0,0,0,0.75);
    z-index: 200;
    align-items: flex-end; justify-content: center;
    backdrop-filter: blur(4px);
    -webkit-backdrop-filter: blur(4px);
  }
  .modal-bg.show { display: flex; }
  .modal {
    background: var(--surface);
    border-radius: 24px 24px 0 0;
    padding: 24px 24px 40px;
    width: 100%;
    max-width: 480px;
    animation: slideUp 0.3s cubic-bezier(0.34,1.2,0.64,1);
    text-align: center;
  }
  @keyframes slideUp {
    from { transform: translateY(100%); }
    to   { transform: translateY(0); }
  }
  .modal-handle { width: 40px; height: 4px; background: var(--border2); border-radius: 2px; margin: 0 auto 20px; }
  .modal h3 { font-size: 18px; font-weight: 700; margin-bottom: 4px; }
  .modal p  { font-size: 13px; color: var(--text2); margin-bottom: 20px; }
  .qr-box {
    background: #fff;
    border-radius: 12px;
    padding: 16px;
    display: inline-block;
    margin-bottom: 14px;
  }
  .modal-id { font-size: 12px; color: var(--text3); font-family: monospace; margin-bottom: 20px; }
  .modal-close {
    width: 100%; padding: 14px;
    background: var(--surface2);
    border: 1px solid var(--border2);
    border-radius: var(--radius);
    color: var(--text2);
    font-size: 15px; font-weight: 600;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
  }

  /* ── Empty state ── */
  .empty { text-align: center; padding: 32px 0; color: var(--text3); font-size: 14px; }

  /* ── Admin note ── */
  .admin-note {
    background: var(--surface);
    border: 1px solid var(--border);
    border-left: 3px solid var(--gold);
    border-radius: var(--radius-sm);
    padding: 12px 14px;
    font-size: 12px;
    color: var(--text2);
    line-height: 1.6;
    margin-bottom: 12px;
  }
  .admin-note strong { color: var(--gold); }
</style>
</head>
<body>
<div class="app">

  <!-- Header -->
  <div class="header">
    <div class="header-strip">
      <div class="strip-hole"></div><div class="strip-hole"></div>
      <div class="strip-hole"></div><div class="strip-hole"></div>
      <div class="strip-hole"></div>
    </div>
    <h1>Seoul Film Fest 2025</h1>
    <p>입장 관리 시스템</p>
    <div class="header-badge"><span class="live-dot"></span>LIVE</div>
  </div>

  <!-- Tab bar -->
  <div class="tab-bar">
    <button class="tab active" id="tab-scan" onclick="switchTab('scan')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M3 7V5a2 2 0 012-2h2M17 3h2a2 2 0 012 2v2M21 17v2a2 2 0 01-2 2h-2M7 21H5a2 2 0 01-2-2v-2"/>
        <rect x="7" y="7" width="10" height="10" rx="1"/>
      </svg>
      스캔
    </button>
    <button class="tab" id="tab-tickets" onclick="switchTab('tickets')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M2 9a3 3 0 010 6v2a2 2 0 002 2h16a2 2 0 002-2v-2a3 3 0 010-6V7a2 2 0 00-2-2H4a2 2 0 00-2 2v2z"/>
      </svg>
      티켓목록
    </button>
    <button class="tab" id="tab-stats" onclick="switchTab('stats')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/>
        <line x1="6" y1="20" x2="6" y2="14"/><line x1="2" y1="20" x2="22" y2="20"/>
      </svg>
      통계
    </button>
  </div>

  <!-- ── SCAN PANEL ── -->
  <div class="panel active" id="panel-scan">

    <div id="result-area"></div>

    <div class="scanner-wrap" id="scanner-wrap">
      <div class="scanner-idle" id="scanner-idle">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M3 7V5a2 2 0 012-2h2M17 3h2a2 2 0 012 2v2M21 17v2a2 2 0 01-2 2h-2M7 21H5a2 2 0 01-2-2v-2"/>
          <rect x="7" y="7" width="10" height="10" rx="1"/>
        </svg>
        <p>아래 버튼을 눌러<br>카메라로 QR 코드를 스캔하세요</p>
      </div>
      <div id="qr-reader" style="display:none;"></div>
      <div class="scanner-overlay" id="scanner-overlay" style="display:none;">
        <svg class="scanner-frame-svg" viewBox="0 0 200 200" fill="none">
          <path d="M20 60V30a10 10 0 0110-10h30" stroke="#e8453c" stroke-width="3" stroke-linecap="round"/>
          <path d="M180 60V30a10 10 0 00-10-10h-30" stroke="#e8453c" stroke-width="3" stroke-linecap="round"/>
          <path d="M20 140v30a10 10 0 0010 10h30" stroke="#e8453c" stroke-width="3" stroke-linecap="round"/>
          <path d="M180 140v30a10 10 0 01-10 10h-30" stroke="#e8453c" stroke-width="3" stroke-linecap="round"/>
          <line x1="30" y1="100" x2="170" y2="100" stroke="#e8453c" stroke-width="1.5" stroke-linecap="round" opacity="0.6">
            <animateTransform attributeName="transform" type="translate" values="0,-50;0,50;0,-50" dur="2s" repeatCount="indefinite"/>
          </line>
        </svg>
      </div>
    </div>

    <button class="scan-btn" id="scan-toggle-btn" onclick="toggleScanner()">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M23 19a2 2 0 01-2 2H3a2 2 0 01-2-2V8a2 2 0 012-2h4l2-3h6l2 3h4a2 2 0 012 2z"/>
        <circle cx="12" cy="13" r="4"/>
      </svg>
      카메라 스캔 시작
    </button>

    <div class="admin-note">
      <strong>💡 HTTPS 필요</strong> — 카메라 접근은 HTTPS 환경에서만 작동합니다. Vercel·Netlify 배포 후 사용하세요. 로컬 테스트는 <code>localhost</code>에서도 가능합니다.
    </div>

    <p class="label" style="margin-top: 16px;">데모 — 티켓 직접 선택</p>
    <div id="demo-buttons" style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px;"></div>
  </div>

  <!-- ── TICKETS PANEL ── -->
  <div class="panel" id="panel-tickets">
    <p class="label">전체 티켓 <span id="ticket-count" style="color:var(--text2)"></span></p>
    <div class="card" style="padding: 0 16px;" id="ticket-list"></div>
  </div>

  <!-- ── STATS PANEL ── -->
  <div class="panel" id="panel-stats">
    <div class="stats-grid" id="stats-grid"></div>
    <p class="label">상영별 입장률</p>
    <div class="card" id="prog-bars"></div>
    <p class="label" style="margin-top: 16px;">스캔 로그</p>
    <div class="card" style="padding: 0 16px;" id="log-list"></div>
  </div>

</div><!-- .app -->

<!-- QR Modal -->
<div class="modal-bg" id="modal-bg" onclick="closeModal()">
  <div class="modal" onclick="event.stopPropagation()">
    <div class="modal-handle"></div>
    <h3 id="modal-name"></h3>
    <p id="modal-meta"></p>
    <div class="qr-box"><div id="modal-qr"></div></div>
    <p class="modal-id" id="modal-id"></p>
    <button class="modal-close" onclick="closeModal()">닫기</button>
  </div>
</div>

<script>
// ─────────────────────────────────────────────
//  DATA — 실제 서비스에서는 API로 교체하세요
// ─────────────────────────────────────────────
const SCREENINGS = ['A관 14:00', 'B관 16:30', 'A관 19:00', 'B관 21:30'];

const tickets = [
  { id:'FF-2025-0001', name:'김민준', screening:'A관 14:00', seat:'C-12', vip:false, used:false },
  { id:'FF-2025-0002', name:'이서연', screening:'A관 14:00', seat:'C-13', vip:true,  used:false },
  { id:'FF-2025-0003', name:'박지호', screening:'B관 16:30', seat:'E-07', vip:false, used:false },
  { id:'FF-2025-0004', name:'최유진', screening:'B관 16:30', seat:'E-08', vip:false, used:false },
  { id:'FF-2025-0005', name:'정하은', screening:'A관 19:00', seat:'B-04', vip:true,  used:false },
  { id:'FF-2025-0006', name:'오준서', screening:'A관 19:00', seat:'B-05', vip:false, used:false },
  { id:'FF-2025-0007', name:'한가영', screening:'B관 21:30', seat:'D-10', vip:false, used:false },
  { id:'FF-2025-0008', name:'임도현', screening:'B관 21:30', seat:'D-11', vip:false, used:false },
];

const COLORS = [
  ['#1e3a5f','#60a5fa'],['#3b1f1f','#f87171'],
  ['#1a3a2a','#4ade80'],['#3b2f0a','#fbbf24'],
  ['#2e1a4a','#c084fc'],['#1a3040','#38bdf8'],
];

const scanLog = [];
let scanner = null;
let scanning = false;
let lastScanId = null;
let lastScanTime = 0;

// ─────────────────────────────────────────────
//  CHECK-IN LOGIC
// ─────────────────────────────────────────────
function checkIn(id) {
  // 중복 스캔 방지 (1.5초 내 같은 ID 무시)
  const now = Date.now();
  if (id === lastScanId && now - lastScanTime < 1500) return;
  lastScanId = id;
  lastScanTime = now;

  const t = tickets.find(x => x.id === id);
  const time = new Date().toLocaleTimeString('ko-KR', { hour:'2-digit', minute:'2-digit', second:'2-digit' });

  if (!t) {
    showResult('fail', '없는 티켓', `등록되지 않은 QR 코드입니다.<br><small style="font-family:monospace">${id}</small>`);
    scanLog.push({ name:'알 수 없음', screening:'-', time, ok:false, reason:'없는 티켓' });
    return;
  }
  if (t.used) {
    showResult('warn', '이미 사용된 티켓', `${t.name}님은 ${t.usedAt}에 입장하셨습니다.`);
    scanLog.push({ name:t.name, screening:t.screening, time, ok:false, reason:'중복 스캔' });
    return;
  }

  // 입장 처리
  t.used = true;
  t.usedAt = time;
  const msg = t.vip
    ? `⭐ VIP ${t.name}님 환영합니다!<br>${t.screening} · 좌석 ${t.seat}`
    : `${t.name}님 환영합니다!<br>${t.screening} · 좌석 ${t.seat}`;
  showResult(t.vip ? 'vip' : 'success', t.vip ? 'VIP 입장 승인 ✓' : '입장 승인 ✓', msg);
  scanLog.push({ name:t.name, screening:t.screening, time, ok:true, reason:'' });

  renderDemoButtons();
  renderTickets();
}

// ─────────────────────────────────────────────
//  CAMERA SCANNER
// ─────────────────────────────────────────────
function toggleScanner() {
  if (scanning) stopScanner(); else startScanner();
}

function startScanner() {
  document.getElementById('scanner-idle').style.display = 'none';
  const readerEl = document.getElementById('qr-reader');
  readerEl.style.display = 'block';
  document.getElementById('scanner-overlay').style.display = 'flex';
  document.getElementById('scan-toggle-btn').textContent = '⏹ 스캔 중지';
  document.getElementById('scan-toggle-btn').classList.add('stop');

  scanner = new Html5Qrcode('qr-reader');
  scanner.start(
    { facingMode: 'environment' },
    { fps: 10, qrbox: { width: 220, height: 220 } },
    (decodedText) => { checkIn(decodedText); },
    () => {}
  ).catch(err => {
    alert('카메라 접근 실패: ' + err + '\nHTTPS 환경에서 실행해주세요.');
    stopScanner();
  });
  scanning = true;
}

function stopScanner() {
  if (scanner) {
    scanner.stop().then(() => {
      scanner.clear();
      scanner = null;
    }).catch(() => {});
  }
  scanning = false;
  document.getElementById('qr-reader').style.display = 'none';
  document.getElementById('scanner-overlay').style.display = 'none';
  document.getElementById('scanner-idle').style.display = 'flex';
  const btn = document.getElementById('scan-toggle-btn');
  btn.innerHTML = `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 19a2 2 0 01-2 2H3a2 2 0 01-2-2V8a2 2 0 012-2h4l2-3h6l2 3h4a2 2 0 012 2z"/><circle cx="12" cy="13" r="4"/></svg> 카메라 스캔 시작`;
  btn.classList.remove('stop');
}

// ─────────────────────────────────────────────
//  RESULT BAR
// ─────────────────────────────────────────────
const ICONS = {
  success: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>`,
  vip:     `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01z"/></svg>`,
  fail:    `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>`,
  warn:    `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>`,
};
const CLASS_MAP = { success:'success', vip:'success', fail:'fail', warn:'warn' };

let resultTimer = null;
function showResult(type, title, sub) {
  const area = document.getElementById('result-area');
  const cls = CLASS_MAP[type] || 'fail';
  area.innerHTML = `
    <div class="result-bar ${cls}" style="display:flex">
      <div class="result-icon-wrap">${ICONS[type] || ICONS.success}</div>
      <div class="result-info">
        <strong>${title}</strong>
        <span>${sub}</span>
      </div>
    </div>`;
  if (resultTimer) clearTimeout(resultTimer);
  resultTimer = setTimeout(() => { area.innerHTML = ''; }, 5000);
}

// ─────────────────────────────────────────────
//  RENDERS
// ─────────────────────────────────────────────
function renderDemoButtons() {
  const el = document.getElementById('demo-buttons');
  el.innerHTML = tickets.map(t => `
    <button onclick="checkIn('${t.id}')" style="
      padding: 11px 10px; background: var(--surface);
      border: 1px solid var(--border); border-radius: var(--radius-sm);
      color: var(--text); font-size: 13px; text-align: left; cursor: pointer;
      -webkit-tap-highlight-color: transparent;
    ">
      <div style="font-weight:600; margin-bottom:2px;">${t.name} ${t.vip ? '⭐' : ''}</div>
      <div style="font-size:11px; color:var(--text3);">${t.screening} · ${t.used ? '⛔ 사용됨' : '✅ 미사용'}</div>
    </button>
  `).join('');
}

function renderTickets() {
  const el = document.getElementById('ticket-list');
  document.getElementById('ticket-count').textContent = `(${tickets.length})`;
  el.innerHTML = tickets.map((t, i) => {
    const [bg, fg] = COLORS[i % COLORS.length];
    const badgeCls = t.used ? 'badge-used' : t.vip ? 'badge-vip' : 'badge-ok';
    const badgeTxt = t.used ? '입장완료' : t.vip ? 'VIP' : '유효';
    return `
      <div class="ticket-item" onclick="showQR('${t.id}')">
        <div class="avatar" style="background:${bg}; color:${fg}">${t.name.slice(0,2)}</div>
        <div class="ticket-info">
          <div class="ticket-name">${t.name}</div>
          <div class="ticket-meta">${t.id} · ${t.screening} · ${t.seat}</div>
        </div>
        <span class="badge ${badgeCls}">${badgeTxt}</span>
      </div>`;
  }).join('');
}

function renderStats() {
  const total = tickets.length;
  const used  = tickets.filter(t => t.used).length;
  const pct   = total ? Math.round(used / total * 100) : 0;
  const vips  = tickets.filter(t => t.vip).length;

  document.getElementById('stats-grid').innerHTML = `
    <div class="stat"><div class="stat-label">전체 티켓</div><div class="stat-value">${total}</div></div>
    <div class="stat"><div class="stat-label">입장 완료</div><div class="stat-value green">${used}</div></div>
    <div class="stat"><div class="stat-label">입장률</div><div class="stat-value ${pct >= 50 ? 'green' : 'red'}">${pct}%</div></div>
    <div class="stat"><div class="stat-label">VIP</div><div class="stat-value gold">${vips}</div></div>
  `;

  document.getElementById('prog-bars').innerHTML = SCREENINGS.map(s => {
    const tot = tickets.filter(t => t.screening === s).length;
    const in_ = tickets.filter(t => t.screening === s && t.used).length;
    const p   = tot ? Math.round(in_ / tot * 100) : 0;
    return `
      <div class="prog-row">
        <div class="prog-meta"><span>${s}</span><span>${in_}/${tot}명 · ${p}%</span></div>
        <div class="prog-track"><div class="prog-fill" style="width:${p}%"></div></div>
      </div>`;
  }).join('');

  const logEl = document.getElementById('log-list');
  if (!scanLog.length) {
    logEl.innerHTML = '<p class="empty">스캔 기록이 없습니다</p>';
  } else {
    logEl.innerHTML = [...scanLog].reverse().slice(0, 10).map(l => `
      <div class="log-item">
        <div class="log-dot ${l.ok ? 'ok' : 'fail'}"></div>
        <div class="log-body">
          <div class="log-who">${l.name} · ${l.screening}</div>
          <div class="log-when">${l.time}</div>
        </div>
        <div class="log-status ${l.ok ? 'ok' : 'fail'}">${l.ok ? '승인' : l.reason}</div>
      </div>`).join('');
  }
}

// ─────────────────────────────────────────────
//  QR MODAL
// ─────────────────────────────────────────────
let qrObj = null;
function showQR(id) {
  const t = tickets.find(x => x.id === id);
  if (!t) return;
  document.getElementById('modal-name').textContent = t.name + (t.vip ? ' ⭐' : '');
  document.getElementById('modal-meta').textContent = `${t.screening} · 좌석 ${t.seat}`;
  document.getElementById('modal-id').textContent = t.id;

  const qrEl = document.getElementById('modal-qr');
  qrEl.innerHTML = '';
  if (typeof QRCode !== 'undefined') {
    new QRCode(qrEl, { text: t.id, width: 180, height: 180,
      colorDark:'#000000', colorLight:'#ffffff', correctLevel: QRCode.CorrectLevel.M });
  } else {
    qrEl.innerHTML = `<div style="width:180px;height:180px;display:flex;align-items:center;justify-content:center;font-size:12px;color:#888">${t.id}</div>`;
  }

  document.getElementById('modal-bg').classList.add('show');
}
function closeModal() {
  document.getElementById('modal-bg').classList.remove('show');
}

// ─────────────────────────────────────────────
//  TAB SWITCH
// ─────────────────────────────────────────────
function switchTab(t) {
  ['scan','tickets','stats'].forEach(x => {
    document.getElementById('panel-' + x).classList.toggle('active', x === t);
    document.getElementById('tab-' + x).classList.toggle('active', x === t);
  });
  if (t !== 'scan' && scanning) stopScanner();
  if (t === 'stats') renderStats();
}

// ─────────────────────────────────────────────
//  INIT
// ─────────────────────────────────────────────
renderDemoButtons();
renderTickets();
</script>
</body>
</html>
