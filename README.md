<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>視覺詞學習分析｜模板編輯器</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=IBM+Plex+Mono:wght@400;500&family=Playfair+Display:wght@700&display=swap');

  :root {
    --bg: #f4f2ee;
    --border: #d0ccc4;
    --border-light: #e8e4de;
    --text-muted: #999;
    --accent: #c8a96e;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Noto Sans TC', sans-serif;
    background: var(--bg);
    color: #1a1a1a;
    min-height: 100vh;
  }

  /* ════════ DESKTOP LAYOUT ════════ */
  .editor-shell {
    display: grid;
    grid-template-columns: 320px 1fr;
    min-height: 100vh;
  }

  .left-panel {
    background: #1e1c19;
    color: #e8e4dc;
    padding: 24px 20px;
    overflow-y: auto;
    position: sticky;
    top: 0;
    height: 100vh;
    display: flex;
    flex-direction: column;
  }

  .mobile-form-toggle { display: none; }

  .panel-header {
    margin-bottom: 24px;
    border-bottom: 1px solid #3a3830;
    padding-bottom: 16px;
    flex-shrink: 0;
  }
  .panel-header h1 {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 4px;
  }
  .panel-header p { font-size: 11px; color: #6b6860; line-height: 1.5; }

  .panel-scroll { overflow-y: auto; flex: 1; }

  .form-section { margin-bottom: 20px; }

  .form-section-title {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .form-section-title::after { content:''; flex:1; height:1px; background:#3a3830; }

  .field-group { margin-bottom: 10px; }
  .field-group label { display:block; font-size:10px; color:#8a8680; margin-bottom:4px; letter-spacing:0.05em; }
  .field-group input,
  .field-group textarea {
    width: 100%;
    background: #2a2820;
    border: 1px solid #3a3830;
    border-radius: 3px;
    color: #e8e4dc;
    font-family: 'Noto Sans TC', sans-serif;
    font-size: 12px;
    padding: 7px 9px;
    outline: none;
    transition: border-color 0.2s;
    resize: vertical;
  }
  .field-group input:focus,
  .field-group textarea:focus { border-color: var(--accent); }
  .field-group textarea { min-height: 60px; }
  .field-group textarea.tall { min-height: 80px; }

  .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

  .img-upload-area {
    border: 1px dashed #3a3830;
    border-radius: 3px;
    padding: 12px;
    text-align: center;
    cursor: pointer;
    transition: border-color 0.2s;
    position: relative;
  }
  .img-upload-area:hover { border-color: var(--accent); }
  .img-upload-area input[type=file] { position:absolute; inset:0; opacity:0; cursor:pointer; }
  .upload-hint { font-size: 10px; color: #6b6860; line-height: 1.6; }
  .upload-hint strong { color: var(--accent); display:block; font-size:11px; margin-bottom:3px; }
  .img-preview { max-width:100%; max-height:100px; object-fit:contain; display:none; }

  .action-area {
    margin-top: auto;
    padding-top: 20px;
    border-top: 1px solid #3a3830;
    display: flex;
    flex-direction: column;
    gap: 8px;
    flex-shrink: 0;
  }

  .btn {
    width: 100%;
    padding: 10px;
    border: none;
    border-radius: 3px;
    cursor: pointer;
    font-family: 'IBM Plex Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: all 0.2s;
  }
  .btn-primary { background: var(--accent); color: #1a1a15; font-weight: 600; }
  .btn-primary:hover { background: #d4b878; }
  .btn-primary:active { transform: scale(0.98); }
  .btn-secondary { background: transparent; color: #8a8680; border: 1px solid #3a3830; }
  .btn-secondary:hover { border-color: #6b6860; color: #e8e4dc; }
  .btn:disabled { opacity: 0.5; cursor: not-allowed; }

  /* ════════ RIGHT PANEL ════════ */
  .right-panel {
    padding: 40px;
    display: flex;
    flex-direction: column;
    align-items: center;
    overflow-x: auto;
    overflow-y: auto;
  }

  .preview-label {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 20px;
    align-self: flex-start;
    white-space: nowrap;
  }

  /* preview scaler wraps pdf-page */
  .preview-scaler {
    flex-shrink: 0;
  }

  /* ════════ PDF PAGE — always 794px wide ════════ */
  #pdf-page {
    width: 794px;
    min-height: 1123px;
    background: white;
    box-shadow: 0 4px 40px rgba(0,0,0,0.12);
    padding: 48px 52px;
    font-family: 'Noto Sans TC', sans-serif;
    transform-origin: top left;
  }

  /* ════════ PDF INTERNALS ════════ */
  .page-header { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:6px; }
  .page-title-block h2 { font-family:'Playfair Display',serif; font-size:26px; font-weight:700; line-height:1.1; color:#1a1a1a; }
  .page-meta { text-align:right; font-size:10px; color:#888; line-height:1.7; }
  .page-subtitle { font-size:10.5px; color:#999; margin-top:4px; margin-bottom:14px; }
  .page-divider { height:1px; background:#d0ccc4; margin-bottom:20px; }

  .body-grid { display:grid; grid-template-columns:320px 1fr; gap:20px; margin-bottom:20px; }

  .image-box {
    border: 1px solid var(--border);
    background: #f9f8f6;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 260px;
    overflow: hidden;
    padding: 14px;
  }
  .image-box img { max-width:100%; max-height:100%; width:auto; height:auto; object-fit:contain; display:block; }
  .image-placeholder { display:flex; flex-direction:column; align-items:center; gap:6px; color:#ccc; }
  .image-placeholder svg { width:36px; height:36px; }
  .image-placeholder span { font-size:10px; }
  .image-caption { font-size:9.5px; color:#999; margin-top:6px; text-align:center; }

  .overall-read { background:#fafaf8; border:1px solid var(--border-light); padding:14px 16px; }
  .section-label { font-family:'IBM Plex Mono',monospace; font-size:8.5px; letter-spacing:0.18em; text-transform:uppercase; color:#aaa; margin-bottom:8px; }
  .overall-read p { font-size:11.5px; line-height:1.75; color:#2a2a2a; }

  .six-dimensions { border:1px solid var(--border-light); margin-top:12px; }
  .six-dim-header { padding:8px 12px; background:#fafaf8; border-bottom:1px solid var(--border-light); font-size:10px; font-weight:500; color:#555; }
  .six-dim-grid { display:grid; grid-template-columns:1fr 1fr; padding:10px 12px; gap:8px 16px; }
  .dim-label { font-size:9px; color:#aaa; margin-bottom:2px; }
  .dim-value { font-size:10.5px; color:#333; line-height:1.4; }

  .section-header-row { display:flex; justify-content:space-between; align-items:baseline; margin-bottom:10px; padding-top:4px; }
  .section-title { font-size:11px; font-weight:600; color:#333; }
  .section-hint { font-size:9px; color:#bbb; font-family:'IBM Plex Mono',monospace; }

  .core-terms-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }
  .term-card { border:1px solid var(--border-light); padding:10px 12px; background:#fafaf8; }
  .term-category { font-size:8.5px; color:#bbb; margin-bottom:3px; }
  .term-word { font-size:13px; font-weight:700; color:#1a1a1a; margin-bottom:2px; font-family:'IBM Plex Mono',monospace; }
  .term-desc { font-size:9.5px; color:#777; line-height:1.4; }

  .summary-box { border:1px solid #d0ccc4; padding:14px 16px; margin-top:16px; background:#fafaf8; }
  .summary-header { display:flex; justify-content:space-between; align-items:baseline; margin-bottom:10px; }
  .summary-title { font-size:12px; font-weight:700; color:#1a1a1a; }
  .summary-note { font-size:9px; color:#bbb; }
  .summary-list { list-style:none; display:flex; flex-direction:column; gap:5px; }
  .summary-list li { font-size:10.5px; color:#333; line-height:1.6; padding-left:12px; position:relative; }
  .summary-list li::before { content:'•'; position:absolute; left:0; color:#aaa; }

  .page-footer { margin-top:20px; text-align:right; font-size:9px; color:#bbb; border-top:1px solid var(--border-light); padding-top:10px; }

  /* loading */
  #loading { display:none; position:fixed; inset:0; background:rgba(30,28,25,0.85); z-index:1000; flex-direction:column; align-items:center; justify-content:center; gap:16px; }
  #loading.show { display:flex; }
  .loading-text { color:var(--accent); font-family:'IBM Plex Mono',monospace; font-size:12px; letter-spacing:0.15em; }
  .spinner { width:32px; height:32px; border:2px solid #3a3830; border-top-color:var(--accent); border-radius:50%; animation:spin 0.8s linear infinite; }
  @keyframes spin { to { transform:rotate(360deg); } }

  /* ════════ MOBILE (< 768px) ════════ */
  @media (max-width: 767px) {

    .editor-shell {
      display: flex;
      flex-direction: column;
      grid-template-columns: none;
      min-height: unset;
    }

    /* left panel: full-width, not sticky */
    .left-panel {
      position: static;
      height: auto;
      padding: 0;
      overflow: visible;
    }

    /* toggle bar — always visible at top */
    .mobile-form-toggle {
      display: flex;
      width: 100%;
      background: #1e1c19;
      color: var(--accent);
      border: none;
      padding: 14px 18px;
      font-family: 'IBM Plex Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      cursor: pointer;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .toggle-arrow { font-size:16px; transition:transform 0.3s; display:inline-block; }
    .mobile-form-toggle.open .toggle-arrow { transform: rotate(180deg); }

    /* collapsible inner — hidden by default on mobile */
    .panel-inner { display: none; padding: 20px 18px; flex-direction: column; }
    .panel-inner.visible { display: flex; }

    /* action buttons side by side on mobile */
    .action-area { flex-direction: row; margin-top: 20px; }

    /* right panel */
    .right-panel {
      padding: 16px 0 40px;
      align-items: flex-start;
      overflow-x: hidden;
    }

    .preview-label { padding-left: 16px; margin-bottom: 10px; }

    /* scaler fills viewport width, pdf-page is CSS-scaled to fit */
    .preview-scaler {
      width: 100vw;
      overflow: hidden;
    }
  }
</style>
</head>
<body>

<div id="loading">
  <div class="spinner"></div>
  <div class="loading-text">GENERATING PDF...</div>
</div>

<div class="editor-shell">

  <!-- ── LEFT PANEL ── -->
  <aside class="left-panel">

    <!-- Mobile toggle (hidden on desktop via CSS) -->
    <button class="mobile-form-toggle" id="mobile-toggle" aria-expanded="false">
      ✏ 填寫資料 <span class="toggle-arrow">▼</span>
    </button>

    <!-- panel-inner: always flex on desktop, toggled on mobile -->
    <div class="panel-inner" id="panel-inner">

      <div class="panel-header">
        <h1>視覺詞分析模板</h1>
        <p>填寫各欄位，右方預覽即時更新，完成後點擊「生成 PDF」。</p>
      </div>

      <div class="panel-scroll">

        <div class="form-section">
          <div class="form-section-title">標題區</div>
          <div class="field-group"><label>作品名稱（主標題）</label><input type="text" id="f-title" placeholder="e.g. Vitrium Opus"></div>
          <div class="field-row">
            <div class="field-group"><label>年份</label><input type="text" id="f-year" placeholder="2024"></div>
            <div class="field-group"><label>副標題</label><input type="text" id="f-subtitle" placeholder="視覺詞學習分析｜..."></div>
          </div>
          <div class="field-row">
            <div class="field-group"><label>設計師 / 作者</label><input type="text" id="f-author" placeholder="Ion Lucin"></div>
            <div class="field-group"><label>系列名稱</label><input type="text" id="f-series" placeholder="3D Glass Explorations"></div>
          </div>
          <div class="field-group"><label>右上角備註</label><input type="text" id="f-meta-note" placeholder="保留重點：主視覺、關鍵詞、四句摘要"></div>
        </div>

        <div class="form-section">
          <div class="form-section-title">主視覺</div>
          <div class="field-group">
            <div class="img-upload-area">
              <input type="file" accept="image/*" id="img-input">
              <img class="img-preview" id="img-preview-thumb" alt="">
              <div class="upload-hint" id="upload-hint">
                <strong>↑ 點擊上傳圖片</strong>支援 JPG · PNG · WebP
              </div>
            </div>
          </div>
          <div class="field-group"><label>圖片說明文字</label><input type="text" id="f-img-caption" placeholder="主視覺參考圖" value="主視覺參考圖"></div>
        </div>

        <div class="form-section">
          <div class="form-section-title">整體描述</div>
          <div class="field-group"><textarea id="f-overall" class="tall" placeholder="這張海報像幾根黑色石柱從霧中升起。它透過..."></textarea></div>
        </div>

        <div class="form-section">
          <div class="form-section-title">六面向快速判讀</div>
          <div class="field-row">
            <div class="field-group"><label>氣質</label><input type="text" id="f-dim-1" placeholder="靜謐 / 克制 / Monolithic"></div>
            <div class="field-group"><label>色彩</label><input type="text" id="f-dim-2" placeholder="Achromatic / 低飽和 / 霧感"></div>
          </div>
          <div class="field-row">
            <div class="field-group"><label>材質</label><input type="text" id="f-dim-3" placeholder="Grain / 霧面 / 軟焦"></div>
            <div class="field-group"><label>圖形</label><input type="text" id="f-dim-4" placeholder="垂直柱體 / Repetition / Blur"></div>
          </div>
          <div class="field-row">
            <div class="field-group"><label>排版</label><input type="text" id="f-dim-5" placeholder="大留白 / 底部三欄 / 字級對比"></div>
            <div class="field-group"><label>風格</label><input type="text" id="f-dim-6" placeholder="Experimental Poster / 3D 抽象"></div>
          </div>
        </div>

        <div class="form-section">
          <div class="form-section-title">核心 6 詞</div>
          <div id="terms-fields"></div>
        </div>

        <div class="form-section">
          <div class="form-section-title">四句重點摘要</div>
          <div class="field-group"><label>第一句</label><textarea id="f-sum-1" placeholder="整體氣質可歸納為..."></textarea></div>
          <div class="field-group"><label>第二句</label><textarea id="f-sum-2" placeholder="色彩與材質主要依靠..."></textarea></div>
          <div class="field-group"><label>第三句</label><textarea id="f-sum-3" placeholder="圖形以...為主..."></textarea></div>
          <div class="field-group"><label>第四句</label><textarea id="f-sum-4" placeholder="排版採用...整體可歸為..."></textarea></div>
        </div>

      </div><!-- end panel-scroll -->

      <div class="action-area">
        <button class="btn btn-primary" id="btn-pdf">⬇ 生成 PDF</button>
        <button class="btn btn-secondary" id="btn-reset">重設</button>
      </div>

    </div><!-- end panel-inner -->
  </aside>

  <!-- ── RIGHT PANEL ── -->
  <main class="right-panel">
    <div class="preview-label">預覽 · A4 直式</div>

    <div class="preview-scaler" id="preview-scaler">
      <div id="pdf-page">

        <div class="page-header">
          <div class="page-title-block"><h2 id="p-title">作品名稱<br>年份</h2></div>
          <div class="page-meta">
            <span id="p-author">設計師 / 作者</span><br>
            <span id="p-series">系列名稱</span><br>
            <span id="p-meta-note">保留重點：主視覺、關鍵詞、四句摘要</span>
          </div>
        </div>
        <div class="page-subtitle" id="p-subtitle">視覺詞學習分析｜一頁精簡列印版・直式</div>
        <div class="page-divider"></div>

        <div class="body-grid">
          <div>
            <div class="image-box" id="p-image-box">
              <div class="image-placeholder" id="p-img-placeholder">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
                  <rect x="3" y="3" width="18" height="18" rx="2"/>
                  <circle cx="8.5" cy="8.5" r="1.5"/>
                  <polyline points="21 15 16 10 5 21"/>
                </svg>
                <span>上傳主視覺圖片</span>
              </div>
              <img id="p-img" src="" alt="" style="display:none; max-width:100%; max-height:100%; width:auto; height:auto; object-fit:contain;">
            </div>
            <div class="image-caption" id="p-img-caption">主視覺參考圖</div>
          </div>

          <div>
            <div class="overall-read">
              <div class="section-label">OVERALL READ</div>
              <p id="p-overall">（在左方填寫整體描述）</p>
            </div>
            <div class="six-dimensions">
              <div class="six-dim-header">六面向快速判讀</div>
              <div class="six-dim-grid">
                <div><div class="dim-label">氣質</div><div class="dim-value" id="p-dim-1">—</div></div>
                <div><div class="dim-label">色彩</div><div class="dim-value" id="p-dim-2">—</div></div>
                <div><div class="dim-label">材質</div><div class="dim-value" id="p-dim-3">—</div></div>
                <div><div class="dim-label">圖形</div><div class="dim-value" id="p-dim-4">—</div></div>
                <div><div class="dim-label">排版</div><div class="dim-value" id="p-dim-5">—</div></div>
                <div><div class="dim-label">風格</div><div class="dim-value" id="p-dim-6">—</div></div>
              </div>
            </div>
          </div>
        </div>

        <div class="section-header-row">
          <div class="section-title">核心 6 詞</div>
          <div class="section-hint">先記這組，再擴充到完整詞庫</div>
        </div>
        <div class="core-terms-grid" id="p-terms-grid"></div>

        <div class="summary-box">
          <div class="summary-header">
            <span class="summary-title">四句重點摘要</span>
            <span class="summary-note">可直接貼進你的分析筆記</span>
          </div>
          <ul class="summary-list">
            <li id="p-sum-1">（第一句摘要）</li>
            <li id="p-sum-2">（第二句摘要）</li>
            <li id="p-sum-3">（第三句摘要）</li>
            <li id="p-sum-4">（第四句摘要）</li>
          </ul>
        </div>

        <div class="page-footer">一頁版只保留最重要的觀察與詞彙，方便你印出、攜帶、課堂複習。</div>

      </div><!-- end pdf-page -->
    </div><!-- end preview-scaler -->
  </main>
</div>

<script>
/* ════════ RESPONSIVE SCALER ════════
   #pdf-page is always 794px wide (needed for PDF accuracy).
   On mobile we CSS-transform it down to fit the viewport.
*/
function scalePdfPage() {
  const page   = document.getElementById('pdf-page');
  const scaler = document.getElementById('preview-scaler');
  const isMobile = window.innerWidth < 768;

  if (isMobile) {
    const availW = window.innerWidth;      // full viewport width
    const pdfW   = 794;
    const scale  = availW / pdfW;
    page.style.transform       = `scale(${scale})`;
    page.style.transformOrigin = 'top left';
    // Collapse the scaler height so it doesn't leave dead space below
    scaler.style.height = (page.offsetHeight * scale) + 'px';
    scaler.style.width  = availW + 'px';
  } else {
    page.style.transform       = '';
    page.style.transformOrigin = '';
    scaler.style.height = '';
    scaler.style.width  = '';
  }
}

/* ════════ MOBILE PANEL TOGGLE ════════ */
function initMobileToggle() {
  const btn   = document.getElementById('mobile-toggle');
  const inner = document.getElementById('panel-inner');

  // Desktop: always show inner
  function syncDesktop() {
    if (window.innerWidth >= 768) {
      inner.classList.add('visible');
    }
  }

  btn.addEventListener('click', () => {
    const open = inner.classList.toggle('visible');
    btn.classList.toggle('open', open);
    btn.setAttribute('aria-expanded', String(open));
    setTimeout(scalePdfPage, 10); // re-calc after DOM settles
  });

  window.addEventListener('resize', () => {
    syncDesktop();
    scalePdfPage();
  });

  syncDesktop();
}

/* ════════ TERM FIELDS ════════ */
const TERM_CATS = ['氣質','色彩','材質','圖形','圖形','排版'];

function buildTermFields() {
  const c = document.getElementById('terms-fields');
  TERM_CATS.forEach((cat, i) => {
    c.innerHTML += `
      <div style="border:1px solid #3a3830;border-radius:3px;padding:8px 10px;margin-bottom:8px;">
        <div style="display:grid;grid-template-columns:60px 1fr;gap:6px;margin-bottom:6px;">
          <div class="field-group" style="margin:0">
            <label>類別 ${i+1}</label>
            <input type="text" id="f-tcat-${i}" value="${cat}" style="font-size:10px;">
          </div>
          <div class="field-group" style="margin:0">
            <label>英文核心詞</label>
            <input type="text" id="f-tword-${i}" placeholder="Keyword">
          </div>
        </div>
        <div class="field-group" style="margin:0">
          <label>一行解釋</label>
          <input type="text" id="f-tdesc-${i}" placeholder="簡短說明...">
        </div>
      </div>`;
  });
  renderTermsPreview();
}

function renderTermsPreview() {
  const grid = document.getElementById('p-terms-grid');
  grid.innerHTML = '';
  for (let i = 0; i < 6; i++) {
    const cat  = document.getElementById(`f-tcat-${i}`)?.value  || '—';
    const word = document.getElementById(`f-tword-${i}`)?.value || '—';
    const desc = document.getElementById(`f-tdesc-${i}`)?.value || '';
    grid.innerHTML += `
      <div class="term-card">
        <div class="term-category">${cat}</div>
        <div class="term-word">${word}</div>
        <div class="term-desc">${desc}</div>
      </div>`;
  }
}

/* ════════ LIVE SYNC ════════ */
function syncField(inputId, previewId) {
  const input   = document.getElementById(inputId);
  const preview = document.getElementById(previewId);
  if (!input || !preview) return;
  const update = () => { preview.textContent = input.value.trim() || '—'; };
  input.addEventListener('input', update);
  update();
}

function initSync() {
  const syncTitle = () => {
    const t = document.getElementById('f-title').value || '作品名稱';
    const y = document.getElementById('f-year').value  || '年份';
    document.getElementById('p-title').innerHTML = `${t}<br>${y}`;
  };
  document.getElementById('f-title').addEventListener('input', syncTitle);
  document.getElementById('f-year').addEventListener('input', syncTitle);
  syncTitle();

  [['f-subtitle','p-subtitle'],['f-author','p-author'],['f-series','p-series'],
   ['f-meta-note','p-meta-note'],['f-overall','p-overall'],['f-img-caption','p-img-caption'],
   ['f-dim-1','p-dim-1'],['f-dim-2','p-dim-2'],['f-dim-3','p-dim-3'],
   ['f-dim-4','p-dim-4'],['f-dim-5','p-dim-5'],['f-dim-6','p-dim-6'],
   ['f-sum-1','p-sum-1'],['f-sum-2','p-sum-2'],['f-sum-3','p-sum-3'],['f-sum-4','p-sum-4'],
  ].forEach(([a,b]) => syncField(a, b));

  document.getElementById('terms-fields').addEventListener('input', renderTermsPreview);
}

/* ════════ IMAGE UPLOAD ════════ */
function initImageUpload() {
  const input  = document.getElementById('img-input');
  const thumb  = document.getElementById('img-preview-thumb');
  const hint   = document.getElementById('upload-hint');
  const pImg   = document.getElementById('p-img');
  const pPlace = document.getElementById('p-img-placeholder');

  input.addEventListener('change', e => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = ev => {
      const src = ev.target.result;
      thumb.src = src; thumb.style.display = 'block'; hint.style.display = 'none';
      pImg.src = src;  pImg.style.display = 'block';  pPlace.style.display = 'none';
    };
    reader.readAsDataURL(file);
  });
}

/* ════════ PDF GENERATION ════════ */
async function generatePDF() {
  const loading = document.getElementById('loading');
  const btn     = document.getElementById('btn-pdf');
  loading.classList.add('show');
  btn.disabled = true;

  const pImg     = document.getElementById('p-img');
  const pBox     = document.getElementById('p-image-box');
  const hasImage = !!(pImg.src && pImg.style.display !== 'none');

  // Remove mobile scale transform so html2canvas captures full 794px
  const page = document.getElementById('pdf-page');
  const savedTransform = page.style.transform;
  const savedOrigin    = page.style.transformOrigin;
  page.style.transform = '';
  page.style.transformOrigin = '';

  try {
    const { jsPDF } = window.jspdf;
    const pdf   = new jsPDF({ orientation:'portrait', unit:'mm', format:'a4' });
    const pageW = pdf.internal.pageSize.getWidth();
    const pageH = pdf.internal.pageSize.getHeight();

    if (hasImage) pImg.style.visibility = 'hidden';

    const canvas = await html2canvas(page, {
      scale: 2,
      useCORS: true,
      allowTaint: true,
      backgroundColor: '#ffffff',
      logging: false,
      width: 794,
    });

    if (hasImage) pImg.style.visibility = 'visible';

    // Base layer
    pdf.addImage(canvas.toDataURL('image/jpeg', 0.95), 'JPEG', 0, 0, pageW, pageH);

    // Hi-res image overlay
    if (hasImage) {
      const pageRect = page.getBoundingClientRect();
      const boxRect  = pBox.getBoundingClientRect();
      const sx = pageW / page.offsetWidth;
      const sy = pageH / page.offsetHeight;

      const bx = (boxRect.left - pageRect.left) * sx;
      const by = (boxRect.top  - pageRect.top)  * sy;
      const bw = boxRect.width  * sx;
      const bh = boxRect.height * sy;

      const pad    = 4;
      const availW = bw - pad * 2;
      const availH = bh - pad * 2;
      const ratio  = (pImg.naturalWidth || 1) / (pImg.naturalHeight || 1);

      let dw, dh;
      if (availW / availH > ratio) { dh = availH; dw = dh * ratio; }
      else                         { dw = availW; dh = dw / ratio; }

      const dx = bx + (bw - dw) / 2;
      const dy = by + (bh - dh) / 2;

      pdf.setFillColor(249, 248, 246);
      pdf.rect(bx, by, bw, bh, 'F');
      pdf.setDrawColor(208, 204, 196);
      pdf.setLineWidth(0.2);
      pdf.rect(bx, by, bw, bh, 'S');
      const fmt = pImg.src.startsWith('data:image/png') ? 'PNG' : 'JPEG';
      pdf.addImage(pImg.src, fmt, dx, dy, dw, dh);
    }

    const title = document.getElementById('f-title').value || '視覺詞分析';
    const year  = document.getElementById('f-year').value  || '';
    pdf.save(`${title}${year ? '_'+year : ''}_分析.pdf`);

  } catch (err) {
    if (hasImage) pImg.style.visibility = 'visible';
    alert('PDF 生成失敗：' + err.message);
    console.error(err);
  }

  page.style.transform       = savedTransform;
  page.style.transformOrigin = savedOrigin;
  loading.classList.remove('show');
  btn.disabled = false;
}

/* ════════ RESET ════════ */
function resetAll() {
  if (!confirm('確定要清除所有填寫的資料？')) return;
  document.querySelectorAll('#panel-inner input[type=text], #panel-inner textarea')
    .forEach(el => { el.value = ''; el.dispatchEvent(new Event('input')); });
  document.getElementById('img-input').value = '';
  document.getElementById('img-preview-thumb').style.display = 'none';
  document.getElementById('upload-hint').style.display = 'block';
  const pi = document.getElementById('p-img');
  pi.style.display = 'none'; pi.src = '';
  document.getElementById('p-img-placeholder').style.display = 'flex';
}

/* ════════ INIT ════════ */
buildTermFields();
initSync();
initImageUpload();
initMobileToggle();
window.addEventListener('load', scalePdfPage);
document.getElementById('btn-pdf').addEventListener('click', generatePDF);
document.getElementById('btn-reset').addEventListener('click', resetAll);
</script>
</body>
</html>
