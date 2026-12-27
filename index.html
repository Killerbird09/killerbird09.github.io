<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Date planner</title>
<meta name="robots" content="noindex">
<meta name="theme-color" content="#221e36">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Date planner">
<link rel="apple-touch-icon" href="apple-touch-icon.png">
<link rel="icon" type="image/png" href="apple-touch-icon.png">
<link href="https://fonts.googleapis.com/css2?family=Catamaran:wght@500;700;800&display=swap" rel="stylesheet">
<style>
/* Midnight indigo, soft rounded panels, peach-to-violet gradient */
:root{--grad:linear-gradient(165deg,var(--g1) 0%,var(--g2) 30%,var(--g3) 68%,var(--g4) 100%)}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{display:flex;flex-direction:column;overflow:hidden;background:var(--bg);color:var(--text);font:500 16px/1.4 Catamaran,system-ui,sans-serif;-webkit-tap-highlight-color:transparent}
button,input,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none;padding:0;touch-action:manipulation}
button:disabled{opacity:.45;cursor:default}
:focus-visible{outline:3px solid var(--mark);outline-offset:2px}
[hidden]{display:none!important}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
<script>
/* ---------- themes: the same design in different colors ---------- */
// dark and light are: background, panel, raised, line, text, muted text, buttons, highlights
const THEMES = {
  indigo: { name: "Indigo", grad: "#ffb3a7 #e184c9 #8b5cf6 #4f35c0",
    cats: "#ffb3a1,#e06cb8 #ff9ccc,#8f5cf5 #c79bff,#6a4cf0 #9d8cff,#4a40cc #ffc2b0,#a056e0 #f48fd0,#6438c8",
    dark: "#221e36 #2c2745 #38315a #474070 #f7f4ff #9f99c0 #7c5cff #ff9fbd",
    light: "#f4f2fc #ffffff #ebe7fa #d8d2ef #221e36 #67618a #6c4cf0 #bd3473" },
  rose: { name: "Rose", grad: "#ffc3b0 #ff85a8 #dc3d76 #922257",
    cats: "#ffb7a8,#ec5f86 #ff9db8,#c9366f #f78fd0,#a9358f #ff8c94,#b8295a #ffc2a8,#e0607a #e58ac0,#7f2a6b",
    dark: "#2a1822 #38202e #48293b #63394f #fff4f8 #c9a0b3 #d93d74 #ffb0c8",
    light: "#fdf1f5 #ffffff #fbe3ec #f0cbd9 #3a1828 #85546b #c92c64 #b8255a" },
  ocean: { name: "Ocean", grad: "#74d6cc #35a9d6 #2673c4 #233f94",
    cats: "#6fd6cf,#2a8fc0 #57c2ee,#2a64c8 #8fb0ff,#4a56c8 #5a9be0,#27408f #7fdcb8,#238a9a #6cc6d8,#3b4fa6",
    dark: "#10222f #172e3f #1f3c51 #2f546f #effaff #94b8cc #1579b8 #7fe3e0",
    light: "#eef7fb #ffffff #dfeff7 #c2dcea #10222f #4a6c80 #0f6fae #0b7580" },
  forest: { name: "Forest", grad: "#bfcf74 #63b37b #2b8564 #1a514a",
    cats: "#c4d374,#5f8d3d #8fd39a,#2a7d59 #6cc4a8,#1f6f68 #5fae7a,#23543f #dcc376,#7f7f32 #7fc5b0,#356b52",
    dark: "#15231c #1d3027 #273f33 #395948 #f2fbf5 #9bbca9 #277e55 #b5e48c",
    light: "#f1f7f2 #ffffff #e3f0e6 #c8ddcd #15231c #4f6d5a #227049 #266f38" },
  sunset: { name: "Sunset", grad: "#ffc570 #fb8d62 #e24f62 #8c3170",
    cats: "#ffc778,#e86c3c #ffab7a,#d9475f #f78a8a,#a53a7c #c978a8,#6c3a86 #ffd27a,#d85f22 #ff9472,#b23b4f",
    dark: "#2b1c18 #392520 #4a302a #694439 #fff6f1 #ccaa9e #c25318 #ffc46b",
    light: "#fdf4ee #ffffff #fae7da #ecd0bd #3a2219 #84604f #b84c15 #a4500c" },
  classic: { name: "Classic", grad: "#4aa3ff #2484ef #0a6cdb #084f9f",
    cats: "#4aa3ff,#0a6fe0 #6c96ee,#2f5fc4 #63a8d8,#24688f #8490f0,#4a4fc0 #52ace4,#1270b8 #8c9bae,#4b586c",
    dark: "#000000 #1c1c1e #2c2c2e #434347 #ffffff #a1a1a8 #0a6fe0 #5aabff",
    light: "#f2f2f7 #ffffff #e8e8ee #d2d2d8 #111113 #626269 #0066d6 #0060c8" }
};
const look = (() => { try { return JSON.parse(localStorage.getItem("dp-look")) || {}; } catch { return {}; } })();
if (!Object.hasOwn(THEMES, look.theme)) look.theme = "indigo";
if (!["light", "dark", "auto"].includes(look.mode)) look.mode = "dark";
const phoneLight = matchMedia("(prefers-color-scheme: light)");
function applyLook() {
  const theme = THEMES[look.theme], root = document.documentElement;
  const mode = look.mode === "auto" ? (phoneLight.matches ? "light" : "dark") : look.mode;
  const set = (name, value) => root.style.setProperty("--" + name, value);
  const [bg, panel, raise, line, text, muted, accent, mark] = theme[mode].split(" ");
  Object.entries({ bg, panel, raise, line, text, muted, accent, mark, glow: accent + "55" }).forEach(([k, v]) => set(k, v));
  const grad = theme.grad.split(" ");
  grad.forEach((v, i) => set("g" + (i + 1), v));
  set("ink", grad[3]);
  theme.cats.split(" ").forEach((pair, i) => set("c" + i, `linear-gradient(150deg,${pair})`));
  root.style.colorScheme = mode;
  const bar = document.querySelector('meta[name="theme-color"]');
  if (bar) bar.content = bg;
}
applyLook();
phoneLight.addEventListener("change", applyLook);
</script>
</head>
<body>

<style>
main{flex:1;min-height:0;overflow-y:auto;overscroll-behavior:contain}
.view{max-width:460px;margin:0 auto;padding:20px 18px 28px;display:flex;flex-direction:column;gap:14px}
#status{margin:0 auto;max-width:460px;padding:14px 18px 0;text-align:center;color:var(--muted);font-size:14px}
#status:empty{display:none}
.hint{margin:0;color:var(--muted);font-size:14px;text-align:center}
h2{margin:0 2px -2px;font-size:21px;font-weight:700}
.grow{flex:1;min-width:0}
.label{color:var(--muted);font-weight:800;font-size:11px;letter-spacing:.09em;text-transform:uppercase}
.panel{background:var(--panel);border-radius:28px;padding:16px;display:flex;flex-direction:column;gap:12px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:40px;padding:0 15px;border-radius:99px;border:1.5px solid var(--line);color:var(--muted);font-weight:700;font-size:14px}
.chip[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:#fff}
.chip.mini{min-height:36px;padding:0 13px;font-size:13px}
.go{align-self:center;min-height:54px;padding:0 30px;border-radius:99px;background:var(--accent);color:#fff;font-weight:800;font-size:16px;box-shadow:0 10px 24px var(--glow);margin:4px 0}
.go::after{content:"›››";margin-left:14px;letter-spacing:-1px;font-size:20px;opacity:.65}
.go:active:not(:disabled){transform:scale(.97)}
.ghost{align-self:center;min-height:46px;padding:0 24px;border-radius:99px;border:1.5px solid var(--line);font-weight:700}
.small{min-height:44px;padding:0 16px;border-radius:99px;border:1.5px solid var(--line);font-weight:700;flex:none}
.field{flex:1;min-width:0;border-radius:99px;border:1.5px solid var(--line);padding:11px 18px;background:transparent;font-size:16px;min-height:46px}
.field::placeholder{color:var(--muted)}
textarea.field{border-radius:24px;resize:vertical}
form{display:flex;gap:8px;margin:0}
form.panel{gap:12px}
</style>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><linearGradient id="grad" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="24" y2="24"><stop style="stop-color:var(--mark)"/><stop offset=".5" style="stop-color:var(--g2)"/><stop offset="1" style="stop-color:var(--accent)"/></linearGradient></svg>
<main id="main">
<p id="status" role="status">Loading your ideas…</p>

<style>
.row{display:flex;align-items:center;gap:13px;width:100%;padding:11px 14px 11px 11px;border-radius:99px;background:var(--panel);text-align:left}
.row .orb{width:44px;height:44px;background:var(--raise);color:var(--mark)}
.row b,.row small{display:block;line-height:1.3}
.row small{color:var(--muted);font-size:13px}
#filter-toggle[aria-expanded="true"] .chev{transform:rotate(90deg)}
.chev{color:var(--muted);display:flex;transition:transform .2s}
.count{display:flex;align-items:center;gap:10px;padding:14px;border-radius:32px;background:var(--grad);color:#fff;text-shadow:0 1px 8px rgba(20,10,40,.35)}
.count strong{font-size:44px;line-height:1;font-weight:800}
.count b,.count small{display:block;line-height:1.3}
.pill{flex:none;min-height:40px;padding:0 12px;border-radius:99px;background:#fff;color:var(--ink);font-weight:800;font-size:14px;text-shadow:none}
#date-form{flex-direction:row;flex-wrap:wrap}
#date-input{flex:1 1 100%}
.stack{display:flex;flex-direction:column;gap:10px}
.card{display:flex;align-items:center;gap:12px;padding:14px 12px 14px 14px;border-radius:28px;background:var(--panel)}
.orb{flex:none;width:48px;height:48px;border-radius:50%;display:grid;place-items:center;background:var(--g);color:#fff}
.card-main{flex:1;min-width:0}
.card-cat{color:var(--muted);font-weight:800;font-size:11px;letter-spacing:.09em;text-transform:uppercase}
.card-idea{margin:2px 0 0;font-weight:700;font-size:17px;line-height:1.3;min-height:2.6em;display:flex;align-items:center;overflow-wrap:anywhere}
.blank .card-idea{font-size:30px;font-weight:800;color:var(--mark)}
.blank.empty .card-idea{font-size:14px;font-weight:500;color:var(--muted)}
.actions{flex:none;display:flex;flex-direction:column;gap:7px}
.round{width:40px;height:40px;border-radius:50%;border:1.5px solid var(--line);display:grid;place-items:center;color:var(--muted)}
.round:active svg{transform:scale(.85)}
.lock[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:#fff}
.locked{box-shadow:inset 0 0 0 2px var(--accent)}
.quest{border:2px solid transparent;background:linear-gradient(var(--panel),var(--panel)) padding-box,var(--grad) border-box}
.hero{display:grid;grid-template-columns:48px 1fr auto;grid-template-areas:"orb . act" "main main main";row-gap:22px;padding:20px;border-radius:34px;background:var(--grad)}
.hero .orb{grid-area:orb;background:rgba(255,255,255,.25)}
.hero .card-main{grid-area:main}
.hero .actions{grid-area:act}
.hero .round{width:44px;height:44px;background:#fff;border-color:#fff;color:var(--ink)}
.hero .card-cat{color:#fff}
.hero .card-idea{font-size:26px;font-weight:800;line-height:1.2;color:#fff;text-shadow:0 1px 10px rgba(20,10,40,.4)}
.spinning .card-idea{opacity:.55}
.landed{animation:land .35s ease-out}
@keyframes land{40%{transform:scale(1.03)}}
#copy-fallback{min-height:160px;border-radius:24px;padding:14px;border:1.5px solid var(--line);background:var(--panel)}
</style>
<section class="view" id="view-plan">
  <div class="top">
    <div id="count"></div>
    <button type="button" class="round gear" id="settings-open" aria-label="Settings" data-icon="gear"></button>
  </div>
  <form class="panel" id="date-form" hidden>
    <span class="label" style="flex:1 1 100%">When is the next date?</span>
    <input type="date" class="field" id="date-input" aria-label="Next date">
    <button class="small">Save</button>
    <button type="button" class="small" id="date-clear">Remove date</button>
  </form>

  <button type="button" class="row" id="filter-toggle" aria-expanded="false">
    <span class="orb" data-icon="sliders"></span>
    <span class="grow"><b>Filters</b><small id="filter-summary">Everything included</small></span>
    <span class="chev" data-icon="chevron"></span>
  </button>
  <div class="panel" id="filter-panel" hidden>
    <span class="label">Today includes</span><div class="chips" id="plan-chips"></div>
    <span class="label">Budget</span><div class="chips" id="cost-chips"></div>
    <span class="label">Time</span><div class="chips" id="time-chips"></div>
    <span class="label">Where</span><div class="chips" id="place-chips"></div>
  </div>
  <button type="button" class="go" id="plan-go" disabled>Plan our day</button>
  <div class="stack" id="plan-cards"></div>
  <button type="button" class="ghost" id="done" hidden>We did it! Save to journal</button>
  <button type="button" class="ghost" id="plan-copy" hidden>Copy plan to send</button>
  <textarea id="copy-fallback" aria-label="Plan text to copy" readonly hidden></textarea>
</section>

<style>
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.tile{display:grid;grid-template-columns:1fr auto;grid-template-rows:auto 1fr auto;min-height:118px;padding:15px 17px;border-radius:28px;background:var(--panel);text-align:left}
.tile b{font-size:36px;line-height:1;font-weight:800}
.tile svg{width:32px;height:32px;stroke:url(#grad)}
.tile span{grid-column:1/-1;grid-row:3;font-size:12px;font-weight:800;letter-spacing:.09em;text-transform:uppercase;color:var(--muted);overflow-wrap:anywhere}
.tile[aria-pressed="true"]{background:var(--grad)}
.tile[aria-pressed="true"] span{color:#fff}
.tile[aria-pressed="true"] svg{stroke:#fff}
.tile:active{transform:scale(.97)}
</style>
<section class="view" id="view-quick" hidden>
  <button type="button" class="row" id="coin-open">
    <span class="orb" data-icon="coin"></span>
    <span class="grow"><b>Who decides?</b><small>Flip a coin</small></span>
    <span class="chev" data-icon="chevron"></span>
  </button>
  <div id="quick-result"></div>
  <p class="hint" id="quick-filters" hidden></p>
  <div class="grid" id="quick-grid"></div>
</section>

<style>
.hearts{display:flex;justify-content:center;gap:4px}
.hearts button{width:46px;height:44px;color:var(--line)}
.hearts button[aria-pressed="true"]{color:var(--mark)}
.file{position:relative;display:flex;align-items:center;justify-content:center;cursor:pointer}
.file input{position:absolute;inset:0;opacity:0;width:100%;cursor:pointer}
a.file{color:var(--text);text-decoration:none}
#j-preview{width:100%;max-height:220px;object-fit:cover;border-radius:20px}
.formrow{display:flex;gap:8px;justify-content:center}
.entries{display:flex;flex-direction:column;gap:12px}
.entry{background:var(--panel);border-radius:28px;overflow:hidden}
.entry img{display:block;width:100%;max-height:280px;object-fit:cover}
.entry-body{padding:14px 16px 16px}
.entry-top{display:flex;justify-content:space-between;align-items:center;gap:8px}
.entry-hearts{display:flex;gap:2px;color:var(--mark)}
.entry p{margin:8px 0 6px;white-space:pre-line;overflow-wrap:anywhere}
.quiet{min-height:36px;color:var(--muted);font-size:13px;text-decoration:underline}
</style>
<section class="view" id="view-journal" hidden>
  <h2>Date journal</h2>
  <button type="button" class="go" id="j-new">Add a date</button>
  <form class="panel" id="j-form" hidden>
    <input type="date" class="field" id="j-date" aria-label="Date" style="flex:none">
    <textarea class="field" id="j-text" rows="4" maxlength="2000" aria-label="What did you do?" placeholder="What did you do?" style="flex:none"></textarea>
    <div class="hearts" id="j-hearts" role="group" aria-label="Rating"></div>
    <label class="small file" id="j-photo-btn"><span id="j-photo-label">Add a photo</span><input type="file" id="j-photo" accept="image/*" aria-label="Add a photo"></label>
    <img id="j-preview" alt="Photo you picked" hidden>
    <div class="formrow">
      <button class="go" id="j-save">Save</button>
      <button type="button" class="ghost" id="j-cancel">Cancel</button>
    </div>
  </form>
  <p class="hint" id="j-empty">Your finished dates will show up here</p>
  <div class="entries" id="j-list"></div>
</section>

<style>
.ask{display:flex;flex-direction:column;justify-content:space-between;gap:24px;min-height:300px;padding:26px 24px;border-radius:36px;background:var(--grad);color:#fff;text-shadow:0 1px 10px rgba(20,10,40,.4)}
.ask .label{color:#fff}
.ask p{margin:0;font-size:30px;font-weight:800;line-height:1.2;overflow-wrap:anywhere}
.ask.landed p{animation:none}
</style>
<section class="view" id="view-questions" hidden>
  <h2>Questions for us</h2>
  <article class="ask" id="q-card" aria-live="polite">
    <span class="label" id="q-count"></span>
    <p id="q-text"></p>
    <span></span>
  </article>
  <button type="button" class="go" id="q-next">Next question</button>
  <button type="button" class="ghost" id="q-add">Add your own</button>
</section>

<style>
#add{flex-direction:column;gap:10px}
.tags{display:flex;flex-wrap:wrap;gap:6px 14px}
.tags>div{display:flex;flex-wrap:wrap;align-items:center;gap:6px;width:100%}
.tags .label{width:100%}
#cat-panel{display:flex;flex-direction:column;gap:14px}
#idea-list{list-style:none;margin:0;padding:6px 8px;background:var(--panel);border-radius:28px}
#idea-list:empty{display:none}
#idea-list li{display:flex;align-items:center;gap:6px;padding:4px 2px}
#idea-list li+li{border-top:1px solid var(--raise)}
#idea-list li:not(:has(form))::before{content:"";flex:none;width:12px;height:12px;margin-left:8px;border-radius:50%;background:var(--grad)}
#idea-list li form{flex:1;flex-direction:column;padding:8px 4px}
.idea-text{flex:1;min-width:0;text-align:left;padding:9px 10px;min-height:44px;overflow-wrap:anywhere}
.idea-text small{display:block;color:var(--muted);font-size:12px}
.del{flex:none;min-width:40px;height:40px;border-radius:99px;border:1.5px solid var(--line);color:var(--muted);font-weight:700;font-size:13px}
.del[data-armed]{background:var(--accent);border-color:var(--accent);color:#fff;padding:0 12px}
.tools{border-top:1px solid var(--line);padding-top:14px;display:flex;flex-direction:column;gap:10px}
#del-cat{color:var(--muted);text-decoration:underline;min-height:44px;font-size:14px}
</style>
<section class="view" id="view-ideas" hidden>
  <div class="chips" id="idea-chips"></div>
  <form id="newcat" hidden>
    <input class="field" id="newcat-name" aria-label="New category name" placeholder="New category name" maxlength="24" autocomplete="off">
    <button class="small">Create</button>
  </form>
  <div id="cat-panel" hidden>
    <form id="add">
      <textarea class="field" id="add-text" rows="2" aria-label="Type new ones, one per line" placeholder="Type a new idea (one per line)"></textarea>
      <div id="add-tags"></div>
      <button class="go" id="add-btn" disabled>Add to list</button>
    </form>
    <p class="hint">Tap one to change it</p>
    <ul id="idea-list"></ul>
    <div class="tools" id="cat-tools">
      <form id="rename">
        <input class="field" id="rename-name" aria-label="Category name" maxlength="24" autocomplete="off">
        <button class="small">Rename</button>
      </form>
      <button type="button" id="del-cat">Delete this category</button>
    </div>
  </div>
</section>

<style>
.top{display:flex;align-items:center;gap:8px}
#count{flex:1;min-width:0}
.gear{flex:none;width:44px;height:44px;background:var(--panel);border:0;color:var(--mark)}
.head{display:flex;align-items:center;gap:12px}
.head h2{margin:0}
.swatches{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.swatch{display:flex;flex-direction:column;align-items:center;gap:8px;padding:12px 4px;border-radius:24px;border:2px solid transparent;font-size:13px}
.swatch span{width:56px;height:56px;border-radius:50%}
.swatch[aria-pressed="true"]{border-color:var(--accent);background:var(--raise)}
</style>
<section class="view" id="view-settings" hidden>
  <div class="head"><button type="button" class="round" id="settings-back" aria-label="Back" data-icon="back"></button><h2>Settings</h2></div>
  <div class="panel">
    <span class="label">Light or dark</span>
    <div class="chips" id="mode-chips"></div>
  </div>
  <div class="panel">
    <span class="label">Theme</span>
    <div class="swatches" id="theme-list"></div>
  </div>
  <div class="panel" id="backup" hidden>
    <span class="label">Backup</span>
    <p class="hint">Everything is saved only on this phone, so keep a backup now and then.</p>
    <button type="button" class="small" id="b-save">Save a backup</button>
    <a class="small file" id="b-link" download="date-planner-backup.json" hidden>Download the backup file</a>
    <label class="small file">Restore a backup<input type="file" id="b-file" accept=".json,application/json"></label>
    <button type="button" class="go" id="b-restore" hidden>Replace everything with it</button>
  </div>
</section>
</main>

<style>
nav{flex:none;display:grid;grid-template-columns:repeat(5,1fr);padding:8px 6px 10px;border-top:1px solid var(--panel)}
nav button{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;min-height:56px;color:var(--muted);font-weight:700;font-size:12px}
nav button svg{width:25px;height:25px;stroke:url(#grad)}
nav button::after{content:"";width:6px;height:6px;border-radius:50%}
nav button[aria-current="page"]{color:var(--text)}
nav button[aria-current="page"]::after{background:var(--accent)}
#toast{z-index:6;position:fixed;left:18px;right:18px;bottom:96px;margin:auto;max-width:420px;background:var(--raise);border-radius:99px;padding:12px 18px;font-weight:700;text-align:center;box-shadow:0 10px 28px rgba(0,0,0,.4)}
</style>
<nav>
  <button type="button" data-tab="plan"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round" aria-hidden="true"><path d="M12 21s-7-6-7-11a7 7 0 0 1 14 0c0 5-7 11-7 11z"/><circle cx="12" cy="10" r="2.5"/></svg>Plan day</button>
  <button type="button" data-tab="quick"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="4" y="4" width="16" height="16" rx="4"/><path d="M9 9h.01M15 15h.01M12 12h.01" stroke-width="3" stroke-linecap="round"/></svg>Quick pick</button>
  <button type="button" data-tab="questions"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 4h14a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-8l-5 4v-4H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z"/><path d="M10 8.500a2 2 0 1 1 3 1.700c-.700.400-1 .700-1 1.300M12 14h.010"/></svg>Questions</button>
  <button type="button" data-tab="journal"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round" aria-hidden="true"><path d="M7 3h10a1 1 0 0 1 1 1v17l-6-4-6 4V4a1 1 0 0 1 1-1z"/></svg>Journal</button>
  <button type="button" data-tab="ideas"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M9 6h11M9 12h11M9 18h11M4 6h.01M4 12h.01M4 18h.01"/></svg>Our ideas</button>
</nav>
<style>
.sheet{position:fixed;inset:0;z-index:5;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:24px;padding:24px;background:var(--bg)}
.toss{width:210px;height:210px;perspective:900px;cursor:pointer}
.toss.up{animation:toss 1.8s ease-in-out}
@keyframes toss{45%{transform:translateY(-110px) scale(1.12)}}
.coin{position:relative;display:block;width:100%;height:100%;transform-style:preserve-3d;-webkit-transform-style:preserve-3d;transition:transform 1.8s cubic-bezier(.25,.6,.25,1)}
.face{position:absolute;inset:0;display:grid;place-items:center;border-radius:50%;border:9px solid rgba(255,255,255,.35);font-size:44px;font-weight:800;color:#fff;text-shadow:0 2px 10px rgba(20,10,40,.45);backface-visibility:hidden;-webkit-backface-visibility:hidden}
.heads{background:var(--c0)}
.tails{background:var(--c3);transform:rotateX(180deg)}
#coin-result{min-height:44px;margin:0;font-size:32px;font-weight:800}
</style>
<div class="sheet" id="coin-sheet" role="dialog" aria-modal="true" aria-label="Coin flip" hidden>
  <div class="toss" id="toss" aria-hidden="true"><div class="coin" id="coin"><span class="face heads">Quinn</span><span class="face tails">Lucca</span></div></div>
  <p id="coin-result" role="status"></p>
  <button type="button" class="go" id="coin-flip">Flip it</button>
  <button type="button" class="ghost" id="coin-close">Close</button>
</div>
<div id="toast" role="alert" hidden></div>

<script>
// Saves everything on this phone, so the app works without any account.
(() => {
  // Earlier copies kept two separate sets of saved data; open whichever was used last
  const read = k => { try { return localStorage.getItem(k); } catch { return null; } };
  const lastUsed = raw => { try { const d = JSON.parse(raw); return Math.max(1, ...[...Object.values(d.ideas || {}), ...Object.values(d.journal || {})].map(x => Number(x.at) || 0)); } catch { return 0; } };
  const blank = /blank\.html$/.test(location.pathname) || lastUsed(read("dateapp-blank-data")) > lastUsed(read("dateapp-data"));
  const KEY = blank ? "dateapp-blank-data" : "dateapp-data";
  const STORE = blank ? "dateapp-blank" : "dateapp";
  const PREFIX = blank ? "b2-" : "a2-";
  const SEED = {"cats":{"activity":{"color":1,"name":"Activity","order":20},"breakfast":{"color":0,"name":"Breakfast","order":10},"dinner":{"color":4,"name":"Dinner","order":50},"lounging":{"color":3,"name":"Lounging","order":40},"lunch":{"color":2,"name":"Lunch","order":30},"sweet":{"color":5,"name":"Sweet treat","order":60}},"ideas":{},"state":{},"journal":{}};
  const metadata = { fromCache: false };
  const copy = v => JSON.parse(JSON.stringify(v));
  const newId = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
  const isObject = v => !!v && typeof v === "object" && !Array.isArray(v);
  const isTable = t => isObject(t) && Object.values(t).every(isObject);
  const valid = d => isObject(d) && isTable(d.cats) && isTable(d.ideas) && ["state", "journal"].every(n => d[n] === undefined || isTable(d[n]));
  const full = e => { const err = new Error("save"); if (e && e.name === "QuotaExceededError") err.code = "quota_exceeded"; return err; };

  function load() {
    let raw = null;
    try { raw = localStorage.getItem(KEY); } catch {}
    if (raw) {
      try { const d = JSON.parse(raw); if (valid(d)) return d; } catch {}
      try { localStorage.setItem(KEY + "-broken", raw); } catch {}
    }
    return copy(SEED);
  }

  const subs = new Map();
  const emit = key => (subs.get(key) || []).forEach(fire => setTimeout(fire));
  const listen = (key, read, next) => {
    const fire = () => next(read());
    if (!subs.has(key)) subs.set(key, new Set());
    subs.get(key).add(fire);
    setTimeout(fire);
    return () => subs.get(key).delete(fire);
  };
  function write(c, id, change) {
    const d = load();
    d[c] = d[c] || {};
    change(d[c]);
    try { localStorage.setItem(KEY, JSON.stringify(d)); } catch (e) { throw full(e); }
    emit(c);
    emit(c + "/" + id);
  }

  const docSnap = (table, id) => {
    const found = Object.hasOwn(table, id) ? table[id] : undefined;
    return { id, exists: !!found, metadata, data: () => found && copy(found) };
  };
  const ref = (c, id) => ({
    id,
    set: async v => write(c, id, t => { t[id] = copy(v); }),
    update: async v => write(c, id, t => { if (!Object.hasOwn(t, id)) throw new Error("missing"); Object.assign(t[id], copy(v)); }),
    delete: async () => write(c, id, t => { delete t[id]; }),
    onSnapshot: next => listen(c + "/" + id, () => docSnap(load()[c] || {}, id), next)
  });
  const db = {
    doc: path => ref(...path.split("/")),
    collection: c => ({
      doc: id => ref(c, id || newId()),
      add: async v => { const r = ref(c, newId()); await r.set(v); return r; },
      onSnapshot: next => listen(c, () => {
        const table = load()[c] || {};
        const docs = Object.keys(table).map(id => docSnap(table, id));
        return { empty: !docs.length, docs, metadata };
      }, next)
    })
  };

  // Photos are too big for localStorage, so they go in IndexedDB
  let opened;
  const base = () => opened || (opened = new Promise((done, fail) => {
    const request = indexedDB.open(STORE, 1);
    request.onupgradeneeded = () => request.result.createObjectStore("photos");
    request.onsuccess = () => done(request.result);
    request.onerror = () => { opened = null; fail(request.error); };
  }));
  async function photos(mode, run) {
    const open = await base();
    return new Promise((done, fail) => {
      const t = open.transaction("photos", mode);
      const request = run(t.objectStore("photos"));
      t.oncomplete = () => done(request.result);
      t.onerror = t.onabort = () => fail(full(t.error));
    });
  }
  const putPhoto = async (id, blob) => {
    const bytes = await blob.arrayBuffer();
    await photos("readwrite", s => s.put({ type: blob.type, bytes }, id));
  };
  const getPhoto = async id => {
    const p = await photos("readonly", s => s.get(id));
    return p ? new Blob([p.bytes], { type: p.type }) : null;
  };
  const assets = {
    upload: async blob => { const id = newId(); await putPhoto(id, blob); return { id }; },
    delete: async id => { await photos("readwrite", s => s.delete(id)); }
  };

  const urls = new Map();
  const asDataURL = blob => new Promise((done, fail) => {
    const reader = new FileReader();
    reader.onload = () => done(reader.result);
    reader.onerror = () => fail(reader.error);
    reader.readAsDataURL(blob);
  });
  window.dateApp = {
    prefix: PREFIX,
    async photoURL(id) {
      if (!urls.has(id)) {
        const blob = await getPhoto(id);
        if (!blob) return null;
        urls.set(id, URL.createObjectURL(blob));
      }
      return urls.get(id);
    },
    async backup() {
      const data = load(), pictures = {};
      for (const entry of Object.values(data.journal || {})) {
        if (!entry.photo) continue;
        const blob = await getPhoto(entry.photo);
        if (blob) pictures[entry.photo] = await asDataURL(blob);
      }
      return JSON.stringify({ app: "date-planner", version: 1, data, photos: pictures });
    },
    async restore(text) {
      const file = JSON.parse(text);
      if (!file || file.app !== "date-planner" || !valid(file.data)) throw new Error("not a backup");
      for (const [id, url] of Object.entries(file.photos || {})) {
        if (String(url).startsWith("data:image/")) await putPhoto(id, await (await fetch(url)).blob());
      }
      localStorage.setItem(KEY, JSON.stringify(file.data));
      for (const k of ["cache", "state", "next", "asked", "asking"]) localStorage.removeItem(PREFIX + k);
    }
  };
  window.claude = { use: async name => name === "db" ? db : name === "assets" ? assets : null };
  if (navigator.storage && navigator.storage.persist) navigator.storage.persist().catch(() => {});
})();
</script>
<script>
const $ = id => document.getElementById(id);
const calm = matchMedia("(prefers-reduced-motion: reduce)").matches;

/* ---------- icons and colors ---------- */
const svg = (paths, size = 22, fill = "none") => `<svg width="${size}" height="${size}" viewBox="0 0 24 24" fill="${fill}" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${paths}</svg>`;
const HEART = '<path d="M12 20s-8-4.7-8-10.500A4.500 4.500 0 0 1 12 7a4.500 4.500 0 0 1 8 2.500C20 15.300 12 20 12 20z"/>';
const PATHS = {
  breakfast: '<path d="M5 9h11v5a5 5 0 0 1-5 5h-1a5 5 0 0 1-5-5zM16 10h1.500a2.500 2.500 0 0 1 0 5H16M8 3v3M12 3v3"/>',
  activity: '<circle cx="12" cy="12" r="9"/><path d="m15.500 8.500-2 5-5 2 2-5z"/>',
  lunch: '<path d="M7 3v18M4 3v5a3 3 0 0 0 6 0V3M18 21V3c-2.500 2-4 5.500-4 11h4"/>',
  lounging: '<path d="M5 11V8a3 3 0 0 1 3-3h8a3 3 0 0 1 3 3v3M3 13a2 2 0 0 1 4 0v2h10v-2a2 2 0 0 1 4 0v5H3zM6 18v2M18 18v2"/>',
  dinner: '<path d="M20 14.500A8.500 8.500 0 0 1 9.500 4a8.500 8.500 0 1 0 10.500 10.500z"/>',
  sweet: '<path d="M7 10a5 5 0 0 1 10 0M6 10h12l-6 11z"/>',
  quest: '<path d="m12 3 2.700 5.600 6.100.800-4.500 4.200 1.200 6.100L12 16.700l-5.500 3 1.200-6.100-4.500-4.200 6.100-.800z"/>',
  other: HEART
};
const UI = {
  shuffle: '<path d="M20 11a8 8 0 0 0-14-4L4 9M4 4v5h5M4 13a8 8 0 0 0 14 4l2-2M20 20v-5h-5"/>',
  lock: '<rect x="5" y="11" width="14" height="9" rx="2.500"/><path d="M8 11V8a4 4 0 0 1 8 0v3"/>',
  unlock: '<rect x="5" y="11" width="14" height="9" rx="2.500"/><path d="M8 11V8a4 4 0 0 1 7.500-2"/>',
  calendar: '<rect x="4" y="5" width="16" height="15" rx="4"/><path d="M8 3v4M16 3v4M4 10h16"/>',
  sliders: '<path d="M4 7h10M18 7h2M4 17h2M10 17h10"/><circle cx="16" cy="7" r="2"/><circle cx="8" cy="17" r="2"/>',
  chevron: '<path d="m9 6 6 6-6 6"/>',
  gear: '<circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2.200"/><path d="M12 2.500V6M12 18v3.500M2.500 12H6M18 12h3.500M5.300 5.300l2.500 2.500M16.200 16.200l2.500 2.500M18.700 5.300l-2.500 2.500M7.800 16.200l-2.500 2.500"/>',
  back: '<path d="m15 6-6 6 6 6"/>',
  coin: '<circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="4.500"/>'
};
const icon = id => svg(Object.hasOwn(PATHS, id) ? PATHS[id] : PATHS.other, 24);
const colorOf = c => `--g:var(--c${Math.abs(Math.trunc(Number(c.color) || 0)) % 6})`;

const QUEST = { id: "quest", name: "Side quest", color: 0 };
const QUESTION = { id: "question", name: "Questions", color: 1 };
const special = id => id === "quest" || id === "question";
const COSTS = [["free", "Free"], ["cheap", "Cheap"], ["moderate", "Moderate"], ["fancy", "Fancy"]];
const TIMES = [["1h", "Under 1 hr"], ["3h", "1–3 hrs"], ["5h", "3–5 hrs"], ["day", "All day"]];
const PLACES = [["in", "Stay in"], ["out", "Go out"]];

/* ---------- what the app remembers ---------- */
const PREFIX = (window.dateApp && window.dateApp.prefix) || "a2-";
const named = key => key.replace(/^a2-/, PREFIX);
const local = {
  get(key, fallback) { try { return JSON.parse(localStorage.getItem(named(key))) ?? fallback; } catch { return fallback; } },
  set(key, value) { try { localStorage.setItem(named(key), JSON.stringify(value)); } catch {} }
};
// Filters remember what is switched off, so a newly added option starts switched on
const BEFORE = { costs: ["free", "cheap", "fancy"], times: [], places: ["in", "out"] };
function switchedOn(key, list) {
  const old = local.get("a2-" + key, null);
  // Moderate is new: leave it on only for someone who had both neighbors on
  const gone = old ? BEFORE[key].filter(v => !old.includes(v)) : [];
  if (key === "costs" && (gone.includes("cheap") || gone.includes("fancy"))) gone.push("moderate");
  const off = local.get(`a2-${key}-off`, gone);
  const on = list.map(x => x[0]).filter(v => !off.includes(v));
  return on.length ? on : list.map(x => x[0]);
}
const cleanDay = d => ({ plan: { ...(d && d.plan) }, locked: [...((d && d.locked) || [])] });
const stable = v => JSON.stringify(v, (k, x) => x && typeof x === "object" && !Array.isArray(x) ? Object.fromEntries(Object.entries(x).sort()) : x);

const cache = local.get("a2-cache", { cats: [], ideas: [] });
const S = {
  cats: cache.cats, ideas: cache.ideas, journal: [],
  today: cleanDay(local.get("a2-state", { plan: local.get("a2-plan", {}) })),
  next: local.get("a2-next", null),
  off: local.get("a2-off", []),
  costs: switchedOn("costs", COSTS),
  times: switchedOn("times", TIMES),
  places: switchedOn("places", PLACES),
  quick: local.get("a2-quick", null),
  tab: "plan", ideaCat: null
};

let db = null, assets = null;
let ready = false;       // lists and today's plan have been read from storage
let offline = false;     // storage isn't available in this view
let editing = null, renameFor = null, armedCat = null;
const addTags = { cost: null, time: null, place: null };

function el(tag, props = {}, ...kids) {
  const node = document.createElement(tag);
  for (const [k, v] of Object.entries(props)) {
    if (k === "style") node.style.cssText = v;
    else if (k === "html") node.innerHTML = v;      // only used with the fixed icons above
    else if (k.includes("-")) node.setAttribute(k, v);
    else node[k] = v;
  }
  node.append(...kids);
  return node;
}

let toastTimer;
function toast(message) {
  $("toast").textContent = message;
  $("toast").hidden = false;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => $("toast").hidden = true, 3500);
}

async function save(work) {
  if (!ready) { toast("Still connecting. Try again in a moment."); return false; }
  try { await work(); return true; }
  catch (e) {
    toast(e && e.code === "quota_exceeded" ? "Storage is full. Delete a few things first." : "That didn't save. Check your connection and try again.");
    return false;
  }
}

// Today's plan is saved one write at a time
let dirty = false, writing = false;
function changed() { local.set("a2-state", S.today); dirty = true; flush(); }
async function flush() {
  if (writing || !ready || !dirty) return;
  writing = true;
  while (dirty) {
    dirty = false;
    if (!await save(() => db.doc("state/today").set(cleanDay(S.today)))) break;
  }
  writing = false;
}

/* ---------- ideas and drawing ---------- */
const ideasIn = cat => S.ideas.filter(i => i.cat === cat);
const findIdea = id => S.ideas.find(i => i.id === id);
const fits = i => i.cat === "quest" || ((!i.cost || S.costs.includes(i.cost)) && (!i.time || S.times.includes(i.time)) && (!i.place || S.places.includes(i.place)));
const poolFor = cat => ideasIn(cat).filter(fits);

function draw(cat, previous) {
  let pool = poolFor(cat);
  if (pool.length > 1) pool = pool.filter(i => i.id !== previous);
  return pool.length ? pool[Math.floor(Math.random() * pool.length)].id : null;
}

function spin(card, cat, delay) {
  const line = card.querySelector(".card-idea");
  const finalText = line.textContent;
  const pool = poolFor(cat);
  if (calm || pool.length < 2 || card.classList.contains("blank")) return;
  card.classList.add("spinning");
  let n = 0;
  const start = Math.floor(Math.random() * pool.length);
  const ticks = 9 + Math.round(delay / 70);
  line.textContent = pool[start].text;
  const timer = setInterval(() => {
    if (++n < ticks) { line.textContent = pool[(start + n) % pool.length].text; return; }
    clearInterval(timer);
    line.textContent = finalText;
    card.classList.replace("spinning", "landed");
  }, 70);
}

function roundButton(kind, label, iconPaths, onclick, disabled) {
  return el("button", { type: "button", className: "round " + kind, "aria-label": label, html: svg(iconPaths, 19), onclick, disabled: !!disabled });
}

function planCard(cat, opts) {
  const idea = opts.ideaId && findIdea(opts.ideaId);
  const has = ideasIn(cat.id).length > 0;
  const can = poolFor(cat.id).length > 0;
  const text = idea ? idea.text : !has ? "No ideas here yet. Add some in Our ideas." : !can ? "Nothing matches your filters" : "?";
  const classes = ["card"];
  if (opts.hero) classes.push("hero");
  if (cat.id === "quest") classes.push("quest");
  if (opts.locked) classes.push("locked");
  if (!idea) classes.push("blank", ...(has && can ? [] : ["empty"]));

  const card = el("article", { className: classes.join(" "), style: colorOf(cat) },
    el("span", { className: "orb", html: icon(cat.id) }),
    el("div", { className: "card-main" },
      el("span", { className: "card-cat", textContent: cat.name }),
      el("p", { className: "card-idea", textContent: text })));

  const actions = el("div", { className: "actions" });
  if (opts.onLock && idea) {
    const lock = roundButton("lock", `${opts.locked ? "Unlock" : "Lock"} ${cat.name}`, opts.locked ? UI.lock : UI.unlock, opts.onLock);
    lock.setAttribute("aria-pressed", String(!!opts.locked));
    actions.append(lock);
  }
  actions.append(roundButton("swap", `${idea ? "Swap" : "Draw"} ${cat.name}`, UI.shuffle, opts.onSwap, !can || opts.locked));
  card.append(actions);
  return card;
}

/* ---------- plan the day ---------- */
const chosenCats = () => [...S.cats, QUEST].filter(c => !S.off.includes(c.id));
const isLocked = id => S.today.locked.includes(id) && !!findIdea(S.today.plan[id]);
const without = (list, id) => list.filter(x => x !== id);
const shown = () => chosenCats().map(c => [c, findIdea(S.today.plan[c.id])]).filter(([c, i]) => i);

// Draw a new idea for one card
function redraw(id) {
  S.today.plan[id] = draw(id, S.today.plan[id]);
  S.today.locked = without(S.today.locked, id);
}

function filterSummary(withCats) {
  const names = (list, chosen) => list.filter(x => chosen.includes(x[0])).map(x => x[1]).join(" or ");
  const parts = [], total = S.cats.length + 1;
  if (withCats && chosenCats().length < total) parts.push(`${chosenCats().length} of ${total} categories`);
  if (S.costs.length < COSTS.length) parts.push(names(COSTS, S.costs));
  if (S.times.length < TIMES.length) parts.push(names(TIMES, S.times));
  if (S.places.length < PLACES.length) parts.push(names(PLACES, S.places));
  return parts.join(" · ") || "Everything included";
}

function filterChips(box, list, key) {
  $(box).replaceChildren(...list.map(([value, label]) => {
    const on = S[key].includes(value);
    return el("button", { type: "button", className: "chip", textContent: label, "aria-pressed": String(on), onclick: () => {
      if (on && S[key].length === 1) { toast("Keep at least one on"); return; }
      S[key] = on ? without(S[key], value) : [...S[key], value];
      local.set(`a2-${key}-off`, list.map(x => x[0]).filter(v => !S[key].includes(v)));
      renderPlan();
      renderQuick(false);
    } });
  }));
}

function renderPlan(spinning = []) {
  const playable = ready || offline;
  $("plan-chips").replaceChildren(...[...S.cats, QUEST].map(c => {
    const on = !S.off.includes(c.id);
    return el("button", { type: "button", className: "chip", textContent: c.name, "aria-pressed": String(on), onclick: () => {
      S.off = on ? [...S.off, c.id] : without(S.off, c.id);
      local.set("a2-off", S.off);
      renderPlan();
    } });
  }));
  $("filter-summary").textContent = filterSummary(true);
  filterChips("cost-chips", COSTS, "costs");
  filterChips("time-chips", TIMES, "times");
  filterChips("place-chips", PLACES, "places");

  const chosen = chosenCats();
  const cards = chosen.map(c => planCard(c, {
    ideaId: S.today.plan[c.id],
    locked: isLocked(c.id),
    onLock: () => {
      if (!playable) return;
      S.today.locked = isLocked(c.id) ? without(S.today.locked, c.id) : [...S.today.locked, c.id];
      changed(); renderPlan();
    },
    onSwap: () => {
      if (!playable) return;
      redraw(c.id);
      changed(); renderPlan([c.id]);
    }
  }));
  $("plan-cards").replaceChildren(...cards);
  let step = 0;
  chosen.forEach((c, i) => { if (spinning.includes(c.id)) spin(cards[i], c.id, step++ * 200); });

  const drawn = chosen.some(c => findIdea(S.today.plan[c.id]));
  $("plan-go").textContent = drawn ? "Shuffle the whole day" : "Plan our day";
  $("plan-go").disabled = !playable || !chosen.some(c => poolFor(c.id).length);
  $("done").hidden = $("plan-copy").hidden = !shown().length;
  $("copy-fallback").hidden = true;
}

$("plan-go").onclick = () => {
  const animate = [];
  for (const c of chosenCats()) {
    if (isLocked(c.id)) continue;
    redraw(c.id);
    animate.push(c.id);
  }
  changed();
  renderPlan(animate);
};

$("filter-toggle").onclick = () => {
  const open = $("filter-panel").hidden;
  $("filter-panel").hidden = !open;
  $("filter-toggle").setAttribute("aria-expanded", String(open));
};

const planText = () => shown().map(([c, i]) => `${c.name}: ${i.text}`).join("\n");

$("plan-copy").onclick = async () => {
  const text = "Our day ❤️\n" + planText();
  try { await navigator.clipboard.writeText(text); toast("Copied. Paste it into a text."); }
  catch {
    const box = $("copy-fallback");
    box.hidden = false;
    box.value = text;
    box.select();
  }
};

$("done").onclick = () => { openEntry(planText()); };

/* ---------- countdown ---------- */
const isDay = s => typeof s === "string" && /^\d{4}-\d{2}-\d{2}$/.test(s);
const asDate = s => { const [y, m, d] = s.split("-").map(Number); return new Date(y, m - 1, d); };
const todayString = () => { const n = new Date(); return `${n.getFullYear()}-${String(n.getMonth() + 1).padStart(2, "0")}-${String(n.getDate()).padStart(2, "0")}`; };
const niceDay = s => asDate(s).toLocaleDateString("en-US", { weekday: "short", month: "short", day: "numeric" });

function openDateForm() {
  const form = $("date-form");
  form.hidden = !form.hidden;
  $("date-input").min = todayString();
  $("date-input").value = isDay(S.next) && S.next >= todayString() ? S.next : todayString();
  $("date-clear").hidden = !isDay(S.next);
}

function renderCount() {
  const box = $("count");
  const lines = (title, sub) => el("div", { className: "grow" }, el("b", { textContent: title }), el("small", { textContent: sub }));
  if (!isDay(S.next)) {
    box.className = "row";
    box.replaceChildren(
      el("span", { className: "orb", html: svg(UI.calendar) }),
      lines("Next date", "Not set"),
      el("button", { type: "button", className: "small", textContent: "Pick a day", onclick: openDateForm }));
    return;
  }
  const days = Math.round((asDate(S.next) - asDate(todayString())) / 864e5);
  const change = el("button", { type: "button", className: "pill", textContent: "Change", onclick: openDateForm });
  box.className = "count";
  if (days > 0) box.replaceChildren(el("strong", { textContent: days }), lines(days === 1 ? "day to go" : "days to go", niceDay(S.next)), change);
  else if (days === 0) box.replaceChildren(lines("Date day is here!", niceDay(S.next)), change);
  else box.replaceChildren(lines("How was it?", niceDay(S.next)),
    el("button", { type: "button", className: "pill", textContent: "Journal it", onclick: () => openEntry("", S.next) }), change);
}

async function setNext(day) {
  if (!ready) { toast("Still connecting. Try again in a moment."); return; }
  S.next = day;
  local.set("a2-next", day);
  renderCount();
  $("date-form").hidden = true;
  await save(() => day ? db.doc("state/next").set({ date: day }) : db.doc("state/next").delete());
}
$("date-form").onsubmit = event => { event.preventDefault(); if (isDay($("date-input").value)) setNext($("date-input").value); };
$("date-clear").onclick = () => setNext(null);
document.addEventListener("visibilitychange", () => { if (!document.hidden) renderCount(); });

/* ---------- quick pick ---------- */
function pick(catId) {
  const previous = S.quick && S.quick.cat === catId ? S.quick.idea : null;
  S.quick = { cat: catId, idea: draw(catId, previous) };
  local.set("a2-quick", S.quick);
  renderQuick(true);
  $("main").scrollTo({ top: 0, behavior: calm ? "auto" : "smooth" });
}

function renderQuick(animate) {
  const current = S.quick && S.cats.find(c => c.id === S.quick.cat);
  if (current) {
    const big = planCard(current, { hero: true, ideaId: S.quick.idea, onSwap: () => pick(current.id) });
    $("quick-result").replaceChildren(big);
    if (animate) spin(big, current.id, 200);
  } else {
    $("quick-result").replaceChildren(el("p", { className: "hint", textContent: "Tap a category and we'll choose for you" }));
  }
  const filtered = S.costs.length < COSTS.length || S.times.length < TIMES.length || S.places.length < PLACES.length;
  $("quick-filters").hidden = !filtered;
  $("quick-filters").textContent = `Filters on: ${filterSummary(false)}`;
  $("quick-grid").replaceChildren(...S.cats.map(c => {
    const n = poolFor(c.id).length;
    const tile = el("button", { type: "button", className: "tile", "aria-pressed": String(current === c), "aria-label": `${c.name}, ${n} ideas`, onclick: () => pick(c.id) });
    tile.innerHTML = "<b></b>" + icon(c.id) + "<span></span>";
    tile.querySelector("b").textContent = n;
    tile.querySelector("span").textContent = c.name;
    return tile;
  }));
}

/* ---------- date journal ---------- */
let rating = 0, photo = null;

function renderHearts() {
  $("j-hearts").replaceChildren(...[1, 2, 3, 4, 5].map(n => el("button", {
    type: "button", "aria-label": `${n} out of 5`, "aria-pressed": String(n <= rating),
    html: svg(HEART, 30, n <= rating ? "currentColor" : "none"),
    onclick: () => { rating = rating === n ? 0 : n; renderHearts(); }
  })));
}

function setPhoto(file) {
  if ($("j-preview").src) URL.revokeObjectURL($("j-preview").src);
  photo = file;
  $("j-preview").hidden = !file;
  if (file) $("j-preview").src = URL.createObjectURL(file);
  else { $("j-preview").removeAttribute("src"); $("j-photo").value = ""; }
  $("j-photo-label").textContent = file ? "Change photo" : "Add a photo";
}

function openEntry(text = "", day = todayString()) {
  show("journal");
  $("j-form").hidden = false;
  $("j-new").hidden = true;
  $("j-date").value = day;
  $("j-text").value = text;
  rating = 0;
  setPhoto(null);
  renderHearts();
}

function closeEntry() {
  $("j-form").hidden = true;
  $("j-new").hidden = false;
  setPhoto(null);
}

// Phone photos are large, so save a smaller copy
async function shrink(file) {
  const url = URL.createObjectURL(file);
  try {
    const img = new Image();
    img.src = url;
    await img.decode();
    const scale = Math.min(1, 1400 / Math.max(img.naturalWidth, img.naturalHeight));
    const canvas = el("canvas", { width: Math.round(img.naturalWidth * scale), height: Math.round(img.naturalHeight * scale) });
    canvas.getContext("2d").drawImage(img, 0, 0, canvas.width, canvas.height);
    return await new Promise((done, fail) => canvas.toBlob(b => b ? done(b) : fail(new Error("photo")), "image/jpeg", 0.85));
  } finally { URL.revokeObjectURL(url); }
}

$("j-new").onclick = () => openEntry();
$("j-cancel").onclick = closeEntry;
$("j-photo").onchange = () => setPhoto($("j-photo").files[0] || null);

$("j-form").onsubmit = async event => {
  event.preventDefault();
  const date = $("j-date").value;
  const text = $("j-text").value.trim().slice(0, 2000);
  if (!isDay(date)) return toast("Pick the date first");
  if (!text && !photo) return toast("Write a few words or add a photo");
  if (!ready) return toast("Still connecting. Try again in a moment.");
  const button = $("j-save");
  button.disabled = true;
  button.textContent = "Saving…";
  let photoId = null;
  if (photo && assets) {
    try { photoId = (await assets.upload(await shrink(photo), { type: "image/jpeg" })).id; }
    catch (e) {
      toast(e && e.code === "quota_or_state" ? "Photo storage is full." : "That photo didn't upload. Try another one.");
      button.disabled = false; button.textContent = "Save";
      return;
    }
  }
  const ok = await save(() => db.collection("journal").add({ date, text, rating, photo: photoId, at: Date.now() }));
  button.disabled = false;
  button.textContent = "Save";
  if (ok) {
    closeEntry();
    toast("Saved to your journal");
    if (date === S.next && date <= todayString()) setNext(null);
  }
};

function entryCard(entry) {
  const body = el("div", { className: "entry-body" });
  const hearts = el("span", { className: "entry-hearts", "aria-label": `${entry.rating || 0} out of 5` });
  hearts.innerHTML = svg(HEART, 18, "currentColor").repeat(Math.max(0, Math.min(5, Math.trunc(Number(entry.rating) || 0))));
  body.append(el("div", { className: "entry-top" }, el("b", { textContent: isDay(entry.date) ? niceDay(entry.date) + ", " + entry.date.slice(0, 4) : "" }), hearts));
  body.append(el("p", { textContent: entry.text || "" }));
  const remove = el("button", { type: "button", className: "quiet", textContent: "Remove" });
  remove.onclick = async () => {
    if (!remove.dataset.armed) {
      remove.dataset.armed = "1";
      remove.textContent = "Tap again to remove this date";
      setTimeout(() => { delete remove.dataset.armed; remove.textContent = "Remove"; }, 3500);
      return;
    }
    const ok = await save(() => db.collection("journal").doc(entry.id).delete());
    if (ok && entry.photo && assets) assets.delete(entry.photo).catch(() => {});
  };
  body.append(remove);
  const card = el("article", { className: "entry" });
  if (typeof entry.photo === "string" && /^[\w-]+$/.test(entry.photo)) {
    const img = el("img", { alt: "Photo from this date" });
    img.onerror = () => img.remove();
    card.append(img);
    if (window.dateApp) window.dateApp.photoURL(entry.photo).then(url => url ? img.src = url : img.remove()).catch(() => img.remove());
    else img.src = "/_blob/" + entry.photo;
  }
  card.append(body);
  return card;
}

function renderJournal() {
  const sorted = [...S.journal].sort((a, b) => String(b.date).localeCompare(String(a.date)) || (b.at || 0) - (a.at || 0));
  $("j-list").replaceChildren(...sorted.map(entryCard));
  $("j-empty").hidden = sorted.length > 0;
}

/* ---------- questions ---------- */
let asked = local.get("a2-asked", []);
let asking = local.get("a2-asking", null);

function nextQuestion() {
  const all = ideasIn("question");
  if (!all.length) return;
  asked = asked.filter(id => all.some(q => q.id === id));
  let pool = all.filter(q => !asked.includes(q.id));
  if (!pool.length) { asked = []; pool = all.length > 1 ? all.filter(q => q.id !== asking) : all; }
  asking = pool[Math.floor(Math.random() * pool.length)].id;
  asked.push(asking);
  local.set("a2-asked", asked);
  local.set("a2-asking", asking);
  renderQuestions();
  const card = $("q-card");
  card.classList.remove("landed");
  void card.offsetWidth;
  card.classList.add("landed");
}

function renderQuestions() {
  const all = ideasIn("question");
  const current = all.find(q => q.id === asking);
  $("q-text").textContent = current ? current.text : all.length ? "Tap the button for your first question" : "No questions yet. Add some of your own.";
  const left = all.filter(q => !asked.includes(q.id)).length;
  $("q-count").textContent = !all.length ? "" : left ? `${left} still to ask` : "You've asked them all";
  $("q-next").disabled = !all.length;
  $("q-next").textContent = current ? "Next question" : "Ask a question";
}
$("q-next").onclick = nextQuestion;
$("q-add").onclick = () => { S.ideaCat = "question"; editing = null; renderIdeas(); show("ideas"); };

/* ---------- coin flip ---------- */
let spun = 0, flipping = false;
function flipCoin() {
  if (flipping) return;
  flipping = true;
  const quinn = Math.random() < 0.5;
  spun = Math.ceil(spun / 360) * 360 + 1800 + (quinn ? 0 : 180);
  $("coin-result").textContent = "";
  $("coin").style.transform = `rotateX(${spun}deg)`;
  $("toss").classList.remove("up");
  void $("toss").offsetWidth;
  $("toss").classList.add("up");
  setTimeout(() => { flipping = false; $("coin-result").textContent = quinn ? "Quinn!" : "Lucca!"; }, calm ? 0 : 1800);
}
$("coin-open").onclick = () => { $("coin-sheet").hidden = false; $("coin-result").textContent = ""; $("coin-flip").focus(); };
$("coin-close").onclick = () => { $("coin-sheet").hidden = true; };
$("coin-flip").onclick = $("toss").onclick = flipCoin;

/* ---------- settings ---------- */
function renderSettings() {
  $("mode-chips").replaceChildren(...[["light", "Light"], ["dark", "Dark"], ["auto", "Match phone"]].map(([mode, label]) =>
    el("button", { type: "button", className: "chip", textContent: label, "aria-pressed": String(look.mode === mode), onclick: () => setLook({ mode }) })));
  $("theme-list").replaceChildren(...Object.entries(THEMES).map(([theme, { name, grad }]) => {
    const [a, b, c, d] = grad.split(" ");
    return el("button", { type: "button", className: "swatch", "aria-pressed": String(look.theme === theme), onclick: () => setLook({ theme }) },
      el("span", { style: `background:linear-gradient(165deg,${a},${b} 30%,${c} 68%,${d})` }), el("b", { textContent: name }));
  }));
}
function setLook(change) {
  Object.assign(look, change);
  try { localStorage.setItem("dp-look", JSON.stringify(look)); } catch {}
  applyLook();
  renderSettings();
}
$("settings-open").onclick = () => show("settings");
$("settings-back").onclick = () => show("plan");

/* ---------- backup (phone-only version) ---------- */
if (window.dateApp) {
  $("backup").hidden = false;
  let chosen = null;
  $("b-save").onclick = async () => {
    try {
      const file = new File([await window.dateApp.backup()], "date-planner-backup.json", { type: "application/json" });
      try {
        if (navigator.canShare && navigator.canShare({ files: [file] })) { await navigator.share({ files: [file] }); return; }
      } catch (e) { if (e.name === "AbortError") return; }
      $("b-link").href = URL.createObjectURL(file);
      $("b-link").hidden = false;
    } catch { toast("Couldn't make the backup. Try again."); }
  };
  $("b-file").onchange = () => { chosen = $("b-file").files[0] || null; $("b-restore").hidden = !chosen; };
  $("b-restore").onclick = async () => {
    try { await window.dateApp.restore(await chosen.text()); location.reload(); }
    catch { toast("That file isn't a date planner backup."); }
  };
}

/* ---------- editing the lists ---------- */
function tagPicker(tags) {
  const box = el("div", { className: "tags" });
  const paint = () => box.replaceChildren(...[["cost", "Budget", COSTS], ["time", "Time", TIMES], ["place", "Where", PLACES]].map(([key, title, list]) =>
    el("div", { role: "group", "aria-label": title }, el("span", { className: "label", textContent: title }), ...list.map(([value, label]) => {
      const on = tags[key] === value;
      return el("button", { type: "button", className: "chip mini", textContent: label, "aria-pressed": String(on), onclick: () => { tags[key] = on ? null : value; paint(); } });
    }))));
  paint();
  return box;
}
const tagText = i => [[COSTS, i.cost], [TIMES, i.time], [PLACES, i.place]].map(([list, v]) => (list.find(x => x[0] === v) || [])[1]).filter(Boolean).join(", ");

function ideaRow(idea) {
  if (editing === idea.id) {
    const tags = { cost: idea.cost || null, time: idea.time || null, place: idea.place || null };
    const input = el("input", { className: "field", id: "edit-input", value: idea.text, maxLength: 140, "aria-label": "Idea" });
    const done = () => { editing = null; renderIdeas(); };
    const form = el("form", {}, input);
    if (!special(idea.cat)) form.append(tagPicker(tags));
    form.append(el("div", { className: "formrow" },
      el("button", { className: "small", textContent: "Save" }),
      el("button", { type: "button", className: "small", textContent: "Cancel", onclick: done })));
    form.onsubmit = event => {
      event.preventDefault();
      const text = input.value.trim();
      done();
      if (text) save(() => db.collection("ideas").doc(idea.id).update({ text, ...tags }));
    };
    return el("li", {}, form);
  }
  const words = el("button", { type: "button", className: "idea-text", textContent: idea.text });
  if (tagText(idea)) words.append(el("small", { textContent: tagText(idea) }));
  words.onclick = () => { editing = idea.id; renderIdeas(); $("edit-input").focus(); };
  const del = el("button", { type: "button", className: "del", textContent: "✕", "aria-label": `Remove ${idea.text}` });
  del.onclick = () => {
    if (del.dataset.armed) { save(() => db.collection("ideas").doc(idea.id).delete()); return; }
    del.dataset.armed = "1";
    del.textContent = "Remove?";
    setTimeout(() => { delete del.dataset.armed; del.textContent = "✕"; }, 3000);
  };
  return el("li", {}, words, del);
}

function disarmCat() { armedCat = null; $("del-cat").textContent = "Delete this category"; }

function renderIdeas() {
  const all = [...S.cats, { ...QUEST, name: "Side quests" }, QUESTION];
  if (!all.some(c => c.id === S.ideaCat)) S.ideaCat = S.cats.length ? S.cats[0].id : null;
  const chips = all.map(c => el("button", { type: "button", className: "chip", textContent: c.name, "aria-pressed": String(c.id === S.ideaCat),
    onclick: () => { S.ideaCat = c.id; editing = null; disarmCat(); renderIdeas(); } }));
  const more = el("button", { type: "button", className: "chip", textContent: "+ New", onclick: () => {
    $("newcat").hidden = !$("newcat").hidden;
    if (!$("newcat").hidden) $("newcat-name").focus();
  } });
  $("idea-chips").replaceChildren(...chips, more);

  const current = all.find(c => c.id === S.ideaCat) || all[all.length - 1];
  const plain = special(current.id);
  $("cat-panel").hidden = false;
  $("add-btn").disabled = !ready;
  $("add-tags").hidden = $("cat-tools").hidden = plain;
  $("add-text").placeholder = current.id === "question" ? "Type a new question (one per line)" : "Type a new idea (one per line)";
  if (renameFor !== current.id) { $("rename-name").value = current.name; renameFor = current.id; }
  if (editing && $("edit-input")) return;   // don't redraw under someone's fingers
  $("idea-list").replaceChildren(...ideasIn(current.id).sort((a, b) => (b.at || 0) - (a.at || 0)).map(ideaRow));
}

$("add").onsubmit = async event => {
  event.preventDefault();
  const box = $("add-text");
  const typed = box.value;
  const cat = S.ideaCat;
  const tags = special(cat) ? {} : { ...addTags };
  const lines = typed.split("\n").map(t => t.trim().slice(0, 140)).filter(Boolean);
  if (!lines.length || !ready) return;
  box.value = "";
  const ok = await save(async () => {
    for (let i = 0; i < lines.length; i++) await db.collection("ideas").add({ cat, text: lines[i], ...tags, at: Date.now() + i });
  });
  if (ok) toast(lines.length === 1 ? "Added" : `Added ${lines.length} ${cat === "question" ? "questions" : "ideas"}`);
  else if (!box.value) box.value = typed;
};

$("newcat").onsubmit = async event => {
  event.preventDefault();
  const name = $("newcat-name").value.trim();
  if (!name || !ready) return;
  const ref = db.collection("cats").doc();
  const order = Math.max(0, ...S.cats.map(c => Number(c.order) || 0)) + 10;
  const color = S.cats.length % 6;
  S.ideaCat = ref.id;
  $("newcat-name").value = "";
  $("newcat").hidden = true;
  await save(() => ref.set({ name, order, color }));
};

$("rename").onsubmit = event => {
  event.preventDefault();
  const name = $("rename-name").value.trim();
  const cat = S.ideaCat;
  if (name && !special(cat)) save(() => db.collection("cats").doc(cat).update({ name })).then(ok => { if (ok) toast("Renamed"); });
};

$("del-cat").onclick = async () => {
  const cat = S.ideaCat;
  if (special(cat)) return;
  if (armedCat !== cat) {
    armedCat = cat;
    $("del-cat").textContent = "Tap again to delete it and all its ideas";
    setTimeout(disarmCat, 4000);
    return;
  }
  disarmCat();
  const ids = ideasIn(cat).map(i => i.id);
  await save(async () => {
    for (const id of ids) await db.collection("ideas").doc(id).delete();
    await db.collection("cats").doc(cat).delete();
  });
};

/* ---------- tabs and startup ---------- */
function show(tab) {
  S.tab = tab;
  for (const name of ["plan", "quick", "questions", "journal", "ideas", "settings"]) $("view-" + name).hidden = name !== tab;
  document.querySelectorAll("nav button").forEach(b => b.setAttribute("aria-current", b.dataset.tab === tab ? "page" : "false"));
  $("main").scrollTop = 0;
}
document.querySelectorAll("nav button").forEach(b => b.onclick = () => show(b.dataset.tab));
document.querySelectorAll("[data-icon]").forEach(n => n.innerHTML = svg(UI[n.dataset.icon]));

function renderAll() { renderCount(); renderPlan(); renderQuick(false); renderQuestions(); renderIdeas(); renderJournal(); renderSettings(); }

async function connect() {
  const status = text => $("status").textContent = text;
  const slow = setTimeout(() => status("Can't reach your ideas yet. Check your connection."), 10000);
  const lost = () => { clearTimeout(slow); status("Lost the connection. Close the app and open it again."); };
  db = window.claude && window.claude.use ? await window.claude.use("db") : null;
  if (!db) {
    clearTimeout(slow);
    offline = true;
    status("Sign in to Claude to load and save your ideas.");
    renderAll();
    return;
  }
  window.claude.use("assets").then(a => { assets = a; $("j-photo-btn").hidden = !a; });

  const loaded = {};
  const check = () => {
    if (ready || !(loaded.cats && loaded.ideas && loaded.today)) return;
    ready = true;
    clearTimeout(slow);
    status("");
    renderAll();
    flush();
  };
  for (const name of ["cats", "ideas"]) {
    db.collection(name).onSnapshot(snap => {
      if (snap.empty && snap.metadata.fromCache) return;
      S[name] = snap.docs.map(d => ({ ...d.data(), id: d.id }));
      S.cats.sort((a, b) => (a.order || 0) - (b.order || 0));
      local.set("a2-cache", { cats: S.cats, ideas: S.ideas });
      if (!snap.metadata.fromCache) loaded[name] = true;
      check();
      renderAll();
    }, lost);
  }
  db.doc("state/today").onSnapshot(snap => {
    if (!snap.exists && snap.metadata.fromCache) return;
    if (snap.exists && !dirty && !writing) {
      const incoming = cleanDay(snap.data());
      if (stable(incoming) !== stable(S.today)) {
        S.today = incoming;
        local.set("a2-state", S.today);
        renderPlan();
      }
    }
    if (!snap.metadata.fromCache) loaded.today = true;
    check();
  }, lost);
  db.doc("state/next").onSnapshot(snap => {
    if (!snap.exists && snap.metadata.fromCache) return;
    S.next = snap.exists ? snap.data().date : null;
    local.set("a2-next", S.next);
    renderCount();
  }, lost);
  db.collection("journal").onSnapshot(snap => {
    S.journal = snap.docs.map(d => ({ ...d.data(), id: d.id }));
    renderJournal();
  }, lost);
}

const hot = window.claude && window.claude.hot;
if (hot && hot.snapshot) hot.snapshot(() => ({
  tab: S.tab, ideaCat: S.ideaCat, draft: $("add-text").value, newName: $("newcat-name").value,
  entry: $("j-form").hidden ? null : { date: $("j-date").value, text: $("j-text").value, rating }
}));
function start(saved = {}) {
  S.ideaCat = saved.ideaCat || null;
  $("add-text").value = saved.draft || "";
  $("newcat-name").value = saved.newName || "";
  $("add-tags").replaceChildren(tagPicker(addTags));
  renderAll();
  show(saved.tab || "plan");
  if (saved.entry) {
    openEntry(saved.entry.text, saved.entry.date);
    rating = saved.entry.rating || 0;
    renderHearts();
    show(saved.tab || "journal");
  }
  connect();
}
if (hot && hot.ready) hot.ready(start); else start((hot && hot.data) || {});
</script>
</body>
</html>
