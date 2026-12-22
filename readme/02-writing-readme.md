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

  /* ====== انیمیشن‌های اختصاصی ارائه‌ی README ====== */
  @keyframes appear { 0% { opacity: .12; transform: translateX(-8px); } 8%,88% { opacity: 1; transform: none; } 100% { opacity: .12; } }
  @keyframes spot { 0%,12% { background: rgba(56,189,248,.16); border-radius: 6px; } 18%,100% { background: transparent; } }

  .typed > span.row { display: block; animation: appear 7s ease-out infinite both; }
  .typed > span.row:nth-child(2) { animation-delay: 0.60s; }
  .typed > span.row:nth-child(3) { animation-delay: 1.20s; }
  .typed > span.row:nth-child(4) { animation-delay: 1.80s; }
  .typed > span.row:nth-child(5) { animation-delay: 2.40s; }
  .typed > span.row:nth-child(6) { animation-delay: 3.00s; }

  .timer { display: flex; align-items: center; gap: 14px; direction: ltr; margin-top: 12px; background: var(--bg-code);
           border: 1px solid var(--rule-bright); border-radius: 10px; padding: 8px 18px; font-family: 'JetBrains Mono', monospace; font-size: 14px; color: var(--amber); }
  .timer .cmp-track .cmp-fill { animation: countdown 6s linear infinite; background: linear-gradient(to right, var(--rose), var(--amber), var(--green)); }
  @keyframes countdown { from { width: 100%; } to { width: 0%; } }

  .score { display: flex; gap: 20px; direction: rtl; margin-bottom: 4px; width: 100%; max-width: 780px; }
  .score > div { flex: 1; display: flex; align-items: center; gap: 12px; background: var(--bg-code); border: 1px solid var(--rule-bright); border-radius: 10px; padding: 8px 16px; font-size: 15px; }
  .meter { flex: 1; height: 7px; border-radius: 99px; background: var(--rule); overflow: hidden; direction: ltr; }
  .meter i { display: block; height: 100%; border-radius: 99px; }
  .meter .weak { width: 18%; background: var(--rose); animation: weak 2.4s ease-in-out infinite; }
  .meter .strong { width: 94%; background: var(--green); animation: strong 3.5s ease-out infinite; }
  @keyframes weak { 50% { width: 9%; } }
  @keyframes strong { 0% { width: 6%; } 60%,100% { width: 94%; } }

  .seq li { animation: spot 9.1s linear infinite; padding: 0 8px; }
  .seq .card:first-child li:nth-child(2) { animation-delay: 0.70s; }
  .seq .card:first-child li:nth-child(3) { animation-delay: 1.40s; }
  .seq .card:first-child li:nth-child(4) { animation-delay: 2.10s; }
  .seq .card:first-child li:nth-child(5) { animation-delay: 2.80s; }
  .seq .card:first-child li:nth-child(6) { animation-delay: 3.50s; }
  .seq .card:first-child li:nth-child(7) { animation-delay: 4.20s; }
  .seq .card:last-child li:nth-child(1) { animation-delay: 4.9s; }
  .seq .card:last-child li:nth-child(2) { animation-delay: 5.6s; }
  .seq .card:last-child li:nth-child(3) { animation-delay: 6.3s; }
  .seq .card:last-child li:nth-child(4) { animation-delay: 7.0s; }
  .seq .card:last-child li:nth-child(5) { animation-delay: 7.7s; }
  .seq .card:last-child li:nth-child(6) { animation-delay: 8.4s; }

  .typewriter { margin-top: 14px; background: var(--bg-code); border: 1px solid var(--rule-bright); border-radius: 10px; padding: 12px 18px; direction: ltr; text-align: left; font-family: 'JetBrains Mono', monospace; }
  .typewriter .t1 { display: inline-block; overflow: hidden; white-space: nowrap; vertical-align: bottom; max-width: 24ch; font-size: 22px; font-weight: 700;
                    border-right: 2px solid var(--accent); animation: typing 5s steps(12) infinite; }
  @keyframes typing { 0% { max-width: 0; } 45%,100% { max-width: 24ch; } }

  .badges { display: flex; gap: 14px; justify-content: center; direction: ltr; margin-top: 6px; }
  .bdg { display: inline-flex; border-radius: 6px; overflow: hidden; font-family: 'JetBrains Mono', monospace; font-size: 14px; animation: pop 4.5s ease-out infinite both; }
  .bdg b { background: var(--rule-bright); color: var(--ink); padding: 4px 10px; font-weight: 500; }
  .bdg em { font-style: normal; color: var(--bg); padding: 4px 10px; font-weight: 700; }
  .bdg .c-b { background: var(--accent); } .bdg .c-g { background: var(--green); } .bdg .c-y { background: var(--amber); }
  @keyframes pop { 0% { transform: scale(.6); opacity: .2; } 10% { transform: scale(1.08); opacity: 1; } 16%,90% { transform: scale(1); opacity: 1; } 100% { opacity: .2; } }
  .bdg:nth-child(2) { animation-delay: 0.35s; }
  .bdg:nth-child(3) { animation-delay: 0.70s; }

  .jump { display: flex; gap: 10px; direction: rtl; margin-top: 12px; }
  .jump span { flex: 1; text-align: center; border: 1px solid var(--rule-bright); border-radius: 8px; padding: 5px 0; font-size: 15px; background: var(--bg-card); animation: jump 6s infinite; }
  @keyframes jump { 0%,22% { border-color: var(--accent); color: var(--accent); transform: translateY(-4px); } 25%,100% { transform: none; } }
  .jump span:nth-child(2) { animation-delay: 1.50s; }
  .jump span:nth-child(3) { animation-delay: 3.00s; }
  .jump span:nth-child(4) { animation-delay: 4.50s; }

  .features > div { display: flex; align-items: center; gap: 10px; padding: 9px 12px; border-bottom: 1px solid var(--rule); animation: appear 7s ease-out infinite both; }
  .features > div:last-child { border-bottom: none; }
  .features .i { color: var(--green); }
  .features .soon { color: var(--muted); } .features .soon .i { color: var(--amber); animation: blink-cursor 1.4s step-end infinite; }
  .features > div:nth-child(2) { animation-delay: 0.60s; }
  .features > div:nth-child(3) { animation-delay: 1.20s; }
  .features > div:nth-child(4) { animation-delay: 1.80s; }

  /* مار متحرک به‌جای GIF */
  .game { position: relative; width: 240px; height: 96px; margin: 12px auto 0; border: 1px solid rgba(52,211,153,.45); border-radius: 8px; overflow: hidden;
          background-color: #05070a; background-image: linear-gradient(to right, var(--rule) 1px, transparent 1px), linear-gradient(to bottom, var(--rule) 1px, transparent 1px); background-size: 24px 24px; }
  .game .seg, .game .apple { position: absolute; width: 20px; height: 20px; top: 26px; left: 2px; border-radius: 5px; }
  .game .seg { background: var(--green); animation: crawl 4.8s steps(1) infinite; }
  .game .apple { background: var(--rose); border-radius: 50%; top: 50px; left: 170px; animation: blink-cursor 1.2s ease-in-out infinite; }
  .game .s1 { opacity: 1; } .game .s2 { opacity: .75; animation-delay: .3s; } .game .s3 { opacity: .5; animation-delay: .6s; } .game .s4 { opacity: .3; animation-delay: .9s; }
  @keyframes crawl {
    0% { left: 2px; top: 26px; } 6.25% { left: 26px; } 12.5% { left: 50px; } 18.75% { left: 74px; } 25% { left: 98px; }
    31.25% { left: 122px; } 37.5% { left: 146px; } 43.75% { left: 170px; top: 26px; } 50% { left: 170px; top: 50px; }
    56.25% { left: 146px; } 62.5% { left: 122px; } 68.75% { left: 98px; } 75% { left: 74px; } 81.25% { left: 50px; }
    87.5% { left: 26px; top: 50px; } 93.75% { left: 2px; top: 50px; } 100% { left: 2px; top: 26px; }
  }

  .terminal { display: flex; gap: 14px; justify-content: space-between; direction: ltr; margin-top: 0; background: var(--bg-code); border: 1px solid rgba(52,211,153,.35);
              border-radius: 10px; padding: 10px 18px; font-family: 'JetBrains Mono', monospace; font-size: 14px; color: var(--green); }
  .terminal span { animation: appear 6s ease-out infinite both; }
  .terminal span:nth-child(2) { animation-delay: 0.90s; }
  .terminal span:nth-child(3) { animation-delay: 1.80s; }
  .terminal span:nth-child(4) { animation-delay: 2.70s; }

  .keys { display: flex; flex-direction: column; align-items: center; gap: 6px; direction: ltr; margin-top: 8px; }
  .keys .kr { display: flex; gap: 6px; }
  .key { width: 36px; height: 32px; display: flex; align-items: center; justify-content: center; border: 1px solid var(--rule-bright); border-bottom-width: 4px; border-radius: 7px;
         background: var(--bg-card-2); font-family: 'JetBrains Mono', monospace; font-size: 14px; animation: press 4s infinite; }
  @keyframes press { 0%,18% { transform: translateY(3px); border-bottom-width: 1px; border-color: var(--accent); color: var(--accent); } 24%,100% { transform: none; } }
  .key.k-a { animation-delay: 1s; } .key.k-s { animation-delay: 2s; } .key.k-d { animation-delay: 3s; }

  .chips { display: flex; gap: 12px; justify-content: center; align-items: center; direction: rtl; margin-top: 14px; }
  .chip { display: inline-flex; align-items: center; gap: 8px; border: 1px solid var(--rule-bright); background: var(--bg-card); border-radius: 99px; padding: 6px 18px; font-size: 17px; animation: float-node 4s ease-in-out infinite; }
  .chip.ok { border-color: var(--green); color: var(--green); animation: pulse-glow 3s ease-in-out infinite; }
  .op { color: var(--muted); font-family: 'JetBrains Mono', monospace; }
  .chips .chip:nth-child(2) { animation-delay: 0.40s; }
  .chips .chip:nth-child(3) { animation-delay: 0.80s; }
  .chips .chip:nth-child(4) { animation-delay: 1.20s; }
  .chips .chip:nth-child(5) { animation-delay: 1.60s; }

  .mistakes li { list-style: none; padding: 3px 12px; animation: warn 7.5s infinite; }
  @keyframes warn { 0%,14% { background: rgba(251,113,133,.14); border-radius: 8px; transform: translateX(-6px); } 20%,100% { background: transparent; transform: none; } }
  .mistakes li:nth-child(2) { animation-delay: 1.50s; }
  .mistakes li:nth-child(3) { animation-delay: 3.00s; }
  .mistakes li:nth-child(4) { animation-delay: 4.50s; }
  .mistakes li:nth-child(5) { animation-delay: 6.00s; }

  .todo li { animation: spot 6s linear infinite; padding: 0 8px; }
  .todo li:nth-child(2) { animation-delay: 1.20s; }
  .todo li:nth-child(3) { animation-delay: 2.40s; }
  .todo li:nth-child(4) { animation-delay: 3.60s; }
  .todo li:nth-child(5) { animation-delay: 4.80s; }

  .starrow { display: flex; justify-content: center; margin-top: 16px; direction: ltr; }
  .starbtn { display: inline-flex; align-items: center; gap: 10px; border: 1px solid var(--rule-bright); background: var(--bg-card); border-radius: 8px; padding: 6px 18px; font-family: 'JetBrains Mono', monospace; font-size: 15px; }
  .starbtn .i { color: var(--amber); animation: twinkle 2.4s ease-in-out infinite; }
  @keyframes twinkle { 50% { transform: scale(1.35) rotate(72deg); } }

  .i-star { -webkit-mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath d='m12 2 3 6.5 7 .8-5.2 4.8 1.4 7L12 17.600 5.800 21.100l1.400-7L2 9.300l7-.8z'/%3E%3C/svg%3E"); mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath d='m12 2 3 6.5 7 .8-5.2 4.8 1.4 7L12 17.600 5.800 21.100l1.400-7L2 9.300l7-.8z'/%3E%3C/svg%3E"); }

  /* در PDF همه‌چیز ثابت و کامل دیده شود */
  @media print { section *, section *::before, section *::after { animation: none !important; } }

  .code-block .fa { direction: rtl; unicode-bidi: isolate; }
  .code-block bdi span { unicode-bidi: isolate; }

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
<div class="prompt"><span class="sym">$</span> marp build readme-guide.md --lang=fa<span class="cursor">_</span></div>
<h1>نگارش فایل‌های <span class="b">README</span> حرفه‌ای</h1>
<p class="subtitle">اولین برخورد دنیا با پروژه‌ی شما — کارگاه کامپیوتر ۱ / مبانی برنامه‌سازی</p>
<div class="hero-pills">
<div class="hero-pill"><span class="k">##</span> ساختار استاندارد</div>
<div class="hero-pill g"><span class="k">&gt;_</span> نصب و اجرا</div>
<div class="hero-pill a"><span class="k">MIT</span> لایسنس</div>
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
<div class="anim-code typed">
<span class="row"><span class="r">#</span> <span class="b">Snake Game</span></span>
<span class="row cm">A classic game in C + SDL2</span>
<span class="row"><span class="r">##</span> Installation</span>
<span class="row"><span class="g">$ make</span></span>
<span class="row"><span class="r">##</span> Usage</span>
<span class="row"><span class="g">$ ./snake</span><span class="caret">_</span></span>
</div>
</div>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x00</span> // why_readme()</span></div>

## <span class="ic ic-rose"><span class="i i-question"></span></span> README چیست و چرا مهمه؟

<div class="card card-mb">

فایل <code>README.md</code> اولین چیزیه که وقتی کسی وارد یک مخزن GitHub می‌شه، می‌بینه — زیرِ لیست فایل‌ها به‌صورت خودکار رندر می‌شه. در واقع **کارت ویزیت پروژه‌ی** شماست.

</div>

- تصور کنید یک استخدام‌کننده یا استاد ۳۰ ثانیه وقت داره پروژه‌تون رو بررسی کنه
- README تنها فرصتشه که بفهمه: این پروژه چیه؟ چطور اجراش کنه؟ آیا ارزش وقت گذاشتن داره؟

<div class="timer"><span>00:30</span><div class="cmp-track"><div class="cmp-fill"></div></div><span>first impression</span></div>

> یک جمله‌ی معروف در دنیای متن‌باز میگه: کد به تو می‌گه «چطور»، README بهت می‌گه «چرا».

---

<!-- transition: scrolldown -->

<!-- _class: table-slide -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x01</span> // bad_vs_good()</span></div>

## <span class="ic ic-violet"><span class="i i-compare"></span></span> یک README بد در برابر یک README خوب

<div class="table-center-wrap">
<div class="score">
<div><span>ضعیف</span><div class="meter"><i class="weak"></i></div></div>
<div><span>حرفه‌ای</span><div class="meter"><i class="strong"></i></div></div>
</div>
<table class="table-lg">
<thead>
<tr><th>README ضعیف</th><th>README حرفه‌ای</th></tr>
</thead>
<tbody>
<tr><td>فقط اسم پروژه، بدون توضیح</td><td>توضیح روشن از هدف پروژه</td></tr>
<tr><td>نحوه‌ی اجرا نامشخص</td><td>دستورهای نصب و اجرای دقیق</td></tr>
<tr><td>بدون تصویر یا دمو</td><td>اسکرین‌شات یا GIF از خروجی</td></tr>
<tr><td>یک پاراگراف متن خام</td><td>ساختار منظم با تیترها</td></tr>
<tr><td>بدون لایسنس</td><td>مشخص بودن نحوه‌ی استفاده از کد</td></tr>
</tbody>
</table>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x02</span> // readme_structure()</span></div>

## <span class="ic"><span class="i i-list"></span></span> ساختار استاندارد یک README کامل

<p class="desc">ترتیب پیشنهادی بخش‌ها (لازم نیست همه رو همیشه داشته باشید، ولی این نقشه‌ی راهه):</p>

<div class="cols seq">
<div class="card">

1. عنوان و توضیح کوتاه (Tagline)
2. Badge ها (اختیاری ولی حرفه‌ای)
3. فهرست مطالب (پروژه‌های بزرگ)
4. درباره‌ی پروژه (About)
5. امکانات (Features)
6. اسکرین‌شات / دمو
7. پیش‌نیازها (Prerequisites)

</div>
<div class="card">

8. نصب (Installation)
9. نحوه‌ی استفاده (Usage)
10. تکنولوژی‌های استفاده‌شده (Tech Stack)
11. نحوه‌ی مشارکت (Contributing)
12. لایسنس (License)
13. اطلاعات تماس / نویسنده

</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x03</span> // title_and_tagline()</span></div>

## <span class="ic ic-amber"><span class="i i-heading"></span></span> عنوان و توضیح کوتاه

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-flag"></span></span> نکات</h3>

- از یک ایموجی مرتبط در ابتدای عنوان استفاده کنید (اختیاری، ولی چشم‌نواز است)
- توضیح کوتاه باید در **یک یا دو خط** بگه پروژه چیه — نه بیشتر
- این قسمت باید بدون اسکرول دیده بشه

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r"># </span><span class="g">🎮 Snake Game</span><br><br>
<span class="cm fa">یک بازی مار کلاسیک نوشته‌شده با C و کتابخانه‌ی SDL2،</span><br>
<span class="cm fa">به‌عنوان تمرین درس مبانی برنامه‌سازی.</span>
</div>
</div>

<div class="typewriter"><span class="r">#</span> <span class="t1">Snake Game</span></div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x04</span> // badges()</span></div>

## <span class="ic ic-green"><span class="i i-flag"></span></span> Badge ها (نشان‌های وضعیت)

<p class="desc">Badge ها تصاویر کوچیکی هستن که وضعیت پروژه رو نشون می‌دن (زبان، لایسنس، وضعیت build):</p>

<div class="cols">
<div class="card">

- سایت <code>shields.io</code> به‌صورت رایگان این تصویرها رو می‌سازه
- در پروژه‌های واقعی معمولاً وضعیت تست (CI)، coverage و نسخه رو هم نشون می‌دن

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
![<span class="g">C</span>](<span class="y">https://img.shields.io/badge/language-C-blue</span>)<br>
![<span class="g">License</span>](<span class="y">https://img.shields.io/badge/license-MIT-green</span>)<br>
![<span class="g">Status</span>](<span class="y">https://img.shields.io/badge/status-in%20progress-yellow</span>)
</div>
</div>

<div class="badges"><span class="bdg"><b>language</b><em class="c-b">C</em></span><span class="bdg"><b>license</b><em class="c-g">MIT</em></span><span class="bdg"><b>status</b><em class="c-y">in progress</em></span></div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x05</span> // table_of_contents()</span></div>

## <span class="ic"><span class="i i-link"></span></span> فهرست مطالب (Table of Contents)

<p class="desc">برای READMEهای طولانی، یک فهرست با لینک داخلی به هر بخش:</p>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r">## </span><span class="g fa">فهرست مطالب</span><br>
<span class="r">- </span><bdi class="ltr">[<span class="g fa">درباره پروژه</span>](<span class="y">#درباره-پروژه</span>)</bdi><br>
<span class="r">- </span><bdi class="ltr">[<span class="g fa">نصب</span>](<span class="y">#نصب</span>)</bdi><br>
<span class="r">- </span><bdi class="ltr">[<span class="g fa">نحوه استفاده</span>](<span class="y">#نحوه-استفاده</span>)</bdi><br>
<span class="r">- </span><bdi class="ltr">[<span class="g fa">لایسنس</span>](<span class="y">#لایسنس</span>)</bdi>
</div>

<div class="jump"><span>درباره پروژه</span><span>نصب</span><span>نحوه استفاده</span><span>لایسنس</span></div>

> نکته فنی: لینک هر تیتر به‌صورت خودکار از روی متنش ساخته می‌شه (حروف کوچک، فاصله‌ها با <code>-</code> جایگزین می‌شن). می‌تونید با کلیک روی تیتر توی GitHub، لینکش رو کپی کنید.

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x06</span> // about_and_features()</span></div>

## <span class="ic ic-green"><span class="i i-check"></span></span> درباره‌ی پروژه و امکانات

<div class="cols">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r">## </span><span class="g fa">درباره پروژه</span><br>
<span class="cm fa">این پروژه برای درک بهتر مفاهیم اشاره‌گر و حافظه‌ی پویا</span><br>
<span class="cm fa">در زبان C پیاده‌سازی شده است.</span><br><br>
<span class="r">## </span><span class="g fa">امکانات</span><br>
<span class="y">✅ </span><span class="cm fa">منوی شروع بازی</span><br>
<span class="y">✅ </span><span class="cm fa">ذخیره‌ی بهترین امتیاز</span><br>
<span class="y">✅ </span><span class="cm fa">سه سطح دشواری</span><br>
<span class="r">🔜 </span><span class="cm fa">حالت دو نفره (به‌زودی)</span>
</div>
<div class="card">
<div class="features">
<div><span class="i i-check"></span><span>منوی شروع بازی</span></div>
<div><span class="i i-check"></span><span>ذخیره‌ی بهترین امتیاز</span></div>
<div><span class="i i-check"></span><span>سه سطح دشواری</span></div>
<div class="soon"><span class="i i-tool"></span><span>حالت دو نفره (به‌زودی)</span></div>
</div>

استفاده از لیست برای امکانات، خیلی راحت‌تر از پاراگراف خونده می‌شه.

</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x07</span> // screenshot_demo()</span></div>

## <span class="ic ic-violet"><span class="i i-image"></span></span> اسکرین‌شات و دمو

<div class="cols">
<div class="card">

- یک تصویر، ارزش هزاران کلمه توضیح رو داره
- برای پروژه‌های تعاملی (بازی، رابط کاربری)، یک **GIF کوتاه** از اجرای برنامه تاثیر خیلی زیادی داره
- تصاویر رو معمولاً در یک پوشه‌ی جدا (مثل <code>assets/</code>) نگه می‌دارن

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r">## </span><span class="g fa">دمو</span><br>
<bdi class="ltr">![<span class="g fa">اسکرین‌شات بازی</span>](<span class="y">./assets/screenshot.png</span>)</bdi>
<div class="game"><span class="seg s1"></span><span class="seg s2"></span><span class="seg s3"></span><span class="seg s4"></span><span class="apple"></span></div>
</div>
</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x08</span> // prerequisites_install()</span></div>

## <span class="ic ic-amber"><span class="i i-tool"></span></span> پیش‌نیازها و نصب

<div class="cols">
<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r">## </span><span class="g fa">پیش‌نیازها</span><br>
<span class="cm fa">کامپایلر GCC نسخه ۹ یا بالاتر</span><br>
<span class="cm fa">سیستم‌عامل لینوکس یا WSL</span>
</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="cm">## Installation</span><br>
<span class="cm">```bash</span><br>
<span class="g">git clone https://github.com/username/snake-game.git</span><br>
<span class="g">cd snake-game</span><br>
<span class="g">make</span><br>
<span class="cm">```</span>
</div>
</div>

<div class="terminal"><span>$ git clone ...</span><span>$ cd snake-game</span><span>$ make</span><span>✓ build done</span></div>

> دستورها باید کپی‌پیست‌شدنی و تست‌شده باشن — اگه کار نکنن، پروژه رو می‌بندن و می‌رن!

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x09</span> // usage()</span></div>

## <span class="ic ic-green"><span class="i i-code"></span></span> نحوه‌ی استفاده (Usage)

<div class="cols">
<div class="card">
<h3><span class="ic-sm"><span class="i i-tool"></span></span> کلیدهای کنترل</h3>

<div class="mini-table">
<div class="mini-row mini-head"><span class="mini-label">کلید</span><span class="mini-desc">عملکرد</span></div>
<div class="mini-row"><span class="mini-label"><code>W A S D</code></span><span class="mini-desc">حرکت مار</span></div>
<div class="mini-row"><span class="mini-label"><code>P</code></span><span class="mini-desc">توقف بازی</span></div>
<div class="mini-row"><span class="mini-label"><code>Q</code></span><span class="mini-desc">خروج</span></div>
</div>

</div>

<div class="code-block">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r">## </span><span class="g fa">نحوه استفاده</span><br>
<span class="cm fa">برای اجرای برنامه:</span><br>
<span class="cm">```bash</span><br>
<span class="g">./snake</span><br>
<span class="cm">```</span>
<div class="keys"><div class="kr"><span class="key k-w">W</span></div><div class="kr"><span class="key k-a">A</span><span class="key k-s">S</span><span class="key k-d">D</span></div></div>
</div>
</div>

> اینجا دقیقاً همون‌جاییه که ترکیب **بلوک کد + جدول** که هفته‌ی قبل یاد گرفتیم به کار می‌ره.

---

<!-- _class: compact -->

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0A</span> // tech_contrib_license()</span></div>

## <span class="ic"><span class="i i-branch"></span></span> تکنولوژی‌ها، مشارکت و لایسنس

<div class="code-block card-mb">
<div class="dots"><span class="dot dot-coral"></span><span class="dot dot-gold"></span><span class="dot dot-teal"></span></div>
<span class="r">## </span><span class="g fa">تکنولوژی‌های استفاده‌شده</span><br>
<span class="cm fa">زبان C، کتابخانه‌ی SDL2، ابزار build: Make</span><br><br>
<span class="r">## </span><span class="g fa">مشارکت</span><br>
<span class="cm fa">Pull request ها خوش‌آمدند، بعد از هماهنگی با یک Issue.</span><br><br>
<span class="r">## </span><span class="g fa">لایسنس</span><br>
<span class="cm fa">این پروژه تحت لایسنس MIT منتشر شده است.</span>
</div>

<div class="card">

لایسنس مشخص می‌کنه دیگران چه حقی برای استفاده از کد شما دارن — MIT یکی از رایج‌ترین‌هاست.

</div>

<div class="chips"><span class="chip">C</span><span class="chip">SDL2</span><span class="chip">Make</span><span class="chip ok"><span class="i i-check"></span> MIT License</span></div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0B</span> // common_mistakes()</span></div>

## <span class="ic ic-rose"><span class="i i-flag"></span></span> چند اشتباه رایج دانشجویی

<div class="card mistakes">

- ❌ نوشتن فقط «این پروژه‌ی درسیه» بدون هیچ توضیح دیگه
- ❌ کپی کردن README یک پروژه‌ی دیگه بدون تغییر محتوا
- ❌ دستورهای نصب که تست نشدن و اجرا نمی‌شن
- ❌ یک دیوار متن بدون هیچ تیتر یا لیستی
- ❌ فراموش کردن به‌روزرسانی README بعد از تغییر پروژه

</div>

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0C</span> // classroom_exercise()</span></div>

## <span class="ic ic-green"><span class="i i-edit"></span></span> تمرین کلاسی / پیش‌نمایش تکلیف

<p class="desc">تکلیف این هفته: نوشتن یک <code>README.md</code> واقعی برای یکی از پروژه‌های خودتون، شامل حداقل:</p>

<div class="card card-mb todo">

1. عنوان + توضیح کوتاه
2. بخش نصب و اجرا
3. بخش نحوه‌ی استفاده
4. حداقل یک جدول یا لیست
5. لایسنس (حتی اگه فقط MIT انتخاب کنید)

</div>

> پیشنهاد تدریس: در کلاس، صفحه‌ی GitHub یک پروژه‌ی متن‌باز معروف رو باز کنید و با هم ساختارش رو تحلیل کنید.

---

<!-- transition: scrolldown -->

<div class="eyebrow-row"><span class="eyebrow"><span class="addr">0x0D</span> // summary()</span></div>

## <span class="ic"><span class="i i-book"></span></span> جمع‌بندی

<div class="card card-mb">

**README** = مستندات + بازاریابی + راهنمای اجرا، همه در یک فایل

</div>

- ساختار منظم (تیتر → توضیح → نصب → استفاده → لایسنس) رو همیشه رعایت کنید
- بهترین README اونیه که یک غریبه بتونه فقط با خوندنش، پروژه رو اجرا کنه
- **قدم بعدی:** حالا که README بلدیم، بریم سراغ ساخت اسلاید حرفه‌ای با همین سینتکس، با Marp ←

<div class="chips"><span class="chip">مستندات</span><span class="op">+</span><span class="chip">بازاریابی</span><span class="op">+</span><span class="chip">راهنمای اجرا</span><span class="op">=</span><span class="chip ok">README</span></div>

---

<!-- transition: scrolldown -->

<!-- _class: lead -->

<div class="prompt"><span class="sym">$</span> cat resources.md<span class="cursor">_</span></div>

# منابع بیشتر

<div class="card card-closing">
<h3><span class="ic-sm"><span class="i i-book"></span></span> برای مطالعه بیشتر</h3>

- الگوهای برتر: [Awesome README](https://github.com/matiassingers/awesome-readme)
- ابزار ساخت سریع: [Make a README](https://www.makeareadme.com)
- ساخت Badge: [Shields.io](https://shields.io)

</div>

<div class="starrow"><span class="starbtn"><span class="i i-star"></span> Star this repo</span></div>
