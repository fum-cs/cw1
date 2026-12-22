---
marp: true
theme: default
paginate: true
size: 16:9
transition: scrolldown
style: |

  /* custom transition: next slide rises straight up from below,
     current slide leaves straight up — simple, linear, no bounce/3d */
  @keyframes marp-outgoing-transition-scrolldown {
    0%   { transform: translateY(0); }
    100% { transform: translateY(-100%); }
  }
  @keyframes marp-incoming-transition-scrolldown {
    0%   { transform: translateY(100%); }
    100% { transform: translateY(0); }
  }
  @keyframes marp-outgoing-transition-backward-scrolldown {
    0%   { transform: translateY(0); }
    100% { transform: translateY(100%); }
  }
  @keyframes marp-incoming-transition-backward-scrolldown {
    0%   { transform: translateY(-100%); }
    100% { transform: translateY(0); }
  }
  @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Vazirmatn:wght@300;400;500;600;700;800;900&display=swap');

  /* انیمیشن‌های مینیمال اسلایدها */
  @keyframes blink-cursor {
    0%, 100% { opacity: 1; }
    50% { opacity: 0; }
  }
  @keyframes pulse-glow {
    0%, 100% { box-shadow: 0 0 18px rgba(56, 189, 248, 0.18), inset 0 0 12px rgba(56, 189, 248, 0.08); }
    50% { box-shadow: 0 0 32px rgba(52, 211, 153, 0.28), inset 0 0 18px rgba(52, 211, 153, 0.12); }
  }
  @keyframes float-node {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-7px); }
  }
  @keyframes scanline {
    0% { top: -15%; }
    100% { top: 115%; }
  }
  @keyframes shake-box {
    0%, 80%, 100% { transform: translateX(0) rotate(0deg); }
    85% { transform: translateX(-3px) rotate(-1deg); }
    90% { transform: translateX(3px) rotate(1deg); }
    95% { transform: translateX(-2px) rotate(0deg); }
  }
  @keyframes progress-fill {
    0% { width: 12%; }
    50% { width: 88%; }
    100% { width: 100%; }
  }
  @keyframes split-slide {
    0%, 100% { flex: 1; }
    50% { flex: 1.35; }
  }
  @keyframes binary-flicker {
    0%, 100% { opacity: 0.35; }
    50% { opacity: 1; color: var(--rose); }
  }
  @keyframes pipeline-pulse {
    0%, 100% { opacity: 0.45; transform: scaleX(0.92); }
    50% { opacity: 1; transform: scaleX(1.06); }
  }
  @keyframes bar-sweep {
    0%, 100% { width: 32%; }
    50% { width: 92%; }
  }

  /* پالت رنگی تیره علوم کامپیوتر */
  :root {
    --bg: #0b0e14;
    --bg-grid: rgba(56, 189, 248, 0.04);
    --bg-card: #121721;
    --bg-card-2: #171e2b;
    --bg-code: #090c10;
    --ink: #e2e8f0;
    --muted: #8b9bb4;
    --accent: #38bdf8;
    --green: #34d399;
    --amber: #fbbf24;
    --rose: #fb7185;
    --violet: #a78bfa;
    --rule: #1e293b;
    --rule-bright: #334155;
  }

  section {
    background-color: var(--bg);
    background-image:
      linear-gradient(to right, var(--bg-grid) 1px, transparent 1px),
      linear-gradient(to bottom, var(--bg-grid) 1px, transparent 1px);
    background-size: 32px 32px;
    color: var(--ink);
    direction: rtl;
    text-align: right;
    font-family: 'Vazirmatn', system-ui, sans-serif;
    font-size: 23px;
    line-height: 1.65;
    padding: 46px 64px;
    position: relative;
  }

  section::after {
    font-family: 'JetBrains Mono', monospace;
    font-size: 14px;
    color: var(--muted);
    background: var(--bg-card);
    border: 1px solid var(--rule);
    padding: 4px 12px;
    border-radius: 6px;
    bottom: 24px;
    left: 32px;
    right: auto;
    letter-spacing: 0.5px;
  }

  code, .mono { font-family: 'JetBrains Mono', ui-monospace, monospace; }

  code {
    background: rgba(56, 189, 248, 0.1);
    color: var(--accent);
    border: 1px solid rgba(56, 189, 248, 0.25);
    border-radius: 5px;
    padding: 1px 7px;
    direction: ltr;
    unicode-bidi: isolate;
    display: inline-block;
    font-size: 0.82em;
    font-weight: 500;
    line-height: 1.3;
  }

  .ltr {
    direction: ltr;
    unicode-bidi: isolate;
    display: inline-block;
  }

  h1, h2, h3 {
    font-family: 'Vazirmatn', sans-serif;
    text-align: right;
    color: #f8fafc;
    font-weight: 800;
    letter-spacing: -0.3px;
  }
  h1 { font-size: 48px; line-height: 1.2; }
  h2 {
    font-size: 30px;
    border-bottom: 1px solid var(--rule);
    padding-bottom: 14px;
    margin-bottom: 24px;
    position: relative;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  h2::after {
    content: "";
    position: absolute;
    bottom: -1px;
    right: 0;
    width: 96px;
    height: 2px;
    background: linear-gradient(to left, var(--accent), transparent);
  }
  h3 {
    font-size: 20px;
    color: var(--accent);
    font-weight: 700;
    margin: 0 0 12px 0;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .ic {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 34px;
    height: 34px;
    border-radius: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 15px;
    font-weight: 700;
    line-height: 1;
    direction: ltr;
    flex-shrink: 0;
    background: rgba(56, 189, 248, 0.12);
    color: var(--accent);
    border: 1px solid rgba(56, 189, 248, 0.35);
  }
  .ic-green  { background: rgba(52, 211, 153, 0.12); color: var(--green);  border-color: rgba(52, 211, 153, 0.35); }
  .ic-amber  { background: rgba(251, 191, 36, 0.12); color: var(--amber);  border-color: rgba(251, 191, 36, 0.35); }
  .ic-rose   { background: rgba(251, 113, 133, 0.12); color: var(--rose);   border-color: rgba(251, 113, 133, 0.35); }
  .ic-violet { background: rgba(167, 139, 250, 0.12); color: var(--violet); border-color: rgba(167, 139, 250, 0.35); }

  .ic-sm {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    border-radius: 6px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    font-weight: 700;
    line-height: 1;
    direction: ltr;
    background: rgba(56, 189, 248, 0.12);
    color: var(--accent);
    border: 1px solid rgba(56, 189, 248, 0.3);
  }

  /* --- Hero --- */
  .hero-wrap {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 48px;
    width: 100%;
    text-align: right;
  }
  .hero-text { flex: 1.2; }
  .hero-text h1 { font-size: 52px; margin: 12px 0; text-align: right; }
  .hero-text .subtitle { text-align: right; font-size: 21px; margin-bottom: 22px; }
  .hero-pills { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 16px; }
  .hero-pill {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--bg-card);
    border: 1px solid var(--rule-bright);
    border-radius: 8px;
    padding: 7px 14px;
    font-size: 15px;
    color: var(--ink);
  }
  .hero-pill .k { font-family: 'JetBrains Mono', monospace; font-weight: 700; color: var(--accent); direction: ltr; }
  .hero-pill.g .k { color: var(--green); }
  .hero-pill.a .k { color: var(--amber); }

  .hero-visual { flex: 0.9; display: flex; flex-direction: column; align-items: center; justify-content: center; }
  .anim-window {
    width: 100%;
    max-width: 390px;
    background: var(--bg-code);
    border: 1px solid rgba(56, 189, 248, 0.4);
    border-radius: 14px;
    padding: 18px 22px;
    direction: ltr;
    text-align: left;
    position: relative;
    overflow: hidden;
    animation: pulse-glow 4s ease-in-out infinite, float-node 5s ease-in-out infinite;
  }
  .anim-window::after {
    content: "";
    position: absolute;
    left: 0;
    right: 0;
    height: 2px;
    background: linear-gradient(to right, transparent, var(--accent), transparent);
    opacity: 0.6;
    animation: scanline 3.5s linear infinite;
  }
  .anim-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-bottom: 10px;
    margin-bottom: 12px;
    border-bottom: 1px solid var(--rule);
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--muted);
  }
  .anim-dots span { display: inline-block; width: 9px; height: 9px; border-radius: 50%; margin-right: 5px; }
  .anim-code { font-family: 'JetBrains Mono', monospace; font-size: 15px; line-height: 1.8; color: var(--ink); }
  .hero-meta {
    display: flex;
    gap: 18px;
    margin-top: 22px;
    font-size: 15px;
    color: var(--muted);
    font-family: 'JetBrains Mono', monospace;
    direction: ltr;
  }
  .hero-meta span strong { color: var(--green); }

  /* --- انیمیشن اسلاید ۲ --- */
  .pptx-diff-visual {
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 12px;
    background: var(--bg-code);
    border: 1px solid rgba(251, 113, 133, 0.35);
    border-radius: 12px;
    padding: 18px;
    direction: ltr;
    text-align: left;
    font-family: 'JetBrains Mono', monospace;
  }
  .bin-box {
    background: rgba(251, 113, 133, 0.08);
    border: 1px dashed rgba(251, 113, 133, 0.45);
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 13px;
    color: var(--muted);
    animation: shake-box 4s ease-in-out infinite;
  }
  .bin-line { display: flex; justify-content: space-between; font-size: 12px; }
  .bin-line .err { animation: binary-flicker 2.2s infinite; }
  .git-ok {
    background: rgba(52, 211, 153, 0.08);
    border: 1px solid rgba(52, 211, 153, 0.4);
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 13px;
    color: var(--green);
  }

  /* --- انیمیشن اسلاید ۴ --- */
  .install-visual {
    margin-top: 14px;
    background: var(--bg-code);
    border: 1px solid rgba(52, 211, 153, 0.35);
    border-radius: 10px;
    padding: 14px 18px;
    direction: ltr;
    text-align: left;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
  }
  .progress-track {
    width: 100%;
    height: 8px;
    background: var(--rule);
    border-radius: 99px;
    overflow: hidden;
    margin: 10px 0 6px 0;
  }
  .progress-bar {
    height: 100%;
    background: linear-gradient(to right, var(--accent), var(--green));
    border-radius: 99px;
    animation: progress-fill 3.5s ease-in-out infinite alternate;
  }

  /* --- انیمیشن اسلاید ۷: پایپ‌لاین رندر Markdown به اسلاید --- */
  .md-pipeline {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    background: var(--bg-code);
    border: 1px solid var(--rule-bright);
    border-radius: 10px;
    padding: 14px 18px;
    margin-top: 14px;
    direction: ltr;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
  }
  .pipe-node {
    background: var(--bg-card);
    border: 1px solid rgba(56, 189, 248, 0.35);
    border-radius: 8px;
    padding: 8px 14px;
    color: var(--ink);
    white-space: nowrap;
  }
  .pipe-node.ok {
    border-color: rgba(52, 211, 153, 0.45);
    color: var(--green);
  }
  .pipe-arrow {
    flex: 1;
    height: 2px;
    background: linear-gradient(to right, var(--accent), var(--green));
    position: relative;
    animation: pipeline-pulse 2.2s ease-in-out infinite;
  }

  /* --- انیمیشن اسلاید ۸ --- */
  .layout-preview {
    display: flex;
    gap: 10px;
    height: 110px;
    background: var(--bg-code);
    border: 1px solid var(--rule-bright);
    border-radius: 10px;
    padding: 12px;
    margin-top: 12px;
    direction: ltr;
  }
  .lp-img {
    flex: 1;
    background: linear-gradient(135deg, rgba(56, 189, 248, 0.2), rgba(52, 211, 153, 0.2));
    border: 1px dashed var(--accent);
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    color: var(--accent);
    animation: split-slide 4s ease-in-out infinite;
  }
  .lp-txt {
    flex: 1;
    background: var(--bg-card);
    border: 1px solid var(--rule);
    border-radius: 6px;
    padding: 12px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 7px;
  }
  .lp-line { height: 7px; border-radius: 4px; background: var(--rule-bright); }
  .lp-line.short { width: 55%; background: var(--green); opacity: 0.7; }

  /* --- انیمیشن اسلاید ۱۱: نوار مقایسه مینیمال --- */
  .compare-strip {
    width: 100%;
    max-width: 780px;
    margin: 0 auto 14px auto;
    background: var(--bg-code);
    border: 1px solid var(--rule-bright);
    border-radius: 10px;
    padding: 12px 18px;
    display: flex;
    align-items: center;
    gap: 16px;
    direction: ltr;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
  }
  .cmp-label { color: var(--green); white-space: nowrap; }
  .cmp-track {
    flex: 1;
    height: 7px;
    background: var(--rule);
    border-radius: 99px;
    overflow: hidden;
  }
  .cmp-fill {
    height: 100%;
    background: linear-gradient(to right, var(--amber), var(--accent), var(--green));
    border-radius: 99px;
    animation: bar-sweep 3.2s ease-in-out infinite;
  }
  .cmp-tag { color: var(--accent); white-space: nowrap; }

  ul, ol { text-align: right; padding-right: 0; margin: 0; list-style-position: inside; }
  li { margin-bottom: 8px; color: var(--ink); }
  li::marker { color: var(--green); font-family: 'JetBrains Mono', monospace; font-weight: 700; }

  p { margin: 0 0 12px 0; }
  strong { color: var(--amber); font-weight: 700; }

  /* --- جدول مدرن و متعادل --- */
  table, table th, table td { border: none !important; }
  table {
    direction: rtl;
    margin: 14px auto 0 auto;
    font-size: 18px;
    line-height: 1.45;
    border-collapse: collapse;
    width: 100%;
    background: var(--bg-card) !important;
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid var(--rule) !important;
    table-layout: fixed;
  }
  thead tr { background: var(--bg-card-2) !important; }
  th {
    color: var(--accent) !important;
    font-family: 'Vazirmatn', sans-serif;
    font-weight: 700;
    padding: 11px 18px;
    border-bottom: 1px solid var(--rule-bright) !important;
    text-align: right;
    vertical-align: middle;
  }
  tbody tr { background: var(--bg-card) !important; }
  tbody tr:nth-child(even) { background: rgba(255, 255, 255, 0.015) !important; }
  td {
    color: var(--ink) !important;
    padding: 11px 18px;
    border-bottom: 1px solid var(--rule) !important;
    text-align: right;
    vertical-align: middle;
  }
  tbody tr:last-child td { border-bottom: none !important; }
  td code, th code { direction: ltr; display: inline-block; line-height: 1.3; white-space: nowrap; }

  /* جدول جمع‌وتور اسلاید ۶ */
  section table.table-fm {
    display: table;
    width: 100%;
    max-width: 820px;
  }
  .table-fm th:first-child,
  .table-fm td:first-child {
    width: 26%;
    text-align: center;
  }
  .table-fm th:last-child,
  .table-fm td:last-child {
    width: 74%;
  }

  blockquote {
    background: rgba(18, 23, 33, 0.9);
    border: 1px solid var(--rule);
    border-right: 3px solid var(--green);
    border-left: none;
    border-radius: 8px;
    padding: 14px 20px;
    margin: 18px 0 0 0;
    color: var(--ink);
    font-size: 19px;
  }
  blockquote::before {
    content: "// NOTE";
    display: block;
    font-family: 'JetBrains Mono', monospace;
    color: var(--green);
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 1px;
    margin-bottom: 4px;
    direction: ltr;
    text-align: left;
  }

  .eyebrow-row { text-align: left; margin-bottom: 16px; }
  .eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-family: 'JetBrains Mono', monospace;
    direction: ltr;
    text-align: left;
    font-size: 14px;
    color: var(--muted);
    background: var(--bg-card);
    border: 1px solid var(--rule);
    border-radius: 6px;
    padding: 4px 12px;
    letter-spacing: 0.3px;
  }
  .eyebrow .addr { color: var(--accent); font-weight: 700; }

  .card {
    background: rgba(18, 23, 33, 0.85);
    border: 1px solid var(--rule);
    border-radius: 10px;
    padding: 20px 24px;
    box-sizing: border-box;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  }
  .card-mb { margin-bottom: 16px; }
  .card-closing { text-align: right; max-width: 640px; margin-top: 24px; }

  .cols { display: flex; gap: 20px; align-items: stretch; margin-bottom: 16px; }
  .cols > div { flex: 1; min-width: 0; box-sizing: border-box; align-self: stretch; }

  section.lead {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    background-image:
      radial-gradient(circle at 50% 45%, rgba(56, 189, 248, 0.08) 0%, transparent 60%),
      linear-gradient(to right, var(--bg-grid) 1px, transparent 1px),
      linear-gradient(to bottom, var(--bg-grid) 1px, transparent 1px);
  }
  section.lead h1, section.lead h2, section.lead p { text-align: center; }
  section.lead h2 { border-bottom: none; justify-content: center; }
  section.lead h2::after { display: none; }
  section.lead .hero-text h1,
  section.lead .hero-text p { text-align: right; }

  section.table-slide { display: flex; flex-direction: column; }
  .table-center-wrap {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    box-sizing: border-box;
  }
  .table-lg { width: auto !important; font-size: 20px !important; table-layout: auto !important; }
  .table-lg th { padding: 14px 20px !important; white-space: nowrap; }
  .table-lg td { padding: 14px 20px !important; }
  .table-lg td:nth-child(1), .table-lg td:nth-child(2) { white-space: nowrap; }

  .prompt {
    font-family: 'JetBrains Mono', monospace;
    direction: ltr;
    text-align: left;
    color: var(--ink);
    background: var(--bg-code);
    border: 1px solid var(--rule-bright);
    border-radius: 8px;
    padding: 10px 20px;
    font-size: 18px;
    margin-bottom: 18px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }
  .prompt .sym { color: var(--green); font-weight: 700; }
  .prompt .cursor { color: var(--accent); font-weight: 700; animation: blink-cursor 1s step-end infinite; }

  .subtitle { color: var(--muted); font-size: 21px; margin-top: 8px; font-weight: 400; }
  .desc { color: var(--muted); font-size: 20px; margin-bottom: 16px; }

  .code-block {
    font-family: 'JetBrains Mono', monospace;
    direction: ltr;
    text-align: left;
    background: var(--bg-code);
    border: 1px solid var(--rule-bright);
    border-radius: 10px;
    padding: 16px 22px;
    font-size: 17px;
    line-height: 1.85;
    box-sizing: border-box;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  }
  .code-block .dots { margin-bottom: 10px; padding-bottom: 8px; border-bottom: 1px solid var(--rule); }
  .code-block .dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 6px; }
  .dot-coral { background: var(--rose); }
  .dot-gold  { background: var(--amber); }
  .dot-teal  { background: var(--green); }
  .code-block-mt { margin-top: 10px; }

  .r { color: var(--rose); }
  .y { color: var(--amber); }
  .g { color: var(--green); }
  .b { color: var(--accent); }
  .cm { color: var(--muted); }

  /* ====== ارتقا: انیمیشن‌ها و نمایش‌های بصری ====== */
  .dc { font-size: 12px; color: var(--rose); } .ok-line { color: var(--green); } .st-line { color: var(--muted); font-size: 12px; }
  .w80 { width: 80%; }
  h2 .ic { animation: ic-pop 3s ease-in-out infinite; }
  @keyframes ic-pop { 0%,80%,100% { transform: none; } 88% { transform: scale(1.18) rotate(-6deg); } }
  @keyframes appear { 0% { opacity: .15; transform: translateY(6px); } 10%,90% { opacity: 1; transform: none; } 100% { opacity: .15; } }
  @keyframes lit { 0%,16% { border-color: var(--accent); background: rgba(56,189,248,.18); transform: translateY(-4px); } 24%,100% { transform: none; } }
  @keyframes in-left { 0% { transform: translateX(-40px); opacity: 0; } 20%,90% { transform: none; opacity: 1; } 100% { opacity: 0; } }
  @keyframes in-right { 0% { transform: translateX(40px); opacity: 0; } 20%,90% { transform: none; opacity: 1; } 100% { opacity: 0; } }

  .typed > span.row { display: block; animation: appear 7s ease-out infinite both; }
  .typed > span.row:nth-child(2) { animation-delay: 0.45s; }
  .typed > span.row:nth-child(3) { animation-delay: 0.90s; }
  .typed > span.row:nth-child(4) { animation-delay: 1.35s; }
  .typed > span.row:nth-child(5) { animation-delay: 1.80s; }
  .typed > span.row:nth-child(6) { animation-delay: 2.25s; }
  .typed > span.row:nth-child(7) { animation-delay: 2.70s; }

  .vis { display: flex; align-items: center; justify-content: center; gap: 14px; direction: ltr; margin-top: 12px; }
  .flow { background: var(--bg-code); border: 1px solid var(--rule-bright); border-radius: 10px; padding: 10px 14px; }
  .flow.rtl { direction: rtl; }
  .flowlabel { font-size: 14px; color: var(--muted); min-width: 92px; }
  .step { border: 1px solid var(--rule-bright); border-radius: 8px; padding: 4px 12px; font-size: 14px; background: var(--bg-card); white-space: nowrap; animation: lit 6s infinite; }
  .step.bad { color: var(--rose); } .step.good { color: var(--green); }
  .flowarrow { flex: 1; min-width: 18px; max-width: 70px; height: 2px; background: linear-gradient(to right, transparent, var(--accent)); animation: pipeline-pulse 1.8s ease-in-out infinite; }
  .flow .step:nth-of-type(2) { animation-delay: 1.0s; }
  .flow .step:nth-of-type(3) { animation-delay: 2.0s; }
  .flow .step:nth-of-type(4) { animation-delay: 3.0s; }
  .flow .step:nth-of-type(5) { animation-delay: 4.0s; }
  .flow .step:nth-of-type(6) { animation-delay: 5.0s; }

  /* اسلاید کوچک نمونه */
  .msw { display: flex; flex-direction: column; align-items: center; gap: 4px; }
  .mscap { font-size: 13px; color: var(--muted); direction: rtl; }
  .ms { position: relative; width: 168px; height: 94px; box-sizing: border-box; padding: 10px 12px; background: var(--bg-card-2); border: 1px solid var(--rule-bright);
        border-radius: 7px; overflow: hidden; display: flex; flex-direction: column; gap: 7px; direction: ltr; text-align: left; }
  .ms .t { height: 9px; width: 62%; border-radius: 4px; background: var(--accent); flex-shrink: 0; }
  .ms .ln { height: 5px; width: 90%; border-radius: 3px; background: #475569; flex-shrink: 0; }
  .ms .ln.s { width: 55%; } .ms .ln.m { width: 72%; } .ms .ln.hl { background: var(--amber); }
  .ms .pg { position: absolute; bottom: 4px; left: 8px; font-size: 10px; font-family: 'JetBrains Mono', monospace; color: var(--green); animation: binary-flicker 1.8s infinite; }
  .ms.black { background: #000; }
  .ms.center { align-items: center; justify-content: center; }
  .ms.dense { gap: 3px; padding: 6px 8px; border-color: var(--rose); animation: shake-box 4s ease-in-out infinite; }
  .ms.dense .ln { height: 4px; }
  .ms.clean { border-color: var(--green); }
  .ms.anim > * { animation: appear 6s ease-out infinite both; }
  .ms.anim > *:nth-child(2) { animation-delay: 0.50s; }
  .ms.anim > *:nth-child(3) { animation-delay: 1.00s; }
  .ms.anim > *:nth-child(4) { animation-delay: 1.50s; }
  .ms.anim > *:nth-child(5) { animation-delay: 2.00s; }

  .ms .full { position: absolute; inset: 0; background: linear-gradient(135deg, rgba(56,189,248,.45), rgba(52,211,153,.35)); animation: zoomfade 5s ease-in-out infinite; }
  @keyframes zoomfade { 50% { transform: scale(1.12); opacity: .7; } }
  .ms .half { position: absolute; top: 0; bottom: 0; width: 42%; background: linear-gradient(135deg, rgba(56,189,248,.5), rgba(52,211,153,.4)); }
  .ms .half.l { left: 0; animation: in-left 5s ease-out infinite; } .ms .half.r { right: 0; animation: in-right 5s ease-out infinite; }
  .ms.pl { padding-left: 82px; } .ms.pr { padding-right: 82px; }
  .ms .two { display: flex; gap: 8px; flex: 1; }
  .ms .col { flex: 1; display: flex; flex-direction: column; gap: 6px; border: 1px dashed var(--rule-bright); border-radius: 4px; padding: 5px; }
  .ms .two .col:first-child { animation: in-left 5s ease-out infinite; } .ms .two .col:last-child { animation: in-right 5s ease-out infinite; }

  /* شاخه‌شدن خروجی‌ها */
  .fan { display: flex; flex-direction: column; gap: 8px; }
  .fanrow { display: flex; align-items: center; gap: 10px; }
  .fanrow .flowarrow { width: 80px; flex: none; }
  .fan .fanrow:nth-child(1) .step { animation-delay: 1.2s; }
  .fan .fanrow:nth-child(2) .step { animation-delay: 2.4s; }
  .fan .fanrow:nth-child(3) .step { animation-delay: 3.6s; }

  .filebox { font-family: 'JetBrains Mono', monospace; border: 1px solid var(--accent); border-radius: 10px; padding: 14px 18px; background: var(--bg-code); animation: pulse-glow 4s ease-in-out infinite; }

  /* امتیاز نقطه‌ای در جدول */
  .pips { display: inline-flex; gap: 4px; direction: ltr; margin-left: 10px; vertical-align: middle; }
  .pips i { width: 8px; height: 8px; border-radius: 50%; background: var(--rule-bright); }
  .pips i.on { background: var(--green); animation: ic-pop 3s ease-in-out infinite; }

  .hub { display: flex; justify-content: center; align-items: center; gap: 0; direction: ltr; margin-top: 16px; }
  .hub .node { border: 1px solid var(--rule-bright); border-radius: 12px; padding: 10px 24px; background: var(--bg-code); font-family: 'JetBrains Mono', monospace; font-size: 17px; animation: float-node 4s ease-in-out infinite; }
  .hub .node.core { border-color: var(--accent); color: var(--accent); animation: pulse-glow 3s ease-in-out infinite; }
  .hub .flowarrow { flex: none; width: 90px; }
  .hub .flowarrow.back { transform: scaleX(-1); animation: none; }

  .board { gap: 8px; }
  .board .ms { width: 118px; height: 66px; padding: 8px; gap: 5px; animation: appear 8s ease-out infinite both; }
  .board .msw:nth-child(2) .ms { animation-delay: 0.6s; }
  .board .msw:nth-child(3) .ms { animation-delay: 1.2s; }
  .board .msw:nth-child(4) .ms { animation-delay: 1.8s; }
  .board .msw:nth-child(5) .ms { animation-delay: 2.4s; }
  .board .msw:nth-child(6) .ms { animation-delay: 3.0s; }
  .board .msw:nth-child(7) .ms { animation-delay: 3.6s; }

  .split { display: flex; gap: 20px; align-items: stretch; direction: ltr; }
  .split > .code-block { flex: 1.25; min-width: 0; }
  .split > .result { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px; border: 1px dashed var(--rule-bright); border-radius: 10px; }
  .result .ms { width: 290px; height: 163px; padding: 18px; gap: 10px; }
  .result .rt { font-size: 18px; font-weight: 800; color: #fff; direction: rtl; text-align: right; }
  .result .rl { font-size: 12px; direction: rtl; text-align: right; color: var(--ink); }
  .result .rc { font-family: 'JetBrains Mono', monospace; font-size: 11px; background: var(--bg-code); border-radius: 4px; padding: 3px 7px; color: var(--green); }

  section.compact h2 { margin: 0 0 12px 0; padding-bottom: 8px; }
  section.compact .eyebrow-row { margin-bottom: 8px; }
  section.compact .desc { margin-bottom: 8px; font-size: 18px; }
  section.compact .card { padding: 12px 20px; }
  section.compact .code-block { padding: 10px 18px; font-size: 15px; line-height: 1.65; }
  section.compact .cols { margin-bottom: 8px; }
  section.compact blockquote { margin-top: 10px; padding: 8px 18px; font-size: 17px; }
  section.compact li { margin-bottom: 3px; }
  section.compact .vis { margin-top: 8px; }
  section.compact table { margin-top: 4px; font-size: 16px; }
  section.compact th, section.compact td { padding: 6px 16px; }

  a { color: var(--accent); }
  .split.fm > .result { flex-direction: row; gap: 12px; }
  .split.fm .result .ms { width: 182px; height: 102px; padding: 12px; gap: 7px; }
  @media print { section *, section *::before, section *::after { animation: none !important; } }

  .floaty { animation: float-node 5s ease-in-out infinite; }

  /* ====== انیمیشن‌های ورود و ساخته‌شدن: فقط یک بار ====== */
  @keyframes enter-once { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }
  @keyframes pop-once { from { opacity: 0; transform: scale(.6); } to { opacity: 1; transform: scale(1); } }
  @keyframes left-once { from { opacity: 0; transform: translateX(-40px); } to { opacity: 1; transform: none; } }
  @keyframes right-once { from { opacity: 0; transform: translateX(40px); } to { opacity: 1; transform: none; } }
  @keyframes sweep-once { from { width: 8%; } to { width: 92%; } }

  .typed > span.row, .features > div, .terminal span, .ms.anim > *, .board .ms {
    animation-name: enter-once !important; animation-duration: .6s !important; animation-iteration-count: 1 !important; }
  .bdg { animation-name: pop-once !important; animation-duration: .6s !important; animation-iteration-count: 1 !important; }
  .ms .half.l, .ms .two .col:first-child { animation-name: left-once !important; animation-duration: 1s !important; animation-iteration-count: 1 !important; }
  .ms .half.r, .ms .two .col:last-child { animation-name: right-once !important; animation-duration: 1s !important; animation-iteration-count: 1 !important; }
  .cmp-fill { animation-name: sweep-once; animation-duration: 2s !important; animation-iteration-count: 1 !important; animation-fill-mode: forwards !important; }
  .timer .cmp-track .cmp-fill { animation-name: countdown !important; animation-duration: 6s !important; }

  /* نوارها، تایپ عنوان و هایلایت‌های نوبتی: یک دور کامل و تمام */
  .progress-bar, .half, .meter .weak, .meter .strong, .level, .typewriter .t1, .cell, h2 .ic, .pips i.on,
  .sweep .mini-row:not(.mini-head), .seq .card li, .todo li, .mistakes li, .jump span, .step {
    animation-iteration-count: 1 !important; }
---


<!-- _class: lead -->

<div class="hero-wrap">
<div class="hero-text">
<div class="prompt"><span class="sym">$</span> marp build slides.md --theme=dark-cs<span class="cursor">_</span></div>
<h1>ساخت اسلاید با <span class="b">Marp</span></h1>
<p class="subtitle">از یک فایل <code>.md</code> ساده تا یک ارائه‌ی حرفه‌ای، خوانا و قابل کنترل نسخه — کارگاه کامپیوتر ۱ / مبانی برنامه‌سازی</p>
<div class="hero-pills">
<div class="hero-pill"><span class="k">&lt;/&gt;</span> رنگ‌بندی کد</div>
<div class="hero-pill g"><span class="k">git</span> کنترل نسخه</div>
<div class="hero-pill a"><span class="k">-&gt;</span> خروجی PDF / HTML</div>
</div>
<div class="hero-meta">
<span><strong>#slides:</strong> 16</span>
<span><strong>engine:</strong> Marp Core</span>
<span><strong>font:</strong> Vazirmatn</span>
</div>
</div>
<div class="hero-visual">
<div class="anim-window">
<div class="anim-bar">
<div class="anim-dots">
<span class="dot-coral"></span><span class="dot-gold"></span><span class="dot-teal"></span>
</div>
<span>presentation.md</span>
</div>
<div class="anim-code typed">
<span class="row"><span class="g">---</span></span>
<span class="row"><span class="r">marp</span>: <span class="y">true</span></span>
<span class="row"><span class="r">theme</span>: <span class="y">dark-cs</span></span>
<span class="row"><span class="r">paginate</span>: <span class="y">true</span></span>
<span class="row"><span class="g">---</span></span>
<span class="row"><span class="b"># Hello, CS World!</span></span>
<span class="row"><span class="cm">// Write slides in code</span><span class="cursor b">_</span></span>
</div>
</div>
</div>
</div>

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x00</span> // powerpoint_problem()</span></div>

## <span class="ic ic-rose">!</span> مشکل PowerPoint برای برنامه‌نویس‌ها

<div class="cols">
<div class="card">

ساخت اسلاید در PowerPoint یعنی: کلیک، درگ‌ودراپ، تنظیم دستی هر باکس متن. وقتی می‌خواید یک قطعه کد رو توی اسلاید بذارید، رنگی نمی‌شه، فونتش به‌هم می‌ریزه، و کپی-پیست از <bdi class="ltr">VS Code</bdi> معمولاً فرمتش خراب می‌شه.

- فایل‌های <code>.pptx</code> باینری‌اند ← قابل ردیابی در <bdi class="ltr">Git</bdi> نیستن

</div>
<div class="pptx-diff-visual">
<div class="dc">$ git diff slides.pptx</div>
<div class="bin-box">
<div class="bin-line"><span>01001101</span><span class="err">ERR: binary</span></div>
<div class="bin-line"><span>11010010</span><span>no diff</span></div>
</div>
<div class="git-ok">+ # Slide in Markdown (OK)</div>
</div>
</div>

<div class="vis flow">
<span class="flowlabel">PowerPoint</span>
<span class="step bad">کلیک</span><span class="flowarrow"></span><span class="step bad">درگ</span><span class="flowarrow"></span><span class="step bad">تنظیم دستی</span><span class="flowarrow"></span><span class="step bad">فرمت خراب</span>
</div>
<div class="vis flow">
<span class="flowlabel">Marp</span>
<span class="step good">متن بنویس</span><span class="flowarrow"></span><span class="step good">خروجی بگیر</span>
</div>

> همین ارائه‌ای که الان دارید می‌بینید با Marp ساخته شده!

---


<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x01</span> // what_is_marp()</span></div>

## <span class="ic">#</span> Marp چیست؟

<div class="card">

* مخفف **Markdown Presentation Ecosystem**
* ابزاری که فایل <code>.md</code> معمولی رو به یک ارائه‌ی کامل <bdi class="ltr">(PDF / PPTX / HTML)</bdi> تبدیل می‌کنه
* فلسفه‌ش: «اسلاید بسازید، نه اینکه با ماوس مبارزه کنید»
* به‌صورت افزونه در <bdi class="ltr">VS Code</bdi> (<bdi class="ltr"><code>Marp for VS Code</code></bdi>) یا از طریق <bdi class="ltr">CLI</bdi> قابل استفاده‌ست
* خروجی قابل <bdi class="ltr">export</bdi> به <bdi class="ltr">PDF</bdi>، <bdi class="ltr">PPTX</bdi>، یا حتی یک صفحه‌ی <bdi class="ltr">HTML</bdi> تعاملی

</div>

<div class="vis ">
<div class="filebox">slides.md</div>
<span class="flowarrow"></span>
<div class="filebox">Marp</div>
<div class="fan"><div class="fanrow"><span class="flowarrow"></span><span class="step good">PDF</span></div><div class="fanrow"><span class="flowarrow"></span><span class="step good">PPTX</span></div><div class="fanrow"><span class="flowarrow"></span><span class="step good">HTML</span></div></div>
</div>

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x02</span> // install_setup()</span></div>

## <span class="ic ic-green">&gt;_</span> نصب و راه‌اندازی

<div class="cols">
<div class="card">
<h3><span class="ic-sm">::</span> مراحل</h3>

1) باز کردن <bdi class="ltr">VS Code</bdi>
2) رفتن به تب <bdi class="ltr">Extensions</bdi> (<bdi class="ltr"><code>Ctrl+Shift+X</code></bdi>)
3) جستجوی <code>Marp for VS Code</code> و نصب
4) ساخت یک فایل جدید با پسوند <code>.md</code>
5) اضافه کردن خط زیر در ابتدای فایل

</div>

<div>
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">&#45;&#45;&#45;</span><br>
<span class="r">marp</span>: <span class="y">true</span><br>
<span class="g">&#45;&#45;&#45;</span>
</div>
<div class="install-visual">
<div class="ok-line">&gt; Installing marp-team.marp-vscode...</div>
<div class="progress-track"><div class="progress-bar"></div></div>
<div class="st-line">Status: ready to preview</div>
</div>
</div>
</div>

<div class="vis flow">
<span class="step ">VS Code</span><span class="flowarrow"></span><span class="step ">Extensions</span><span class="flowarrow"></span><span class="step ">Install</span><span class="flowarrow"></span><span class="step ">slides.md</span><span class="flowarrow"></span><span class="step good">marp: true</span>
</div>

> بعد از این، آیکون پیش‌نمایش Marp در گوشه‌ی بالای <bdi class="ltr">VS Code</bdi> ظاهر می‌شه — با کلیک روش، ارائه رو زنده می‌بینید.

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x03</span> // slide_separator()</span></div>

## <span class="ic ic-amber">--</span> جدا کردن اسلایدها

<p class="desc">مهم‌ترین قانون Marp: هر اسلاید با یک خط <code>---</code> از اسلاید بعدی جدا می‌شه (همون خط افقی که در بخش قبل یاد گرفتیم!)</p>

<div class="split">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r"># </span><span class="cm">اسلاید اول</span><br>
<span class="cm">محتوای اسلاید اول</span><br><br>
<span class="g">&#45;&#45;&#45;</span><br><br>
<span class="r"># </span><span class="cm">اسلاید دوم</span><br>
<span class="cm">محتوای اسلاید دوم</span>
</div>
<div class="result"><div class="msw"><div class="ms "><div class="t"></div><div class="ln "></div><div class="ln m"></div></div><div class="mscap">اسلاید ۱</div></div><span class="step good">--- = برش</span><div class="msw"><div class="ms "><div class="t"></div><div class="ln m"></div><div class="ln s"></div></div><div class="mscap">اسلاید ۲</div></div></div>
</div>

> قبل از <code>---</code> یک خط خالی بذارید، وگرنه خط بالاییش به‌جای جداشدن، تیتر سطح ۲ می‌شه.

---


<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x04</span> // front_matter()</span></div>

## <span class="ic ic-violet">{}</span> Front Matter: تنظیمات کلی ارائه

<p class="desc">بالای فایل، بین دو خط <code>---</code>، می‌شه تنظیمات سراسری ارائه رو مشخص کرد:</p>

<div class="split fm">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">&#45;&#45;&#45;</span><br>
<span class="r">marp</span>: <span class="y">true</span><br>
<span class="r">theme</span>: <span class="y">default</span><br>
<span class="r">paginate</span>: <span class="y">true</span><br>
<span class="r">backgroundColor</span>: <span class="y">#0b0e14</span><br>
<span class="g">&#45;&#45;&#45;</span>
</div>
<div class="result"><div class="msw"><div class="ms black"><div class="t"></div><div class="ln "></div><div class="ln m"></div><span class="pg">1</span></div><div class="mscap">اثر تنظیمات روی همه‌ی اسلایدها</div></div><div class="msw"><div class="ms black"><div class="t"></div><div class="ln m"></div><div class="ln s"></div><span class="pg">2</span></div><div class="mscap">paginate: شماره‌ی خودکار</div></div></div>
</div>

<table class="table-fm">
<thead><tr><th>گزینه</th><th>کاربرد</th></tr></thead>
<tbody>
<tr><td><code>theme</code></td><td>قالب ظاهری <bdi class="ltr">(<code>default</code>, <code>gaia</code>, <code>uncover</code>)</bdi></td></tr>
<tr><td><code>paginate</code></td><td>نمایش شماره‌ی اسلاید</td></tr>
<tr><td><code>backgroundColor</code></td><td>رنگ پس‌زمینه‌ی پیش‌فرض</td></tr>
</tbody>
</table>

---


<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x05</span> // markdown_on_slides()</span></div>

## <span class="ic">&lt;/&gt;</span> همون سینتکس Markdown، حالا روی اسلاید!

<p class="desc">خبر خوب: هرچی هفته‌ی قبل یاد گرفتید، اینجا عیناً کار می‌کنه:</p>

<div class="split">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r"># </span><span class="cm">عنوان اسلاید</span><br><br>
<span class="r">- </span><span class="cm">لیست نکات </span><bdi><span class="cm">**مهم**</span></bdi><br>
<span class="r">- </span><span class="cm">با </span><bdi><span class="cm">_تاکید_</span></bdi><span class="cm"> روی کلمات</span><br>
<span class="cm">```c</span><br>
<span class="r">int</span> <span class="g">fib</span>(<span class="r">int</span> n) {<br>
&nbsp;&nbsp;<span class="r">return</span> n &lt; 2 ? n : fib(n-1) + fib(n-2);<br>
}<br>
<span class="cm">```</span>
</div>
<div class="result"><div class="ms anim"><div class="rt">عنوان اسلاید</div><div class="rl">• لیست نکات <strong>مهم</strong></div><div class="rl">• با <em>تاکید</em> روی کلمات</div><div class="rc">int fib(int n) { ... }</div></div><div class="mscap">نتیجه روی اسلاید</div></div>
</div>

<div class="md-pipeline">
<div class="pipe-node">slides.md</div>
<div class="pipe-arrow"></div>
<div class="pipe-node">Syntax Parser</div>
<div class="pipe-arrow"></div>
<div class="pipe-node ok">Slide Render</div>
</div>

---


<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x06</span> // per_slide_style()</span></div>

## <span class="ic ic-amber">/*</span> کنترل ظاهر هر اسلاید به‌صورت جداگانه

<p class="desc">می‌شه برای هر اسلاید تنظیمات خاص خودش رو (با کامنت HTML) نوشت:</p>

<div class="cols">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">&#45;&#45;&#45;</span><br>
<span class="cm">&lt;!-- _backgroundColor: #000 --&gt;</span><br>
<span class="cm">&lt;!-- _color: #fff --&gt;</span><br><br>
<span class="r"># </span><span class="cm">این اسلاید پس‌زمینه‌ی مشکی دارد</span>
</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="cm">&lt;!-- _class: lead --&gt;</span><br>
<span class="r"># </span><span class="cm">اسلاید وسط‌چین بزرگ</span>
</div>
</div>

<div class="vis ">
<div class="msw"><div class="ms black"><div class="t"></div><div class="ln "></div><div class="ln m"></div></div><div class="mscap">فقط همین اسلاید مشکی</div></div>
<div class="msw"><div class="ms "><div class="t"></div><div class="ln "></div><div class="ln m"></div></div><div class="mscap">اسلاید بعدی عادی</div></div>
<div class="msw"><div class="ms center"><div class="t"></div><div class="ln s"></div></div><div class="mscap">lead: وسط‌چین</div></div>
</div>

> خط زیرِ <code>_</code> یعنی «فقط همین اسلاید»؛ بدون آن، تنظیم روی اسلایدهای بعدی هم می‌مونه.

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x07</span> // background_images()</span></div>

## <span class="ic ic-green">[]</span> تصاویر پس‌زمینه و چیدمان

<div class="code-block card-mb">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
![<span class="g">bg</span>](<span class="y">./images/photo.jpg</span>) &nbsp;&nbsp;<span class="cm">// تصویر تمام‌صفحه</span><br>
![<span class="g">bg left</span>](<span class="y">./images/diagram.png</span>) &nbsp;<span class="cm">// چیدمان نصفه (Split Layout)</span><br>
![<span class="g">bg right</span>](<span class="y">./images/diagram.png</span>) <span class="cm">// تصویر در سمت راست</span>
</div>

<div class="card">
<h3><span class="ic-sm">|</span> هر دستور چه شکلی می‌سازه؟</h3>
<div class="vis ">
<div class="msw"><div class="ms "><div class="full"></div><div class="t"></div><div class="ln "></div></div><div class="mscap">bg</div></div>
<div class="msw"><div class="ms pl"><div class="half l"></div><div class="t"></div><div class="ln "></div><div class="ln m"></div></div><div class="mscap">bg left</div></div>
<div class="msw"><div class="ms pr"><div class="half r"></div><div class="t"></div><div class="ln "></div><div class="ln m"></div></div><div class="mscap">bg right</div></div>
</div>
</div>

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x08</span> // raw_html_columns()</span></div>

## <span class="ic">||</span> چیدمان دو ستونه با HTML خام

<p class="desc">چون Markdown اصولاً Superset‌ای از HTML هست، می‌شه دو تا <code>&lt;div&gt;</code> کنار هم گذاشت:</p>

<div class="cols">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="cm">&lt;div&gt;</span><br><br>
<span class="r">## </span><span class="cm">ستون چپ</span><br>
<span class="r">- </span><span class="cm">نکته یک</span><br>
<span class="r">- </span><span class="cm">نکته دو</span><br>
<span class="cm">&lt;/div&gt;</span>
</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="cm">&lt;div&gt;</span><br><br>
<span class="r">## </span><span class="cm">ستون راست</span><br>
<span class="cm">```c</span><br>
<span class="r">int</span> <span class="g">main</span>() { <span class="r">return</span> 0; }<br>
<span class="cm">```</span><br>
<span class="cm">&lt;/div&gt;</span>
</div>
</div>

<div class="vis ">
<div class="msw"><div class="ms "><div class="t"></div><div class="ln s"></div><div class="t"></div><div class="ln s"></div></div><div class="mscap">بدون flex: زیر هم</div></div>
<span class="flowarrow"></span>
<div class="msw"><div class="ms "><div class="two"><div class="col"><div class="ln "></div><div class="ln m"></div><div class="ln "></div></div><div class="col"><div class="ln m"></div><div class="ln "></div><div class="ln s"></div></div></div></div><div class="mscap">با flex: کنار هم</div></div>
</div>

> دو تا <code>&lt;div&gt;</code> رو داخل <code>&lt;div style="display: flex;"&gt;</code> بذارید. برای اعمال <code>style</code> باید HTML فعال باشه (<bdi class="ltr"><code>--html</code></bdi> در CLI یا تنظیم HTML در افزونه).

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x09</span> // export()</span></div>

## <span class="ic ic-violet">-&gt;</span> خروجی گرفتن (<bdi class="ltr">Export</bdi>)

<p class="desc">از پالت دستورات <bdi class="ltr">VS Code</bdi> (<bdi class="ltr"><code>Ctrl+Shift+P</code></bdi>) دستور زیر رو بزنید:</p>

<div class="cols">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">Marp: Export slide deck</span>
</div>

<div class="card">
<h3><span class="ic-sm">.</span> فرمت‌های خروجی</h3>

- **PDF** — برای ارسال و پرینت
- **PPTX** — برای PowerPoint (هر اسلاید یک تصویر)
- **HTML** — برای انتشار آنلاین

</div>
</div>

<div class="vis flow">
<span class="step">slides.md</span>
<span class="flowarrow"></span>
<span class="step">Marp</span>
<span class="flowarrow"></span>
<span class="step bad">.pdf</span>
<span class="step">.pptx</span>
<span class="step good">.html</span>
</div>

<p class="desc">یا از طریق ترمینال با <bdi class="ltr">CLI</bdi>:</p>

<div class="code-block code-block-mt">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">npx @marp-team/marp-cli slides.md -o output.pdf</span>
</div>

---


<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0A</span> // pro_tips()</span></div>

## <span class="ic ic-amber">*</span> نکات حرفه‌ای برای ارائه‌های تمیز

<div class="card">

* محتوای هر اسلاید رو کم نگه دارید — Marp برای «کد و مفاهیم فنی» ساخته شده، نه متن‌های طولانی
* از تم <code>gaia</code> یا <code>uncover</code> برای ظاهر مدرن‌تر استفاده کنید
* شماره‌ی صفحه (<bdi class="ltr"><code>paginate: true</code></bdi>) رو همیشه فعال کنید — به مخاطب کمک می‌کنه ردیابی کنه کجای ارائه هستید
* اسلاید عنوان رو با <code>_class: lead</code> جدا و متفاوت طراحی کنید

</div>

<div class="vis ">
<div class="msw"><div class="ms dense"><div class="t"></div><div class="ln "></div><div class="ln "></div><div class="ln "></div><div class="ln "></div><div class="ln "></div><div class="ln "></div><div class="ln "></div><div class="ln "></div></div><div class="mscap">❌ شلوغ</div></div>
<span class="flowarrow"></span>
<div class="msw"><div class="ms clean anim"><div class="t"></div><div class="ln m"></div><div class="ln hl s"></div></div><div class="mscap">✅ خلوت</div></div>
</div>

---

<!-- _class: table-slide -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0B</span> // marp_vs_powerpoint()</span></div>

## <span class="ic">==</span> مقایسه‌ی نهایی: Marp در برابر PowerPoint

<div class="compare-strip">
<span class="cmp-label">DX &amp; Git</span>
<div class="cmp-track"><div class="cmp-fill"></div></div>
<span class="cmp-tag">Marp &gt;&gt; PPTX</span>
</div>

<div class="table-center-wrap">
<table class="table-lg">
<thead>
<tr><th>معیار</th><th>PowerPoint</th><th>Marp</th></tr>
</thead>
<tbody>
<tr><td>نمایش کد</td><td><span class="pips"><i class="on"></i><i class=""></i><i class=""></i></span> ضعیف</td><td><span class="pips"><i class="on"></i><i class="on"></i><i class="on"></i></span> عالی (رنگی و خوانا)</td></tr>
<tr><td>کنترل نسخه (<bdi class="ltr">Git</bdi>)</td><td><span class="pips"><i class=""></i><i class=""></i><i class=""></i></span> غیرممکن</td><td><span class="pips"><i class="on"></i><i class="on"></i><i class="on"></i></span> کامل (فایل متنی)</td></tr>
<tr><td>سرعت ساخت اسلاید ساده</td><td><span class="pips"><i class="on"></i><i class=""></i><i class=""></i></span> کند</td><td><span class="pips"><i class="on"></i><i class="on"></i><i class="on"></i></span> خیلی سریع</td></tr>
<tr><td>طراحی گرافیکی پیچیده</td><td><span class="pips"><i class="on"></i><i class="on"></i><i class="on"></i></span> قوی</td><td><span class="pips"><i class="on"></i><i class=""></i><i class=""></i></span> محدود</td></tr>
<tr><td>مناسب برای</td><td>ارائه‌های شرکتی/گرافیکی</td><td>ارائه‌های فنی و آموزشی</td></tr>
</tbody>
</table>
</div>

---

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0C</span> // final_summary()</span></div>

## <span class="ic">++</span> جمع‌بندی کل مبحث (هر سه بخش)

<div class="card">

* **Markdown** → زبان مشترک نوشتن متن ساختاریافته
* **README** → کاربرد مستقیم Markdown برای معرفی پروژه
* **Marp** → همون سینتکس، این‌بار برای ساخت ارائه
* یک مهارت (سینتکس Markdown)، سه کاربرد متفاوت — این دقیقاً همون چیزیه که این سه جلسه قراره منتقل کنه

</div>

<div class="hub"><div class="node">README.md</div><span class="flowarrow back"></span><div class="node core">Markdown</div><span class="flowarrow"></span><div class="node">slides.md</div></div>

---

<!-- _class: compact -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0D</span> // final_exercise()</span></div>

## <span class="ic ic-green">ok</span> تمرین آخر: زندگی‌نامه‌ی پیشگامان علوم کامپیوتر

<p class="desc">با استفاده از <strong>Marp</strong>، یک ارائه‌ی ۵ تا ۷ اسلایدی درباره زندگی‌نامه و دستاوردهای یکی از دو پیشگام بزرگ علوم کامپیوتر، <strong>جان فون نیومان</strong> یا <strong>آلن تورینگ</strong>، طراحی کنید.</p>

<div class="card card-mb">

1) یک اسلاید عنوان جذاب با کلاس <code>lead</code> (نام، تصویر و بازه زمانی زندگی)
2) معرفی کوتاه، تحصیلات و مهم‌ترین دستاوردهای علمی (مثلاً معماری فون نیومان یا ماشین تورینگ)
3) استفاده از حداقل یک **چیدمان دو ستونه** یا **تصویر پس‌زمینه** (<code>bg left</code> / <code>bg right</code>)
4) درج یک نقل‌قول ماندگار از آن دانشمند و خروجی نهایی به‌صورت <bdi class="ltr"><code>PDF</code></bdi>

</div>

<div class="vis board">
<div class="msw"><div class="ms center"><div class="t"></div><div class="ln s"></div></div><div class="mscap">عنوان</div></div>
<div class="msw"><div class="ms "><div class="t"></div><div class="ln "></div><div class="ln m"></div></div><div class="mscap">زندگی</div></div>
<div class="msw"><div class="ms pr"><div class="half r"></div><div class="t"></div><div class="ln "></div></div><div class="mscap">دستاورد</div></div>
<div class="msw"><div class="ms "><div class="two"><div class="col"><div class="ln "></div></div><div class="col"><div class="ln "></div></div></div></div><div class="mscap">دو ستون</div></div>
<div class="msw"><div class="ms center"><div class="ln hl"></div><div class="ln hl m"></div></div><div class="mscap">نقل‌قول</div></div>
<div class="msw"><div class="ms center"><div class="t"></div><div class="ln s"></div></div><div class="mscap">PDF</div></div>
</div>

> خلاقیت در انتخاب رنگ‌بندی و چیدمان امتیاز ویژه دارد!

---

<!-- _class: lead -->

<div class="prompt"><span class="sym">$</span> cat resources.md<span class="cursor">_</span></div>

# منابع بیشتر

<div class="card card-closing floaty">
<h3><span class="ic-sm">@</span> برای مطالعه بیشتر</h3>

- مستندات رسمی: [Marp](https://marp.app)
- افزونه‌ی VS Code: [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
- گالری تم‌ها: [Marp Themes](https://github.com/marp-team/marp-core/tree/main/themes)

</div>
