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

  /* ====== اجزای اختصاصی ارائه‌ی Markdown ====== */
  a { color: var(--accent); text-decoration: none; border-bottom: 1px dashed rgba(56,189,248,.5); }
  .i { display: inline-block; width: 20px; height: 20px; background: currentColor;
       -webkit-mask-repeat: no-repeat; mask-repeat: no-repeat; -webkit-mask-size: contain; mask-size: contain; }
  .ic-sm .i { width: 15px; height: 15px; }
  .i-question { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Ccircle%20cx%3D%2712%27%20cy%3D%2712%27%20r%3D%279%27/%3E%3Cpath%20d%3D%27M9.5%209.5a2.5%202.5%200%201%201%203.5%202.3c-.7.3-1%20.9-1%201.7%27/%3E%3Cpath%20d%3D%27M12%2017h.01%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Ccircle%20cx%3D%2712%27%20cy%3D%2712%27%20r%3D%279%27/%3E%3Cpath%20d%3D%27M9.5%209.5a2.5%202.5%200%201%201%203.5%202.3c-.7.3-1%20.9-1%201.7%27/%3E%3Cpath%20d%3D%27M12%2017h.01%27/%3E%3C/svg%3E"); }
  .i-md { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%272%27%20y%3D%275%27%20width%3D%2720%27%20height%3D%2714%27%20rx%3D%272%27/%3E%3Cpath%20d%3D%27M6%2015V9l3%203%203-3v6M17%209v6m-2.500-2.500L17%2015l2.500-2.500%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%272%27%20y%3D%275%27%20width%3D%2720%27%20height%3D%2714%27%20rx%3D%272%27/%3E%3Cpath%20d%3D%27M6%2015V9l3%203%203-3v6M17%209v6m-2.500-2.500L17%2015l2.500-2.500%27/%3E%3C/svg%3E"); }
  .i-compare { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M4%208h15m-4-4%204%204-4%204M20%2016H5m4-4-4%204%204%204%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M4%208h15m-4-4%204%204-4%204M20%2016H5m4-4-4%204%204%204%27/%3E%3C/svg%3E"); }
  .i-heading { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M6%204v16M18%204v16M6%2012h12%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M6%204v16M18%204v16M6%2012h12%27/%3E%3C/svg%3E"); }
  .i-bold { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M7%205h6a3.500%203.500%200%200%201%200%207H7zM7%2012h7a3.500%203.500%200%200%201%200%207H7z%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M7%205h6a3.500%203.500%200%200%201%200%207H7zM7%2012h7a3.500%203.500%200%200%201%200%207H7z%27/%3E%3C/svg%3E"); }
  .i-list { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M9%206h11M9%2012h11M9%2018h11M4%206h.01M4%2012h.01M4%2018h.01%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M9%206h11M9%2012h11M9%2018h11M4%206h.01M4%2012h.01M4%2018h.01%27/%3E%3C/svg%3E"); }
  .i-check { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%273%27%20y%3D%273%27%20width%3D%2718%27%20height%3D%2718%27%20rx%3D%274%27/%3E%3Cpath%20d%3D%27m8%2012%203%203%205-6%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%273%27%20y%3D%273%27%20width%3D%2718%27%20height%3D%2718%27%20rx%3D%274%27/%3E%3Cpath%20d%3D%27m8%2012%203%203%205-6%27/%3E%3C/svg%3E"); }
  .i-link { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M10%2014a4%204%200%200%200%206%20.5l3-3a4%204%200%200%200-5.700-5.700l-1.500%201.500%27/%3E%3Cpath%20d%3D%27M14%2010a4%204%200%200%200-6-.5l-3%203a4%204%200%200%200%205.700%205.700l1.500-1.500%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M10%2014a4%204%200%200%200%206%20.5l3-3a4%204%200%200%200-5.700-5.700l-1.500%201.500%27/%3E%3Cpath%20d%3D%27M14%2010a4%204%200%200%200-6-.5l-3%203a4%204%200%200%200%205.700%205.700l1.500-1.500%27/%3E%3C/svg%3E"); }
  .i-image { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%273%27%20y%3D%274%27%20width%3D%2718%27%20height%3D%2716%27%20rx%3D%273%27/%3E%3Ccircle%20cx%3D%279%27%20cy%3D%2710%27%20r%3D%271.500%27/%3E%3Cpath%20d%3D%27m21%2016-5-5-9%209%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%273%27%20y%3D%274%27%20width%3D%2718%27%20height%3D%2716%27%20rx%3D%273%27/%3E%3Ccircle%20cx%3D%279%27%20cy%3D%2710%27%20r%3D%271.500%27/%3E%3Cpath%20d%3D%27m21%2016-5-5-9%209%27/%3E%3C/svg%3E"); }
  .i-code { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27m8%207-5%205%205%205M16%207l5%205-5%205M14%204l-4%2016%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27m8%207-5%205%205%205M16%207l5%205-5%205M14%204l-4%2016%27/%3E%3C/svg%3E"); }
  .i-table { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%273%27%20y%3D%274%27%20width%3D%2718%27%20height%3D%2716%27%20rx%3D%272%27/%3E%3Cpath%20d%3D%27M3%2010h18M3%2015h18M10%204v16%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Crect%20x%3D%273%27%20y%3D%274%27%20width%3D%2718%27%20height%3D%2716%27%20rx%3D%272%27/%3E%3Cpath%20d%3D%27M3%2010h18M3%2015h18M10%204v16%27/%3E%3C/svg%3E"); }
  .i-quote { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M10%207H5v6h5v-2c0%203-1.500%205-4%206M20%207h-5v6h5v-2c0%203-1.500%205-4%206%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M10%207H5v6h5v-2c0%203-1.500%205-4%206M20%207h-5v6h5v-2c0%203-1.500%205-4%206%27/%3E%3C/svg%3E"); }
  .i-para { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M13%204v16M18%204v16M19%204H9.500a4.500%204.500%200%200%200%200%209H13%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M13%204v16M18%204v16M19%204H9.500a4.500%204.500%200%200%200%200%209H13%27/%3E%3C/svg%3E"); }
  .i-branch { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Ccircle%20cx%3D%276%27%20cy%3D%275%27%20r%3D%272%27/%3E%3Ccircle%20cx%3D%276%27%20cy%3D%2719%27%20r%3D%272%27/%3E%3Ccircle%20cx%3D%2718%27%20cy%3D%277%27%20r%3D%272%27/%3E%3Cpath%20d%3D%27M6%207v10M18%209c0%205-7%204-11.500%208%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Ccircle%20cx%3D%276%27%20cy%3D%275%27%20r%3D%272%27/%3E%3Ccircle%20cx%3D%276%27%20cy%3D%2719%27%20r%3D%272%27/%3E%3Ccircle%20cx%3D%2718%27%20cy%3D%277%27%20r%3D%272%27/%3E%3Cpath%20d%3D%27M6%207v10M18%209c0%205-7%204-11.500%208%27/%3E%3C/svg%3E"); }
  .i-tool { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M14.500%206a4%204%200%200%200%205%205L11%2019.500a2.100%202.100%200%200%201-3-3L16.500%208M14.500%206a4%204%200%200%201%205-2.500L17%206l1%202%202%201%202.500-2.500%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M14.500%206a4%204%200%200%200%205%205L11%2019.500a2.100%202.100%200%200%201-3-3L16.500%208M14.500%206a4%204%200%200%201%205-2.500L17%206l1%202%202%201%202.500-2.500%27/%3E%3C/svg%3E"); }
  .i-edit { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M4%2020h4L19%209l-4-4L4%2016zM13%207l4%204%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M4%2020h4L19%209l-4-4L4%2016zM13%207l4%204%27/%3E%3C/svg%3E"); }
  .i-flag { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M5%2021V4m0%201h12l-2.500%204L17%2013H5%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M5%2021V4m0%201h12l-2.500%204L17%2013H5%27/%3E%3C/svg%3E"); }
  .i-book { -webkit-mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M12%206c-2-1.500-5-2-9-1.500v14c4-.5%207%200%209%201.500%202-1.500%205-2%209-1.500v-14c-4-.5-7%200-9%201.500zM12%206v14%27/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A//www.w3.org/2000/svg%27%20viewBox%3D%270%200%2024%2024%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%271.8%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%3E%3Cpath%20d%3D%27M12%206c-2-1.500-5-2-9-1.500v14c4-.5%207%200%209%201.500%202-1.500%205-2%209-1.500v-14c-4-.5-7%200-9%201.500zM12%206v14%27/%3E%3C/svg%3E"); }

  .code-block-rtl { direction: rtl; text-align: right; }
  .code-block-rtl .dots { direction: ltr; text-align: left; }
  .code-block-rtl bdi { unicode-bidi: isolate; direction: ltr; }

  .mini-table { width: 100%; border: 1px solid var(--rule); border-radius: 8px; overflow: hidden; margin-bottom: 12px; }
  .mini-row { display: flex; align-items: center; padding: 7px 14px; border-bottom: 1px solid var(--rule); position: relative; }
  .mini-row:last-child { border-bottom: none; }
  .mini-row.mini-head { background: var(--bg-card-2); }
  .mini-row.mini-head span { color: var(--accent); font-weight: 700; }
  .mini-label { flex: 0 0 38%; }
  .mini-desc { flex: 1; }

  .cells { display: flex; gap: 7px; direction: ltr; margin-top: 20px; }
  .cell { width: 34px; height: 34px; border: 1px solid var(--rule-bright); border-radius: 8px; display: flex; align-items: center; justify-content: center;
          font-family: 'JetBrains Mono', monospace; font-size: 12px; color: var(--muted); animation: cell-step 6s ease-in-out infinite; }
  .cell:nth-child(2) { animation-delay: 1s; } .cell:nth-child(3) { animation-delay: 2s; }
  .cell:nth-child(4) { animation-delay: 3s; } .cell:nth-child(5) { animation-delay: 4s; } .cell:nth-child(6) { animation-delay: 5s; }
  @keyframes cell-step { 0%,16% { background: rgba(56,189,248,.22); color: var(--accent); border-color: var(--accent); } 17%,100% { background: transparent; } }

  /* نوار انیمیشنی: ورودی ← پردازش ← خروجی */
  .md-pipeline { padding: 10px 18px; margin-top: 12px; }
  .pipe-node { padding: 6px 14px; }

  /* خط نور متحرک روی ردیف‌ها */
  .sweep .mini-row:not(.mini-head) { animation: row-glow 5s ease-in-out infinite; }
  .sweep .mini-row:nth-child(3) { animation-delay: 1s; } .sweep .mini-row:nth-child(4) { animation-delay: 2s; }
  .sweep .mini-row:nth-child(5) { animation-delay: 3s; }
  @keyframes row-glow { 0%,18% { background: rgba(56,189,248,.12); } 30%,100% { background: transparent; } }

  /* قاب اسکن‌شونده */
  .scan { position: relative; overflow: hidden; }
  .scan::after { content: ""; position: absolute; left: 0; right: 0; height: 2px; opacity: .5;
                 background: linear-gradient(to right, transparent, var(--accent), transparent); animation: scanline 3.5s linear infinite; }

  .caret { color: var(--accent); animation: blink-cursor 1s step-end infinite; }
  .dotpulse { animation: binary-flicker 1.6s infinite; }
  .glow { animation: pulse-glow 4s ease-in-out infinite; }
  .float { animation: float-node 5s ease-in-out infinite; }

  .preview { display: flex; align-items: center; justify-content: center; gap: 26px; background: var(--bg-code);
             border: 1px dashed var(--rule-bright); border-radius: 10px; padding: 10px 18px; margin-top: 4px; }
  .preview .pv { animation: float-node 4s ease-in-out infinite; }
  .preview .pv:nth-child(2) { animation-delay: .5s; } .preview .pv:nth-child(3) { animation-delay: 1s; } .preview .pv:nth-child(4) { animation-delay: 1.5s; }

  .levels { display: flex; flex-direction: column; gap: 7px; margin-top: 14px; direction: ltr; }
  .level { height: 7px; border-radius: 99px; background: linear-gradient(to right, var(--accent), var(--green)); animation: level-grow 3.6s ease-in-out infinite; }
  .l1 { width: 92%; } .l2 { width: 72%; animation-delay: .25s; } .l3 { width: 52%; animation-delay: .5s; } .l4 { width: 34%; animation-delay: .75s; }
  @keyframes level-grow { 0%,100% { opacity: .35; transform: scaleX(.9); transform-origin: left; } 50% { opacity: 1; transform: scaleX(1); transform-origin: left; } }

  .img-frame { margin-top: 12px; height: 70px; border: 1px dashed var(--accent); border-radius: 8px; display: flex; align-items: center; justify-content: center; gap: 12px;
               background: linear-gradient(135deg, rgba(56,189,248,.14), rgba(52,211,153,.14)); color: var(--accent); }
  .img-frame .i { width: 34px; height: 34px; animation: float-node 4s ease-in-out infinite; }

  .check-status { margin-top: 14px; }
  .check-status .progress-track { direction: ltr; }
  .half { width: 50%; height: 100%; border-radius: 99px; background: linear-gradient(to right, var(--accent), var(--green)); animation: half-fill 3.5s ease-in-out infinite alternate; }
  @keyframes half-fill { 0% { width: 8%; } 60%,100% { width: 50%; } }

  .diff-cmd { font-size: 13px; color: var(--rose); }
  .done-count { direction: ltr; text-align: left; font-family: 'JetBrains Mono', monospace; font-size: 14px; color: var(--green); }
  section.compact h2 { margin: 0 0 14px 0; padding-bottom: 10px; }
  section.compact .eyebrow-row { margin-bottom: 8px; }
  section.compact .card { padding: 12px 20px; }
  section.compact .code-block { padding: 10px 20px; }
  section.compact .cols { margin-bottom: 12px; }
  blockquote { margin-top: 12px; padding: 10px 20px; }
  .tight li { margin-bottom: 4px; }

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
<div class="prompt"><span class="sym">$</span> marp build markdown-syntax.md --lang=fa<span class="cursor">_</span></div>
<h1>آشنایی با سینتکس <span class="b">Markdown</span></h1>
<p class="subtitle">از متن ساده تا مستندات حرفه‌ای — کارگاه کامپیوتر ۱</p>
<div class="hero-pills">
<div class="hero-pill"><span class="k">#</span> تیتر و متن</div>
<div class="hero-pill g"><span class="k">```</span> بلوک کد</div>
<div class="hero-pill a"><span class="k">GFM</span> امکانات GitHub</div>
</div>
<div class="cells">
<span class="cell">01</span><span class="cell">02</span><span class="cell">03</span><span class="cell">04</span><span class="cell">05</span><span class="cell">06</span>
</div>
</div>
<div class="hero-visual">
<div class="anim-window">
<div class="anim-bar">
<div class="anim-dots"><span class="dot-coral"></span><span class="dot-gold"></span><span class="dot-teal"></span></div>
<span>README.md</span>
</div>
<div class="anim-code">
<span class="r">#</span> <span class="b">Hello, Markdown!</span><br>
<span class="y">**bold**</span> <span class="cm">and</span> <span class="g">*italic*</span><br>
<span class="r">-</span> first item<br>
<span class="r">-</span> second item<br>
<span class="g">`gcc main.c`</span><span class="caret">_</span>
</div>
</div>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x00</span> // why_markdown()</span></div>

## <span class="ic ic-rose"><span class="i i-question"></span></span> چرا اصلاً Markdown؟

<div class="cols">
<div class="card">


شما تا الان برای نوشتن متن‌های فرمت‌دار از **Word** استفاده کرده‌اید: کلیک، منو، دکمه‌ی Bold... اما در دنیای برنامه‌نویسی این روش جواب نمی‌دهد.


- فایل‌های Word باینری‌اند — نمی‌شود توی Git تغییراتشان را دنبال کرد
- سنگین‌اند و روی وب، ترمینال یا GitHub قابل نمایش مستقیم نیستند
- نوشتن کد داخلشان افتضاح است
- **راه‌حل:** یک زبان نشانه‌گذاری سبک، متنی و قابل‌خواندن برای انسان → **Markdown**

</div>
<div class="pptx-diff-visual">
<div class="diff-cmd">$ git diff report.docx</div>
<div class="bin-box">
<div class="bin-line"><span>01001101</span><span class="err">ERR: binary</span></div>
<div class="bin-line"><span>11010010</span><span>no text diff</span></div>
</div>
<div class="git-ok">+ # Report in Markdown (OK)</div>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x01</span> // what_is_markdown()</span></div>

## <span class="ic"><span class="i i-md"></span></span> Markdown دقیقاً چیه؟

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-md"></span></span> تعریف</h3>

- سینتکسی ساده برای قالب‌بندی متن ساده (Plain Text)
- فایل‌ها با پسوند <code>.md</code> یا <code>.markdown</code>
- طراحی‌شده توسط **John Gruber** در سال ۲۰۰۴

</div>
<div class="card">
<h3><span class="ic-sm"><span class="i i-branch"></span></span> کاربردهای امروزی</h3>

- فایل‌های <code>README.md</code> در GitHub
- مستندات فنی (Docs)
- وبلاگ‌نویسی، Notion، Discord، Slack
- ساخت اسلاید! (با Marp)

</div>
</div>

<div class="md-pipeline">
<div class="pipe-node">README.md</div>
<div class="pipe-arrow"></div>
<div class="pipe-node">Markdown Parser</div>
<div class="pipe-arrow"></div>
<div class="pipe-node ok">HTML Page</div>
</div>

---

<!-- transition: scrolldown -->

<!-- _class: table-slide -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x02</span> // markdown_vs_word()</span></div>

## <span class="ic ic-violet"><span class="i i-compare"></span></span> یک مقایسه ساده

<div class="compare-strip">
<span class="cmp-label">Plain Text &amp; Git</span>
<div class="cmp-track"><div class="cmp-fill"></div></div>
<span class="cmp-tag">Markdown &gt;&gt; Word</span>
</div>

<div class="table-center-wrap">
<table class="table-lg">
<thead>
<tr><th>کاری که می‌خوای انجام بدی</th><th>توی Word</th><th>توی Markdown</th></tr>
</thead>
<tbody>
<tr><td>تیتر درست کنی</td><td>انتخاب فونت و سایز با موس</td><td><code># تیتر</code></td></tr>
<tr><td>بولد کنی</td><td>Ctrl+B و کلیک</td><td><code>**بولد**</code></td></tr>
<tr><td>نسخه قبلی رو ببینی</td><td>باید فایل جدا نگه داری</td><td><code>git diff</code> همه‌چیز رو نشون می‌ده</td></tr>
<tr><td>باز کردن روی هر سیستمی</td><td>نیاز به نرم‌افزار خاص</td><td>با هر ادیتور متنی باز می‌شه</td></tr>
</tbody>
</table>
</div>

> نکته کلاسی: همین جدول بالا هم با Markdown نوشته شده!

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x03</span> // headings()</span></div>

## <span class="ic ic-amber"><span class="i i-heading"></span></span> تیترها (Headings)

<p class="desc">با تعداد <code>#</code> در ابتدای خط، سطح تیتر رو مشخص می‌کنیم (از ۱ تا ۶):</p>

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-flag"></span></span> نکات مهم</h3>

- بعد از <code>#</code> حتماً یک فاصله (space) بذارید
- در هر فایل معمولاً فقط **یک** <code>#</code> (H1) اصلی داریم — مثل عنوان کتاب
- تیترها به‌صورت خودکار در GitHub تبدیل به لینک‌های قابل جهش (Anchor) می‌شن

</div>

<div class="code-block scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r"># </span><span class="cm">Heading level 1</span><br>
<span class="r">## </span><span class="cm">Heading level 2</span><br>
<span class="r">### </span><span class="cm">Heading level 3</span><br>
<span class="r">#### </span><span class="cm">Heading level 4</span>
<div class="levels"><div class="level l1"></div><div class="level l2"></div><div class="level l3"></div><div class="level l4"></div></div>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x04</span> // emphasis()</span></div>

## <span class="ic ic-green"><span class="i i-bold"></span></span> تاکید روی متن (Emphasis)

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-flag"></span></span> نکته رایج</h3>

<div class="mini-table">
<div class="mini-row mini-head"><span class="mini-label">❌ اشتباه</span><span class="mini-desc">✅ درست</span></div>
<div class="mini-row"><span class="mini-label"><code>** text **</code></span><span class="mini-desc"><code>**text**</code></span></div>
</div>

بین نشانه‌های تاکید و متن فاصله نذارید.

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">*italic text*</span><span class="cm"> or </span><span class="g">_italic text_</span><br>
<span class="g">**bold text**</span><span class="cm"> or </span><span class="g">__bold text__</span><br>
<span class="g">***bold and italic***</span><br>
<span class="g">~~strikethrough~~</span>
</div>
</div>

<div class="preview"><span class="pv"><em>italic text</em></span><span class="pv"><strong>bold text</strong></span><span class="pv"><strong><em>bold and italic</em></strong></span><span class="pv"><del>strikethrough</del></span></div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x05</span> // lists()</span></div>

## <span class="ic"><span class="i i-list"></span></span> لیست‌ها (Lists)

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-list"></span></span> بدون ترتیب (Unordered)</h3>
<div class="code-block code-block-rtl code-block-mt scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<bdi><span class="r">-</span></bdi> <span class="g">آیتم اول</span><br>
<bdi><span class="r">-</span></bdi> <span class="g">آیتم دوم</span><br>
&nbsp;&nbsp;<bdi><span class="r">-</span></bdi> <span class="g">زیرآیتم</span><br>
<bdi><span class="r">*</span></bdi> <span class="g">یا با ستاره</span>
</div>
</div>
<div class="card">
<h3><span class="ic-sm"><span class="i i-list"></span></span> مرتب (Ordered)</h3>
<div class="code-block code-block-rtl code-block-mt scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<bdi><span class="r">.1</span></bdi> <span class="g">مرحله اول</span><br>
<bdi><span class="r">.2</span></bdi> <span class="g">مرحله دوم</span><br>
<bdi><span class="r">.3</span></bdi> <span class="g">مرحله سوم</span>
</div>
</div>
</div>

> در لیست‌های مرتب لازم نیست شماره‌ها درست باشن! GitHub خودش شماره‌گذاری می‌کنه، حتی اگه همه رو <code>1.</code> بنویسید.

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x06</span> // task_list()</span></div>

## <span class="ic ic-green"><span class="i i-check"></span></span> چک‌لیست (Task List) — مخصوص GitHub

<div class="cols">
<div class="card">

خروجی به‌صورت چک‌باکس‌های قابل‌کلیک در GitHub نمایش داده می‌شه — خیلی برای مدیریت تسک‌های پروژه کاربردیه.

<div class="check-status">
<div class="progress-track"><div class="half"></div></div>
<div class="done-count">2 / 4 tasks done</div>
</div>

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="y">[x]</span><span class="g"> Install VS Code</span><br>
<span class="y">[x]</span><span class="g"> Install Git</span><br>
<span class="cm">[ ]</span><span class="g"> Learn Markdown</span><br>
<span class="cm">[ ]</span><span class="g"> Submit README assignment</span><span class="caret">_</span>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x07</span> // links()</span></div>

## <span class="ic"><span class="i i-link"></span></span> لینک‌ها (Links)

<div class="code-block card-mb scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
[<span class="g">clickable text</span>](<span class="y">https://example.com</span>)<br>
[<span class="g">link with tooltip</span>](<span class="y">https://example.com</span> <span class="cm">"This is an example"</span>)<br><br>
&lt;<span class="y">https://example.com</span>&gt;<span class="cm"> // quick raw link</span>
</div>

<div class="card glow">
<h3><span class="ic-sm"><span class="i i-flag"></span></span> مثال واقعی</h3>

برای مشاهده مخزن درس به <bdi>[این صفحه](https://github.com/sirnaser/BP404)</bdi> مراجعه کنید.

</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x08</span> // images()</span></div>

## <span class="ic ic-violet"><span class="i i-image"></span></span> تصاویر (Images)

<p class="desc">سینتکسش دقیقاً شبیه لینکه، فقط با یک <code>!</code> قبلش:</p>

<div class="cols">
<div class="card">

- <code>متن جایگزین</code> وقتی تصویر لود نشه یا برای Accessibility (نرم‌افزارهای صفحه‌خوان) استفاده می‌شه — همیشه پرش کنید، عادت خوبیه
- می‌تونید با تگ <code>&lt;img&gt;</code> خام HTML هم سایز تصویر رو کنترل کنید (Markdown از HTML داخلش پشتیبانی می‌کنه)

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
![<span class="g">Alt text</span>](<span class="y">path/to/image.png</span>)<br>
![<span class="g">University logo</span>](<span class="y">./images/logo.png</span>)<br>
![<span class="g">Image from the web</span>](<span class="y">https://example.com/pic.jpg</span>)
<div class="img-frame"><span class="i i-image"></span><span>Alt text</span></div>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x09</span> // code_blocks()</span></div>

## <span class="ic ic-green"><span class="i i-code"></span></span> کد (Code) — مهم‌ترین بخش برای ما!

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-code"></span></span> کد درون‌خطی (Inline)</h3>

با یک بک‌تیک تکی:

<div class="code-block code-block-mt scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">`gcc main.c -o main`</span><span class="caret">_</span>
</div>
</div>
<div class="card">
<h3><span class="ic-sm"><span class="i i-code"></span></span> بلوک کد (Block)</h3>

با سه بک‌تیک + نام زبان:

<div class="code-block code-block-mt scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="cm">```c</span><br>
<span class="r">#include</span> <span class="y">&lt;stdio.h&gt;</span><br>
<span class="r">int</span> <span class="g">main</span>() {<br>
&nbsp;&nbsp;<span class="g">printf</span>(<span class="y">"Hello, World!\n"</span>);<br>
&nbsp;&nbsp;<span class="r">return</span> 0;<br>
}<br>
<span class="cm">```</span>
</div>
</div>
</div>

<p class="desc">اسم زبان رو بعد از سه بک‌تیک اول بنویسید (<code>c</code>, <code>python</code>, <code>bash</code>, ...) تا هایلایت رنگی فعال بشه.</p>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0A</span> // tables()</span></div>

## <span class="ic ic-amber"><span class="i i-table"></span></span> جدول‌ها (Tables)

<div class="cols">
<div class="card">

<div class="mini-table sweep">
<div class="mini-row mini-head"><span class="mini-label">نشانه</span><span class="mini-desc">توضیح</span></div>
<div class="mini-row"><span class="mini-label"><code>---</code></span><span class="mini-desc">مرز بین سرستون و بدنه جدول</span></div>
<div class="mini-row"><span class="mini-label"><code>:---</code></span><span class="mini-desc">چینش چپ</span></div>
<div class="mini-row"><span class="mini-label"><code>:---:</code></span><span class="mini-desc">چینش وسط</span></div>
<div class="mini-row"><span class="mini-label"><code>---:</code></span><span class="mini-desc">چینش راست</span></div>
</div>

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">&#124; Course &#124; Credits &#124; Instructor &#124;</span><br>
<span class="cm">&#124;--------&#124;---------&#124;------------&#124;</span><br>
<span class="g">&#124; Intro to Programming &#124; 3 &#124; Dr. ... &#124;</span><br>
<span class="g">&#124; Computer Workshop 1  &#124; 1 &#124; Dr. ... &#124;</span>
</div>
</div>


> نوشتن دستی جدول کمی خسته‌کننده‌ست → ابزارهایی مثل افزونه Markdown Table در VS Code خودکار مرتبش می‌کنن

---

<!-- _class: compact -->

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0B</span> // quotes_hr_escape()</span></div>

## <span class="ic ic-violet"><span class="i i-quote"></span></span> نقل‌قول، خط افقی و escape کردن

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-quote"></span></span> نقل‌قول</h3>
<div class="code-block code-block-mt">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">&gt; This is a quote.</span><br>
<span class="g">&gt; It can span multiple lines.</span>
</div>
</div>
<div class="card">
<h3><span class="ic-sm"><span class="i i-compare"></span></span> خط افقی</h3>
<div class="code-block code-block-mt">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">---</span>
</div>
</div>
</div>

<div class="card">
<h3><span class="ic-sm"><span class="i i-code"></span></span> نمایش کاراکترهای خاص (Escaping)</h3>

اگه بخواید <code>*</code> یا <code>#</code> رو معمولی نمایش بدید، قبلش <code>&#92;</code> بذارید:

<div class="code-block code-block-mt">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">\*this is a literal asterisk, not italic\*</span><span class="caret">_</span>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0C</span> // paragraphs()</span></div>

## <span class="ic"><span class="i i-para"></span></span> پاراگراف‌بندی و شکستن خط

<div class="card card-mb">

- برای پاراگراف جدید، یک **خط کاملاً خالی** بین دو پاراگراف بذارید
- فقط Enter زدن (بدون خط خالی) در اکثر پردازشگرها تاثیری نداره!
- برای شکستن خط بدون فاصله بین پاراگراف: انتهای خط **دو فاصله (space space)** بذارید و Enter بزنید

</div>

<div class="code-block scan">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="g">First line.</span><span class="y dotpulse">··</span><br>
<span class="g">Second line (two trailing spaces before Enter).</span><br><br>
<span class="g">This is a brand-new paragraph.</span>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0D</span> // github_flavored_md()</span></div>

## <span class="ic ic-green"><span class="i i-branch"></span></span> GitHub Flavored Markdown (GFM)

<p class="desc">نسخه‌ی گسترش‌یافته‌ای که GitHub استفاده می‌کنه و چند قابلیت اضافه داره:</p>

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-check"></span></span> قابلیت‌های اضافه</h3>

<div class="mini-table sweep">
<div class="mini-row mini-head"><span class="mini-label">نشانه</span><span class="mini-desc">توضیح</span></div>
<div class="mini-row"><span class="mini-label"><code>@username</code></span><span class="mini-desc">منشن کردن کاربر</span></div>
<div class="mini-row"><span class="mini-label"><code>#123</code></span><span class="mini-desc">ارجاع به Issue/PR</span></div>
<div class="mini-row"><span class="mini-label"><code>:smile:</code></span><span class="mini-desc">ایموجی 😄</span></div>
</div>

جدول‌ها و چک‌لیست رو هم که دیدیم.

</div>
<div class="code-block glow">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="y">&gt; [!NOTE]</span><br>
<span class="g">&gt; This is an important note.</span><br>
<span class="r">&gt; [!WARNING]</span><br>
<span class="g">&gt; Be careful with this part.</span>
</div>
</div>

---

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0E</span> // tools()</span></div>

## <span class="ic ic-amber"><span class="i i-tool"></span></span> ابزارهای پیشنهادی برای نوشتن Markdown

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-edit"></span></span> VS Code</h3>

- ادیتور اصلی کارگاه، در طول ترم باهاش کار می‌کنیم
- پشتیبانی داخلی از Markdown
- پیش‌نمایش زنده با <code>Ctrl+Shift+V</code>

</div>
<div class="card">
<h3><span class="ic-sm"><span class="i i-tool"></span></span> افزونه‌های مفید</h3>

- <code>Markdown All in One</code>
- <code>Markdown Preview Enhanced</code>
- <code>markdownlint</code> (رعایت استانداردها)

</div>
</div>

- **سایت‌های تمرین آنلاین:** dillinger.io, StackEdit

<div class="md-pipeline">
<div class="pipe-node">VS Code</div>
<div class="pipe-arrow"></div>
<div class="pipe-node">Ctrl+Shift+V</div>
<div class="pipe-arrow"></div>
<div class="pipe-node ok">Live Preview</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0F</span> // live_demo()</span></div>

## <span class="ic ic-green"><span class="i i-edit"></span></span> تمرین کلاسی

<p class="desc">در کلاس با هم یک فایل کوچک بسازیم که شامل این‌ها باشه:</p>

<div class="card card-mb">

1. یک تیتر با نام درس
2. یک پاراگراف توضیح با یک کلمه‌ی **بولد** و یک کلمه‌ی *ایتالیک*
3. یک لیست از ۳ سرفصل درس
4. یک بلوک کد با یک خط کد C
5. یک لینک به مخزن GitHub درس

</div>

<div class="md-pipeline">
<div class="pipe-node">practice.md</div>
<div class="pipe-arrow"></div>
<div class="pipe-node">Write &amp; Preview</div>
<div class="pipe-arrow"></div>
<div class="pipe-node ok">git push</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x10</span> // summary()</span></div>

## <span class="ic"><span class="i i-flag"></span></span> جمع‌بندی

<div class="card card-mb">

**Markdown** = متن ساده + چند نشانه ساده = خروجی فرمت‌دار و زیبا

</div>

- استاندارد بلامنازع مستندسازی در GitHub، پروژه‌های متن‌باز و حتی ارائه‌ها (Marp)
- سینتکسش رو توی ۱۰ دقیقه یاد می‌گیرید، ولی یک عمر ازش استفاده می‌کنید
- **قدم بعدی:** با همین سینتکس، یک <code>README.md</code> حرفه‌ای برای پروژه می‌نویسیم ←

<div class="md-pipeline">
<div class="pipe-node">Plain Text</div>
<div class="pipe-arrow"></div>
<div class="pipe-node">Markdown</div>
<div class="pipe-arrow"></div>
<div class="pipe-node ok">README / Slides</div>
</div>

---

<!-- transition: scrolldown -->

<!-- _class: lead -->

<div class="prompt"><span class="sym">$</span> cat resources.md<span class="cursor">_</span></div>

# منابع بیشتر

<div class="card card-closing float">
<h3><span class="ic-sm"><span class="i i-book"></span></span> برای مطالعه بیشتر</h3>

- راهنمای رسمی: [Markdown Guide](https://www.markdownguide.org)
- مستندات GitHub: [GFM Spec](https://github.github.com/gfm/)
- تمرین آنلاین: [dillinger.io](https://dillinger.io)

</div>
