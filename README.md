<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>SEO Quest — The Search Strategist Roadmap</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Mono:ital,wght@0,400;0,500;1,400&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --bg: #080810;
  --surface: #10101a;
  --surface2: #181826;
  --border: #252538;
  --accent: #d4ff3e;
  --accent2: #3effd4;
  --accent3: #ff5c3e;
  --text: #eeeef5;
  --muted: #5a5a7a;
  --correct: #3effaa;
  --wrong: #ff4455;
  --r: 12px;
}
html { font-size: 16px; scroll-behavior: smooth; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: 'DM Mono', monospace;
  min-height: 100vh;
  overflow-x: hidden;
}
body::after {
  content:'';
  position:fixed;inset:0;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events:none;z-index:9999;
}
.grid-bg {
  position:fixed;inset:0;
  background-image:
    linear-gradient(rgba(212,255,62,.025) 1px,transparent 1px),
    linear-gradient(90deg,rgba(212,255,62,.025) 1px,transparent 1px);
  background-size:52px 52px;
  pointer-events:none;z-index:0;
}

@keyframes fadeUp { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:translateY(0)} }
@keyframes fadeIn { from{opacity:0} to{opacity:1} }
@keyframes pop { 0%{transform:scale(1)} 50%{transform:scale(1.12)} 100%{transform:scale(1)} }
@keyframes shake { 0%,100%{transform:translateX(0)} 20%,60%{transform:translateX(-8px)} 40%,80%{transform:translateX(8px)} }
@keyframes slideIn { from{opacity:0;transform:translateX(40px)} to{opacity:1;transform:translateX(0)} }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.5} }
@keyframes orbit {
  0%   { transform: rotate(0deg)   translateX(110px) rotate(0deg); }
  100% { transform: rotate(360deg) translateX(110px) rotate(-360deg); }
}
@keyframes countUp { from{transform:scale(.7);opacity:0} to{transform:scale(1);opacity:1} }
@keyframes confettiFall {
  0%   { transform: translateY(-20px) rotate(0deg);   opacity: 1; }
  100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
}

.screen { display:none; position:relative; z-index:1; }
.screen.active { display:flex; }

/* ── SPLASH ── */
#splash {
  flex-direction:column;
  align-items:center;
  justify-content:center;
  min-height:100vh;
  padding:2rem;
  text-align:center;
}
.splash-badge {
  display:inline-flex; align-items:center; gap:.5rem;
  background:var(--surface2);
  border:1px solid var(--border);
  border-radius:99px;
  padding:.4rem 1rem;
  font-size:.65rem;
  letter-spacing:.2em;
  text-transform:uppercase;
  color:var(--accent);
  margin-bottom:2rem;
  animation:fadeUp .5s ease both;
}
.badge-dot { width:6px;height:6px;border-radius:50%;background:var(--accent);animation:pulse 1.5s infinite; }
.splash-title {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(4.5rem,15vw,10rem);
  line-height:.88;
  letter-spacing:.02em;
  animation:fadeUp .6s .1s ease both;
}
.splash-title .t-white { color:var(--text); }
.splash-title .t-accent { color:var(--accent); display:block; }
.splash-sub {
  font-family:'Instrument Serif',serif;
  font-style:italic;
  font-size:clamp(1rem,2.5vw,1.3rem);
  color:var(--muted);
  margin-top:1.2rem;
  max-width:480px;
  line-height:1.6;
  animation:fadeUp .6s .2s ease both;
}
.splash-pills {
  display:flex;flex-wrap:wrap;gap:.75rem;
  justify-content:center;
  margin-top:2rem;
  animation:fadeUp .6s .3s ease both;
}
.pill {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:99px;
  padding:.45rem 1rem;
  font-size:.7rem;
  letter-spacing:.08em;
  color:var(--muted);
}
.pill strong { color:var(--text); }
.btn-start {
  margin-top:2.5rem;
  padding:1rem 3rem;
  background:var(--accent);
  color:var(--bg);
  font-family:'Bebas Neue',sans-serif;
  font-size:1.4rem;
  letter-spacing:.15em;
  border:none;
  border-radius:var(--r);
  cursor:pointer;
  transition:transform .15s,box-shadow .15s;
  animation:fadeUp .6s .4s ease both;
}
.btn-start:hover { transform:translateY(-3px);box-shadow:0 12px 36px rgba(212,255,62,.35); }
.btn-start:active { transform:translateY(1px); }
.orbit-wrap {
  position:relative;
  width:260px;height:260px;
  margin:2.5rem auto 0;
  animation:fadeIn .8s .5s ease both;
}
.orbit-center {
  position:absolute;
  top:50%;left:50%;
  transform:translate(-50%,-50%);
  width:80px;height:80px;
  border-radius:50%;
  background:var(--surface2);
  border:2px solid var(--border);
  display:flex;align-items:center;justify-content:center;
  font-family:'Bebas Neue',sans-serif;
  font-size:1rem;
  letter-spacing:.1em;
  color:var(--accent);
  text-align:center;
  line-height:1.2;
}
.orbit-item {
  position:absolute;
  top:50%;left:50%;
  width:36px;height:36px;
  margin:-18px 0 0 -18px;
  border-radius:50%;
  background:var(--surface2);
  border:1px solid var(--border);
  display:flex;align-items:center;justify-content:center;
  font-size:.75rem;
  animation:orbit linear infinite;
}
.orbit-item:nth-child(2) { animation-duration:8s;  animation-delay:0s; }
.orbit-item:nth-child(3) { animation-duration:11s; animation-delay:-2s; }
.orbit-item:nth-child(4) { animation-duration:9s;  animation-delay:-4s; }
.orbit-item:nth-child(5) { animation-duration:13s; animation-delay:-6s; }

/* ── MAP ── */
#map {
  flex-direction:column;
  align-items:center;
  padding:2rem 1.5rem 4rem;
  min-height:100vh;
}
.map-top {
  width:100%;max-width:1000px;
  display:flex;
  align-items:flex-start;
  justify-content:space-between;
  gap:1rem;
  flex-wrap:wrap;
  margin-bottom:2rem;
}
.map-head h2 {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(2rem,5vw,3rem);
  letter-spacing:.05em;
}
.map-head p { font-size:.72rem;color:var(--muted);margin-top:.3rem;letter-spacing:.05em; }
.hud { display:flex;flex-direction:column;align-items:flex-end;gap:.4rem; }
.hud-score { font-family:'Bebas Neue',sans-serif;font-size:1.8rem;letter-spacing:.05em;color:var(--accent); }
.hud-score span { font-size:.9rem;color:var(--muted); }
.xp-bar-wrap {
  width:180px;
  background:var(--surface2);
  border:1px solid var(--border);
  border-radius:99px;
  height:6px;overflow:hidden;
}
.xp-bar-fill {
  height:100%;
  background:linear-gradient(90deg,var(--accent),var(--accent2));
  border-radius:99px;
  transition:width .7s cubic-bezier(.34,1.56,.64,1);
}
.xp-label { font-size:.62rem;color:var(--muted);letter-spacing:.08em; }
.modules-grid {
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(290px,1fr));
  gap:1rem;
  width:100%;max-width:1000px;
}
.module-card {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--r);
  padding:1.5rem;
  cursor:pointer;
  transition:transform .2s,border-color .2s,box-shadow .2s;
  position:relative;overflow:hidden;
}
.module-card::before {
  content:'';position:absolute;inset:0;
  background:linear-gradient(135deg,transparent 60%,rgba(212,255,62,.04));
  pointer-events:none;
}
.module-card:hover { transform:translateY(-4px);border-color:rgba(212,255,62,.35);box-shadow:0 12px 32px rgba(0,0,0,.4); }
.module-card.locked { opacity:.45;cursor:not-allowed; }
.module-card.locked:hover { transform:none;border-color:var(--border);box-shadow:none; }
.module-card.completed { border-color:rgba(62,255,170,.3); }
.module-card.completed::after {
  content:'✓';position:absolute;top:.8rem;right:.8rem;
  width:22px;height:22px;border-radius:50%;
  background:var(--correct);color:var(--bg);
  font-size:.7rem;display:flex;align-items:center;justify-content:center;font-weight:700;
}
.card-num { font-size:.62rem;letter-spacing:.15em;color:var(--muted);text-transform:uppercase;margin-bottom:.5rem; }
.card-title { font-family:'Bebas Neue',sans-serif;font-size:1.35rem;letter-spacing:.04em;line-height:1.1;margin-bottom:.5rem; }
.card-sub { font-size:.68rem;color:var(--muted);line-height:1.6;letter-spacing:.03em; }
.card-footer { display:flex;align-items:center;justify-content:space-between;margin-top:1.2rem;padding-top:1rem;border-top:1px solid var(--border); }
.card-qs { font-size:.65rem;color:var(--muted);letter-spacing:.08em; }
.card-stars { display:flex;gap:2px; }
.star { font-size:.8rem; }
.star.earned { color:var(--accent); }
.star.empty { color:var(--border); }
.card-progress-bar { margin-top:.8rem;background:var(--surface2);border-radius:99px;height:3px;overflow:hidden; }
.card-progress-fill { height:100%;background:var(--accent);border-radius:99px;transition:width .5s ease; }

/* ── QUIZ ── */
#quiz {
  flex-direction:column;
  align-items:center;
  padding:2rem 1.5rem 4rem;
  min-height:100vh;
}
.quiz-header {
  width:100%;max-width:720px;
  display:flex;align-items:center;gap:1rem;
  margin-bottom:2rem;
}
.btn-back {
  background:var(--surface);border:1px solid var(--border);border-radius:8px;
  padding:.5rem .8rem;color:var(--muted);font-family:'DM Mono',monospace;
  font-size:.75rem;cursor:pointer;transition:color .15s,border-color .15s;flex-shrink:0;
}
.btn-back:hover { color:var(--text);border-color:var(--text); }
.quiz-meta { flex:1; }
.quiz-module-name { font-size:.65rem;letter-spacing:.15em;text-transform:uppercase;color:var(--accent); }
.quiz-progress-text { font-size:.72rem;color:var(--muted);margin-top:.15rem; }
.quiz-score-live { font-family:'Bebas Neue',sans-serif;font-size:1.6rem;color:var(--accent);letter-spacing:.05em;flex-shrink:0; }
.quiz-progress-bar { width:100%;max-width:720px;background:var(--surface2);border-radius:99px;height:4px;margin-bottom:2rem;overflow:hidden; }
.quiz-progress-fill { height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:99px;transition:width .4s ease; }
.question-card {
  width:100%;max-width:720px;
  background:var(--surface);border:1px solid var(--border);border-radius:16px;
  padding:2rem;animation:slideIn .35s ease both;position:relative;
}
.q-type-badge {
  display:inline-flex;align-items:center;gap:.4rem;
  font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);
  margin-bottom:1rem;padding:.3rem .7rem;background:var(--surface2);border-radius:99px;border:1px solid var(--border);
}
.question-text {
  font-family:'Instrument Serif',serif;
  font-size:clamp(1.15rem,3vw,1.5rem);
  line-height:1.45;margin-bottom:1.8rem;color:var(--text);
}
.options-grid { display:grid;grid-template-columns:1fr 1fr;gap:.75rem; }
@media(max-width:500px){ .options-grid { grid-template-columns:1fr; } }
.option-btn {
  background:var(--surface2);border:2px solid var(--border);border-radius:10px;
  padding:1rem 1.1rem;text-align:left;color:var(--text);
  font-family:'DM Mono',monospace;font-size:.78rem;line-height:1.5;
  cursor:pointer;transition:border-color .15s,background .15s,transform .15s;
  position:relative;overflow:hidden;
}
.option-btn::before {
  content:attr(data-letter);
  display:inline-flex;align-items:center;justify-content:center;
  width:22px;height:22px;border-radius:5px;background:var(--border);
  font-size:.65rem;letter-spacing:.05em;margin-right:.6rem;font-weight:500;
  flex-shrink:0;vertical-align:middle;transition:background .15s;
}
.option-btn:hover:not(:disabled) { border-color:rgba(212,255,62,.5);transform:translateY(-2px); }
.option-btn:hover:not(:disabled)::before { background:rgba(212,255,62,.2); }
.option-btn:disabled { cursor:default; }
.option-btn.correct { border-color:var(--correct);background:rgba(62,255,170,.08);animation:pop .3s ease; }
.option-btn.correct::before { background:var(--correct);color:var(--bg); }
.option-btn.wrong { border-color:var(--wrong);background:rgba(255,68,85,.08);animation:shake .3s ease; }
.option-btn.wrong::before { background:var(--wrong);color:var(--bg); }
.tf-row { display:flex;gap:1rem; }
.tf-btn {
  flex:1;padding:1.2rem;border-radius:10px;border:2px solid var(--border);
  background:var(--surface2);color:var(--text);font-family:'Bebas Neue',sans-serif;
  font-size:1.6rem;letter-spacing:.1em;cursor:pointer;
  transition:border-color .15s,background .15s,transform .15s;
}
.tf-btn:hover:not(:disabled) { transform:translateY(-2px); }
.tf-btn[data-val="true"]:hover:not(:disabled)  { border-color:var(--correct);background:rgba(62,255,170,.07); }
.tf-btn[data-val="false"]:hover:not(:disabled) { border-color:var(--wrong);background:rgba(255,68,85,.07); }
.tf-btn.correct { border-color:var(--correct);background:rgba(62,255,170,.08);animation:pop .3s; }
.tf-btn.wrong   { border-color:var(--wrong);background:rgba(255,68,85,.08);animation:shake .3s; }
.fill-wrap { display:flex;flex-direction:column;gap:.8rem; }
.fill-input {
  background:var(--surface2);border:2px solid var(--border);border-radius:10px;
  padding:1rem 1.2rem;color:var(--text);font-family:'DM Mono',monospace;
  font-size:.9rem;width:100%;outline:none;transition:border-color .15s;letter-spacing:.05em;
}
.fill-input:focus { border-color:rgba(212,255,62,.5); }
.fill-input.correct { border-color:var(--correct);background:rgba(62,255,170,.07); }
.fill-input.wrong   { border-color:var(--wrong);background:rgba(255,68,85,.07);animation:shake .3s; }
.btn-submit {
  align-self:flex-start;padding:.7rem 2rem;background:var(--accent);color:var(--bg);
  font-family:'Bebas Neue',sans-serif;font-size:1.1rem;letter-spacing:.12em;
  border:none;border-radius:8px;cursor:pointer;transition:transform .15s,box-shadow .15s;
}
.btn-submit:hover { transform:translateY(-2px);box-shadow:0 8px 24px rgba(212,255,62,.3); }
.btn-submit:disabled { opacity:.4;cursor:default;transform:none;box-shadow:none; }
.reveal-tap {
  margin-top:1.5rem;padding:1.2rem 1.5rem;
  background:var(--surface2);border:2px dashed var(--border);border-radius:10px;
  cursor:pointer;text-align:center;font-size:.75rem;letter-spacing:.1em;
  color:var(--muted);text-transform:uppercase;
  transition:border-color .15s,color .15s;user-select:none;
}
.reveal-tap:hover { border-color:var(--accent);color:var(--accent); }
.reveal-tap.revealed { border-style:solid;border-color:rgba(212,255,62,.3);cursor:default; }
.reveal-content { display:none;margin-top:.75rem;font-size:.8rem;color:var(--accent2);line-height:1.7;letter-spacing:.02em;text-align:left; }
.reveal-content.show { display:block;animation:fadeIn .3s ease; }
.reveal-label { font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-bottom:.3rem; }
.feedback-bar { margin-top:1.2rem;padding:1rem 1.2rem;border-radius:10px;font-size:.78rem;line-height:1.6;display:none;animation:fadeIn .25s ease; }
.feedback-bar.show { display:flex;align-items:flex-start;gap:.7rem; }
.feedback-bar.correct-fb { background:rgba(62,255,170,.08);border:1px solid rgba(62,255,170,.25);color:var(--correct); }
.feedback-bar.wrong-fb   { background:rgba(255,68,85,.08);border:1px solid rgba(255,68,85,.25);color:#ff8892; }
.fb-icon { font-size:1.1rem;flex-shrink:0;margin-top:.1rem; }
.btn-next {
  display:none;margin-top:1.2rem;width:100%;padding:.9rem;
  background:var(--surface2);border:1px solid var(--border);border-radius:10px;
  color:var(--text);font-family:'DM Mono',monospace;font-size:.78rem;
  letter-spacing:.1em;text-transform:uppercase;cursor:pointer;
  transition:border-color .15s,background .15s;
}
.btn-next:hover { border-color:var(--accent);background:rgba(212,255,62,.05); }
.btn-next.show { display:block;animation:fadeIn .3s ease; }
.xp-pop {
  position:fixed;font-family:'Bebas Neue',sans-serif;font-size:1.4rem;
  color:var(--accent);letter-spacing:.05em;pointer-events:none;z-index:10000;
  animation:fadeUp .7s ease forwards;text-shadow:0 0 12px rgba(212,255,62,.6);
}

/* ── RESULTS ── */
#results {
  flex-direction:column;align-items:center;justify-content:center;
  min-height:100vh;padding:3rem 1.5rem;text-align:center;
}
.results-eyebrow { font-size:.65rem;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);animation:fadeUp .5s ease both; }
.results-score { font-family:'Bebas Neue',sans-serif;font-size:clamp(5rem,18vw,10rem);line-height:.85;animation:countUp .6s .2s ease both; }
.results-score .big { color:var(--accent); }
.results-score .denom { font-size:40%;color:var(--muted); }
.results-label { font-family:'Instrument Serif',serif;font-style:italic;font-size:1.3rem;color:var(--muted);margin-top:.5rem;animation:fadeUp .5s .3s ease both; }
.results-badges { display:flex;flex-wrap:wrap;gap:.75rem;justify-content:center;margin-top:2rem;animation:fadeUp .5s .4s ease both; }
.badge-item { background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:.8rem 1.2rem;font-size:.72rem;letter-spacing:.06em;color:var(--muted); }
.badge-item .bi { font-size:1.1rem;display:block;margin-bottom:.3rem; }
.badge-item strong { color:var(--text);display:block;font-size:.8rem; }
.results-btns { display:flex;flex-wrap:wrap;gap:.75rem;justify-content:center;margin-top:2.5rem;animation:fadeUp .5s .5s ease both; }
.btn-retry,.btn-map { padding:.85rem 2rem;border-radius:10px;font-family:'Bebas Neue',sans-serif;font-size:1.1rem;letter-spacing:.12em;cursor:pointer;transition:transform .15s,box-shadow .15s;border:none; }
.btn-retry { background:var(--surface2);border:1px solid var(--border);color:var(--text); }
.btn-retry:hover { transform:translateY(-2px);border-color:var(--accent); }
.btn-map   { background:var(--accent);color:var(--bg); }
.btn-map:hover { transform:translateY(-2px);box-shadow:0 10px 28px rgba(212,255,62,.35); }
.review-list { width:100%;max-width:640px;margin-top:2rem;text-align:left;animation:fadeUp .5s .6s ease both; }
.review-list h3 { font-size:.65rem;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);margin-bottom:.75rem; }
.review-item { background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:.9rem 1.1rem;margin-bottom:.5rem;font-size:.75rem;line-height:1.5;display:flex;align-items:flex-start;gap:.7rem; }
.review-dot { width:8px;height:8px;border-radius:50%;flex-shrink:0;margin-top:.3rem; }
.review-dot.c { background:var(--correct); }
.review-dot.w { background:var(--wrong); }
.review-q { color:var(--muted);font-size:.7rem; }
.review-a { color:var(--text); }
.confetti-piece { position:fixed;width:8px;height:8px;border-radius:2px;pointer-events:none;z-index:10001;animation:confettiFall linear forwards; }
.streak-toast {
  position:fixed;bottom:2rem;left:50%;
  transform:translateX(-50%) translateY(80px);
  background:var(--surface2);border:1px solid var(--accent);border-radius:99px;
  padding:.6rem 1.4rem;font-family:'Bebas Neue',sans-serif;font-size:1rem;
  letter-spacing:.1em;color:var(--accent);z-index:10000;
  transition:transform .4s cubic-bezier(.34,1.56,.64,1);white-space:nowrap;
}
.streak-toast.show { transform:translateX(-50%) translateY(0); }
</style>
</head>
<body>
<div class="grid-bg"></div>

<!-- SPLASH -->
<div id="splash" class="screen active">
  <div class="splash-badge"><span class="badge-dot"></span> 8 Modules · 56 Questions</div>
  <h1 class="splash-title">
    <span class="t-white">SEO</span>
    <span class="t-accent">QUEST</span>
  </h1>
  <p class="splash-sub">Master organic search visibility through gamified challenges. Tap to reveal answers, earn XP, and climb from crawling to ranking.</p>
  <div class="splash-pills">
    <div class="pill"><strong>56</strong> Questions</div>
    <div class="pill"><strong>8</strong> Modules</div>
    <div class="pill"><strong>3</strong> Types</div>
    <div class="pill"><strong>∞</strong> Replays</div>
  </div>
  <button class="btn-start" onclick="showMap()">BEGIN QUEST →</button>
  <div class="orbit-wrap">
    <div class="orbit-center">SEARCH<br>ENGINE</div>
    <div class="orbit-item" style="color:var(--accent)">🔍</div>
    <div class="orbit-item" style="color:var(--accent2)">📊</div>
    <div class="orbit-item" style="color:var(--accent3)">🔗</div>
    <div class="orbit-item">📝</div>
  </div>
</div>

<!-- MAP -->
<div id="map" class="screen">
  <div class="map-top">
    <div class="map-head">
      <h2>MODULE MAP</h2>
      <p>Select a module to start. Complete in order to unlock all.</p>
    </div>
    <div class="hud">
      <div class="hud-score"><span>XP </span><span id="totalXP">0</span></div>
      <div class="xp-bar-wrap"><div class="xp-bar-fill" id="globalXpBar" style="width:0%"></div></div>
      <div class="xp-label" id="globalXpLabel">0 / 560 XP</div>
    </div>
  </div>
  <div class="modules-grid" id="modulesGrid"></div>
</div>

<!-- QUIZ -->
<div id="quiz" class="screen">
  <div class="quiz-header">
    <button class="btn-back" onclick="showMap()">← MAP</button>
    <div class="quiz-meta">
      <div class="quiz-module-name" id="quizModuleName"></div>
      <div class="quiz-progress-text" id="quizProgressText"></div>
    </div>
    <div class="quiz-score-live" id="quizScoreLive">0</div>
  </div>
  <div class="quiz-progress-bar"><div class="quiz-progress-fill" id="quizProgressFill" style="width:0%"></div></div>
  <div id="questionArea"></div>
</div>

<!-- RESULTS -->
<div id="results" class="screen">
  <div class="results-eyebrow" id="resultsEyebrow">MODULE COMPLETE</div>
  <div class="results-score">
    <span class="big" id="resultsBig">0</span><span class="denom" id="resultsDenom">/7</span>
  </div>
  <div class="results-label" id="resultsLabel"></div>
  <div class="results-badges" id="resultsBadges"></div>
  <div class="review-list" id="reviewList"></div>
  <div class="results-btns">
    <button class="btn-retry" onclick="retryModule()">↺ RETRY</button>
    <button class="btn-map" onclick="showMap()">MAP →</button>
  </div>
</div>

<div class="streak-toast" id="streakToast">🔥 STREAK!</div>

<script>
const MODULES = [
  {
    id:0, title:"The Philosophy of Search", sub:"How search engines think and rank content", icon:"🔍", color:"#d4ff3e",
    questions:[
      { type:"mc", q:"What does the 'C' stand for in Google's C-I-R process?", opts:["Categorize","Crawl","Cache","Classify"], answer:1, explain:"Google first Crawls (discovers) pages by following links across the web, then Indexes (stores) them, then Ranks (sorts) them." },
      { type:"tf", q:"SEO and SEM are exactly the same thing.", answer:false, explain:"SEO = organic/unpaid search. SEM = paid advertising (PPC) plus organic. SEO is a subset of SEM." },
      { type:"mc", q:"What does E-E-A-T stand for?", opts:["Engagement, Exposure, Authority, Trust","Experience, Expertise, Authoritativeness, Trustworthiness","Efficiency, Evaluation, Access, Traffic","Explore, Engage, Amplify, Track"], answer:1, explain:"E-E-A-T was expanded from E-A-T in 2022 to include 'Experience' — Google rewards first-hand knowledge." },
      { type:"fill", q:"Google uses over _____ ranking signals to determine search position.", answer:"200", explain:"Google's algorithm uses 200+ factors including relevance, authority, user experience, and more." },
      { type:"mc", q:"What was the OLD, penalized SEO technique of cramming keywords unnaturally into content called?", opts:["Keyword Harvesting","Keyword Stuffing","Keyword Mapping","Keyword Bridging"], answer:1, explain:"Keyword stuffing was a manipulative early technique. Google's algorithms now penalize it heavily." },
      { type:"tf", q:"Google Indexing means Google has ranked your page on page 1.", answer:false, explain:"Indexing just means Google has stored the page in its database. Ranking determines where it appears in results." },
      { type:"mc", q:"Which factor does Google use to judge the quality of an answer?", opts:["Domain age","E-E-A-T signals","Page word count","Number of images"], answer:1, explain:"E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness) is Google's core quality framework." }
    ]
  },
  {
    id:1, title:"Technical SEO", sub:"Building a structurally sound website", icon:"⚙️", color:"#3effd4",
    questions:[
      { type:"mc", q:"What is a 'Silo' structure in site architecture?", opts:["Hiding pages from Google","Organizing pages by topic clusters","Compressing images","Setting up SSL"], answer:1, explain:"A silo structure groups related content together, signaling topical authority to search engines." },
      { type:"tf", q:"HTTPS is a confirmed Google ranking factor.", answer:true, explain:"Google confirmed HTTPS as a ranking signal in 2014. Sites without SSL also show 'Not Secure' warnings in Chrome." },
      { type:"mc", q:"What does LCP measure in Core Web Vitals?", opts:["Link Click Performance","Largest Contentful Paint","Low Content Penalty","Lazy Content Processing"], answer:1, explain:"LCP measures how long the largest visible element takes to load. Google's target: under 2.5 seconds." },
      { type:"mc", q:"What does a robots.txt file do?", opts:["Detects bots and bans them","Tells crawlers which pages to skip","Speeds up your site","Compresses HTML"], answer:1, explain:"robots.txt gives crawlers instructions like 'Disallow: /admin/' to keep private pages out of the index." },
      { type:"fill", q:"Google primarily uses the _____ version of your website to crawl and index.", answer:"mobile", explain:"Since 2019 Google uses Mobile-First Indexing — the mobile version of your site is the primary version it evaluates." },
      { type:"tf", q:"CLS measures how fast a page's largest image loads.", answer:false, explain:"CLS (Cumulative Layout Shift) measures visual stability — how much the page layout jumps around as it loads. LCP measures load speed." },
      { type:"mc", q:"What is the purpose of an XML sitemap?", opts:["Style your pages","Tell Google which pages exist","Block hackers","Compress JavaScript"], answer:1, explain:"An XML sitemap is essentially a roadmap for Google, listing all important URLs so they get discovered and indexed." }
    ]
  },
  {
    id:2, title:"Keyword Research", sub:"Decoding user intent and search psychology", icon:"🎯", color:"#ff8c3e",
    questions:[
      { type:"mc", q:"Which keyword type describes 'buy Nike Air Max 90 size 10 online'?", opts:["Informational","Navigational","Transactional","Branded"], answer:2, explain:"Transactional intent = the user is ready to purchase. This is the most commercially valuable keyword type." },
      { type:"tf", q:"A higher search volume keyword is always the best one to target.", answer:false, explain:"High-volume keywords often have brutal competition. Long-tail keywords with lower volume are often easier to rank for and convert better." },
      { type:"mc", q:"What is a 'seed keyword'?", opts:["A very long keyword phrase","A broad topic pillar used to generate more keywords","A keyword you've already ranked for","A brand name keyword"], answer:1, explain:"Seed keywords are broad starting points. 'coffee' is a seed. From it, you branch out to 'best cold brew coffee recipe'." },
      { type:"mc", q:"What is a 'long-tail keyword'?", opts:["A keyword under 3 characters","A highly specific multi-word phrase with lower volume","A keyword used in footers","Any keyword with over 10,000 monthly searches"], answer:1, explain:"Long-tail keywords are specific phrases (3+ words). They have lower volume but higher intent and lower competition." },
      { type:"fill", q:"The two main metrics to balance when choosing a keyword are search _____ and keyword difficulty.", answer:"volume", explain:"Volume (how many people search it) vs. Difficulty (how hard it is to rank) is the core trade-off in keyword selection." },
      { type:"tf", q:"Navigational search intent means the user wants to find a specific website.", answer:true, explain:"Navigational queries: 'Facebook login', 'Ahrefs pricing', 'Gmail'. The user already knows where they want to go." },
      { type:"mc", q:"Why does Backlinko's guide recommend targeting long-tail keywords first?", opts:["They have more images","You can actually rank and compete for them","Google ignores short keywords","They cost less in PPC"], answer:1, explain:"Long-tail keywords have lower competition. Ranking for specific queries builds domain authority before targeting broader terms." }
    ]
  },
  {
    id:3, title:"On-Page Optimization", sub:"Telling Google what each page is about", icon:"📄", color:"#ff3e7a",
    questions:[
      { type:"mc", q:"How many H1 tags should a well-optimized page have?", opts:["As many as needed","Two — one for topic, one for keyword","Exactly one","None, H2s are better"], answer:2, explain:"One H1 per page signals the primary topic clearly. Multiple H1s confuse the hierarchy for both crawlers and screen readers." },
      { type:"tf", q:"Meta descriptions are a direct ranking factor for Google.", answer:false, explain:"Meta descriptions don't directly affect rankings, but they impact click-through rate (CTR) which can indirectly influence rankings." },
      { type:"mc", q:"What is the primary purpose of alt text on images?", opts:["Make images load faster","Describe images for accessibility and search bots","Set image file names","Control image sizing"], answer:1, explain:"Alt text serves two purposes: accessibility for visually impaired users, and context for crawlers that cannot 'see' images." },
      { type:"fill", q:"Passing link authority from strong pages to newer ones is called passing '_____ juice'.", answer:"link", explain:"Link juice (link equity) flows through internal links. Point strong pages at newer content to boost its authority signal." },
      { type:"mc", q:"In heading hierarchy, which tag is subordinate to H2?", opts:["H1","H4","H3","H0"], answer:2, explain:"Hierarchy: H1 → H2 → H3 → H4. Think of it like a book: Chapter (H2) > Section (H3) > Sub-section (H4)." },
      { type:"tf", q:"A 'click-worthy' title tag should include the target keyword.", answer:true, explain:"Title tags are both a ranking signal and your ad copy in search results. Include the keyword + a compelling reason to click." },
      { type:"mc", q:"Internal linking is primarily used to:", opts:["Get .gov backlinks","Pass link authority between your own pages","Reduce bounce rate artificially","Increase word count"], answer:1, explain:"Internal links distribute page authority across your site, help Google discover pages, and keep users engaged longer." }
    ]
  },
  {
    id:4, title:"Content Strategy", sub:"Creating high-value content assets", icon:"✍️", color:"#a03eff",
    questions:[
      { type:"mc", q:"What is the Skyscraper Technique?", opts:["Writing very long 10,000 word articles","Finding top content on a topic and building something significantly better","Stacking keywords vertically in content","Building links through press releases"], answer:1, explain:"Coined by Brian Dean: find the best content ranking for a keyword, create something demonstrably superior, then outreach to sites linking to the original." },
      { type:"tf", q:"Dwell time refers to how long a visitor stays on a page before returning to search results.", answer:true, explain:"High dwell time signals to Google that your content satisfied the user's query. Low dwell time suggests a poor match." },
      { type:"mc", q:"In a Topic Cluster model, what is a 'Pillar Page'?", opts:["The homepage","A comprehensive page covering a broad topic, supported by cluster content","The highest-traffic blog post","A page with the most backlinks"], answer:1, explain:"A pillar page covers a broad topic thoroughly and links to cluster articles that go deep on subtopics." },
      { type:"mc", q:"What does Google penalize when AI-generated content is detected as low quality?", opts:["Long content","Spam / thin AI content with no added value","Pages with images","Sites with too many categories"], answer:1, explain:"Google's Helpful Content system targets mass-produced, low-value AI content. AI-assisted content with genuine expertise and added value is fine." },
      { type:"fill", q:"The metric that measures users leaving a site after viewing only one page is called _____ rate.", answer:"bounce", explain:"High bounce rate can signal poor content quality or a mismatch between what users expected and what they found." },
      { type:"tf", q:"Topic clusters hurt SEO because they create too many pages about the same topic.", answer:false, explain:"Topic clusters help — they demonstrate topical depth and authority, which Google rewards with better rankings." },
      { type:"mc", q:"When using AI for content, you should:", opts:["Publish everything AI generates unedited","Use AI as an assistant, then add human expertise","Avoid AI entirely for SEO content","Only use AI for meta descriptions"], answer:1, explain:"Google targets AI spam, not AI assistance. Using AI as a first draft then adding expertise, experience, and editing is a legitimate workflow." }
    ]
  },
  {
    id:5, title:"Off-Page SEO", sub:"Building digital reputation through backlinks", icon:"🔗", color:"#3e8fff",
    questions:[
      { type:"mc", q:"What does a 'nofollow' link attribute tell Google?", opts:["Block the link from being clicked","Do not pass link authority through this link","Remove the link from indexing","Mark the link as sponsored"], answer:1, explain:"nofollow tells Google's crawler not to pass ranking credit through the link. rel='sponsored' and rel='ugc' are related attributes." },
      { type:"tf", q:"All backlinks are equally valuable regardless of the site they come from.", answer:false, explain:"A link from a highly authoritative, relevant site is worth far more than hundreds of low-quality links. Quality > quantity." },
      { type:"mc", q:"What is 'Digital PR' in the context of link building?", opts:["Buying banner ads on news sites","Creating data-driven content that journalists want to cite","Emailing editors asking for links","Sponsoring events for brand mentions"], answer:1, explain:"Digital PR means creating genuinely newsworthy content — surveys, data studies, tools — that earns organic coverage and editorial links from authoritative sites." },
      { type:"mc", q:"Guest posting means:", opts:["Posting as a guest on social media","Writing an article for another website in exchange for a backlink","Hiring a guest author for your blog","Commenting on other blogs"], answer:1, explain:"Guest posting = you provide value to another website's audience; they give you a backlink credit. Must be genuine, non-spammy content." },
      { type:"fill", q:"For local businesses, the most important Google profile to optimize is called Google _____ Profile.", answer:"Business", explain:"Google Business Profile (formerly Google My Business) controls your appearance in Google Maps and local search results." },
      { type:"tf", q:"Follow links pass link equity, while nofollow links do not.", answer:true, explain:"'Follow' (default) links pass PageRank. nofollow links are valuable for traffic and brand mentions but don't pass ranking credit." },
      { type:"mc", q:"The most important factor in a backlink's value is:", opts:["The color scheme of the linking site","The authority and relevance of the linking domain","The anchor text length","Whether it's in the footer or body"], answer:1, explain:"Domain authority and topical relevance are the two key factors. A link from a high-authority, relevant site is the gold standard." }
    ]
  },
  {
    id:6, title:"Measurement & Analytics", sub:"Tracking performance and making data-driven decisions", icon:"📊", color:"#ff3eaa",
    questions:[
      { type:"mc", q:"What does Google Search Console primarily show you?", opts:["Social media metrics","How your site performs in Google search: impressions, clicks, rankings","Sales conversion data","Ad spend and ROI"], answer:1, explain:"GSC is your direct line to Google. It shows search impressions, CTR, keyword rankings, indexing status, and any manual penalties." },
      { type:"tf", q:"GA4 replaced Universal Analytics as Google's default analytics platform.", answer:true, explain:"Universal Analytics was sunset in July 2023. GA4 is the current standard, with event-based tracking replacing the session-based model." },
      { type:"fill", q:"In Google Search Console, a page with high impressions but low clicks likely has a poor _____ rate.", answer:"click-through", explain:"CTR (Click-Through Rate) = Clicks ÷ Impressions. A low CTR despite visibility means your title/description isn't compelling enough." },
      { type:"mc", q:"What is competitive analysis in SEO?", opts:["Copying a competitor's site design","Using tools to identify keywords and links competitors have that you don't","Reporting competitor sites to Google","Bidding higher than competitors in PPC"], answer:1, explain:"Tools like Ahrefs and Semrush let you see competitor keyword rankings, backlinks, and content gaps." },
      { type:"mc", q:"A 'Manual Action' in Google Search Console means:", opts:["You need to manually submit your sitemap","Google has penalized your site for violating webmaster guidelines","A human edited your metadata","Google is manually reviewing your content"], answer:1, explain:"Manual Actions are penalties applied by a Google employee. They devastate rankings and require a reconsideration request after fixing the issue." },
      { type:"tf", q:"Impressions in Google Search Console count every time a user actually clicks your link.", answer:false, explain:"Impressions = how many times your URL appeared in search results. Clicks = how many times it was actually clicked. Tracked separately." },
      { type:"mc", q:"Which free tool would you use to test a page's loading speed?", opts:["Google Search Console","Google PageSpeed Insights","Google Trends","Google Analytics 4"], answer:1, explain:"Google PageSpeed Insights analyzes your page and provides both a performance score and specific recommendations for improvement." }
    ]
  },
  {
    id:7, title:"Final Exam", sub:"Mixed questions across all modules", icon:"🏆", color:"#ffd93e",
    questions:[
      { type:"mc", q:"Which SEO channel is YouTube's Ahrefs TV best known for?", opts:["Paid ads tutorials","Data-driven, practical SEO tutorials","Social media marketing","Email campaigns"], answer:1, explain:"Ahrefs TV is widely regarded as the best channel for practical, data-backed SEO education — from keyword research to link building." },
      { type:"tf", q:"Screaming Frog is a free tool that can crawl a website to find broken links and technical issues.", answer:true, explain:"Screaming Frog's SEO Spider is free for up to 500 URLs. It finds broken links, duplicate content, missing meta tags, and more." },
      { type:"mc", q:"In the Final Exam tasks, what must you do with Google Search Console to 'graduate'?", opts:["Set up paid ads","Find the page with most impressions but fewest clicks","Delete low-performing pages","Check your domain authority"], answer:1, explain:"This exercise teaches you to spot CTR opportunities — pages Google shows but that don't get clicked, meaning titles/descriptions need work." },
      { type:"fill", q:"The blog post you write for the final exam must target a specific _____ keyword and be at least 1,000 words.", answer:"long-tail", explain:"1,000+ words on a specific long-tail keyword demonstrates both your research skills and on-page optimization knowledge." },
      { type:"mc", q:"Matt Diggity's channel is best known for:", opts:["Beginner tutorials","Official Google updates","Real-world testing and advanced SEO strategies","Social media SEO"], answer:2, explain:"Matt Diggity runs real SEO experiments on live sites and shares results — invaluable for understanding what actually moves rankings." },
      { type:"tf", q:"Google Search Central publishes official updates directly from the Google Search team.", answer:true, explain:"Google Search Central (formerly Google Webmasters) is the official source for algorithm updates, best practices, and documentation." },
      { type:"mc", q:"Completing all 3 Final Exam tasks demonstrates mastery of:", opts:["Only technical SEO","Only keyword research","Technical auditing, content creation, and analytics measurement","Only link building"], answer:2, explain:"Audit (technical) + Optimize a post (on-page/content) + Analyze GSC data (analytics) — the three pillars of applied SEO." }
    ]
  }
];

let state = {
  completedModules:[], moduleScores:{}, totalXP:0,
  currentModule:null, currentQ:0, currentScore:0,
  answered:false, streak:0, reviewLog:[]
};

function saveState() { try { localStorage.setItem('seoquest', JSON.stringify(state)); } catch(e){} }
function loadState() { try { const s=localStorage.getItem('seoquest'); if(s) state={...state,...JSON.parse(s)}; } catch(e){} }

function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo(0,0);
}

function showMap() { renderMap(); showScreen('map'); }

function renderMap() {
  const grid = document.getElementById('modulesGrid');
  grid.innerHTML = '';
  const maxXP = MODULES.length * 70;
  document.getElementById('totalXP').textContent = state.totalXP;
  document.getElementById('globalXpBar').style.width = Math.min(100,(state.totalXP/maxXP)*100)+'%';
  document.getElementById('globalXpLabel').textContent = `${state.totalXP} / ${maxXP} XP`;

  MODULES.forEach((mod,i) => {
    const isLocked = i>0 && !state.completedModules.includes(i-1);
    const isCompleted = state.completedModules.includes(i);
    const score = state.moduleScores[i]||0;
    const total = mod.questions.length;
    const pct = isCompleted ? Math.round((score/total)*100) : 0;
    const stars = isCompleted ? (score===total?3:score>=Math.ceil(total*.7)?2:1) : 0;

    const card = document.createElement('div');
    card.className = `module-card${isLocked?' locked':''}${isCompleted?' completed':''}`;
    card.innerHTML = `
      <div class="card-num">MODULE ${String(i+1).padStart(2,'0')}</div>
      <div class="card-title">${mod.icon} ${mod.title}</div>
      <div class="card-sub">${mod.sub}</div>
      <div class="card-footer">
        <div class="card-qs">${total} questions</div>
        <div class="card-stars">${[1,2,3].map(s=>`<span class="star ${s<=stars?'earned':'empty'}">${s<=stars?'★':'☆'}</span>`).join('')}</div>
        ${isLocked?'<div style="font-size:.8rem;color:var(--muted)">🔒</div>':''}
      </div>
      ${isCompleted?`<div class="card-progress-bar"><div class="card-progress-fill" style="width:${pct}%"></div></div>`:''}
    `;
    if(!isLocked) card.addEventListener('click',()=>startModule(i));
    grid.appendChild(card);
  });
}

function startModule(modIndex) {
  state.currentModule=modIndex; state.currentQ=0;
  state.currentScore=0; state.streak=0;
  state.answered=false; state.reviewLog=[];
  document.getElementById('quizModuleName').textContent=`MODULE ${modIndex+1}: ${MODULES[modIndex].title}`;
  showScreen('quiz');
  renderQuestion();
}

function renderQuestion() {
  const mod = MODULES[state.currentModule];
  const q = mod.questions[state.currentQ];
  const total = mod.questions.length;
  state.answered = false;

  document.getElementById('quizProgressText').textContent=`Question ${state.currentQ+1} of ${total}`;
  document.getElementById('quizScoreLive').textContent=state.currentScore;
  document.getElementById('quizProgressFill').style.width=((state.currentQ/total)*100)+'%';

  const area = document.getElementById('questionArea');
  area.innerHTML='';
  const card = document.createElement('div');
  card.className='question-card';

  const typeLabel = q.type==='mc'?'Multiple Choice':q.type==='tf'?'True / False':'Fill in the Blank';
  const typeIcon  = q.type==='mc'?'⊙':q.type==='tf'?'⊕':'⊘';
  let inputHTML='';

  if(q.type==='mc') {
    const letters=['A','B','C','D'];
    inputHTML=`<div class="options-grid">${q.opts.map((o,i)=>`<button class="option-btn" data-letter="${letters[i]}" data-idx="${i}" onclick="answerMC(this,${i})">${o}</button>`).join('')}</div>`;
  } else if(q.type==='tf') {
    inputHTML=`<div class="tf-row"><button class="tf-btn" data-val="true" onclick="answerTF(this,true)">TRUE</button><button class="tf-btn" data-val="false" onclick="answerTF(this,false)">FALSE</button></div>`;
  } else {
    inputHTML=`<div class="fill-wrap"><input class="fill-input" id="fillInput" type="text" placeholder="Type your answer…" autocomplete="off" spellcheck="false" onkeydown="if(event.key==='Enter')submitFill()"><button class="btn-submit" id="fillSubmit" onclick="submitFill()">CHECK →</button></div>`;
  }

  card.innerHTML=`
    <div class="q-type-badge">${typeIcon} ${typeLabel}</div>
    <div class="question-text">${q.q}</div>
    ${inputHTML}
    <div class="feedback-bar" id="feedbackBar"></div>
    <div class="reveal-tap" id="revealTap" onclick="toggleReveal()" style="display:none">
      <span id="revealTapText">TAP TO REVEAL FULL EXPLANATION</span>
      <div class="reveal-content" id="revealContent">
        <div class="reveal-label">EXPLANATION</div>
        ${q.explain}
      </div>
    </div>
    <button class="btn-next" id="btnNext" onclick="nextQuestion()">${state.currentQ+1<total?'NEXT QUESTION →':'SEE RESULTS →'}</button>
  `;
  area.appendChild(card);
  if(q.type==='fill') setTimeout(()=>{ const i=document.getElementById('fillInput'); if(i) i.focus(); },100);
}

function answerMC(btn,idx) {
  if(state.answered) return;
  state.answered=true;
  const q=MODULES[state.currentModule].questions[state.currentQ];
  const correct=idx===q.answer;
  document.querySelectorAll('.option-btn').forEach(b=>{
    b.disabled=true;
    if(parseInt(b.dataset.idx)===q.answer) b.classList.add('correct');
  });
  if(!correct) btn.classList.add('wrong');
  resolveAnswer(correct,q);
}

function answerTF(btn,val) {
  if(state.answered) return;
  state.answered=true;
  const q=MODULES[state.currentModule].questions[state.currentQ];
  const correct=val===q.answer;
  document.querySelectorAll('.tf-btn').forEach(b=>b.disabled=true);
  if(correct) btn.classList.add('correct');
  else { btn.classList.add('wrong'); document.querySelector(`.tf-btn[data-val="${q.answer}"]`).classList.add('correct'); }
  resolveAnswer(correct,q);
}

function submitFill() {
  if(state.answered) return;
  const input=document.getElementById('fillInput');
  const submit=document.getElementById('fillSubmit');
  if(!input||!input.value.trim()) return;
  state.answered=true;
  const q=MODULES[state.currentModule].questions[state.currentQ];
  const userVal=input.value.trim().toLowerCase();
  const correctVal=q.answer.toLowerCase();
  const correct=userVal===correctVal||userVal.replace(/[^a-z0-9]/g,'')===correctVal.replace(/[^a-z0-9]/g,'');
  input.disabled=true; submit.disabled=true;
  input.classList.add(correct?'correct':'wrong');
  if(!correct) {
    const hint=document.createElement('div');
    hint.style.cssText='font-size:.72rem;color:var(--correct);margin-top:.4rem;letter-spacing:.05em;';
    hint.textContent=`Correct answer: ${q.answer}`;
    input.parentNode.appendChild(hint);
  }
  resolveAnswer(correct,q);
}

function resolveAnswer(correct,q) {
  if(correct) {
    state.currentScore++;
    state.streak++;
    showXpPop('+10 XP');
    if(state.streak>=3) showStreakToast(state.streak);
  } else { state.streak=0; }

  state.reviewLog.push({
    q:q.q, correct,
    answer:q.type==='tf'?String(q.answer):(q.type==='fill'?q.answer:q.opts[q.answer])
  });

  const fb=document.getElementById('feedbackBar');
  fb.className=`feedback-bar show ${correct?'correct-fb':'wrong-fb'}`;
  fb.innerHTML=`<span class="fb-icon">${correct?'✓':'✗'}</span><span>${correct?'Correct! Well done.':'Not quite. Check the explanation below.'}</span>`;
  document.getElementById('revealTap').style.display='block';
  document.getElementById('btnNext').classList.add('show');
}

function toggleReveal() {
  const tap=document.getElementById('revealTap');
  const content=document.getElementById('revealContent');
  const label=document.getElementById('revealTapText');
  if(tap.classList.contains('revealed')) return;
  tap.classList.add('revealed');
  content.classList.add('show');
  label.textContent='EXPLANATION';
}

function nextQuestion() {
  state.currentQ++;
  if(state.currentQ>=MODULES[state.currentModule].questions.length) finishModule();
  else renderQuestion();
}

function finishModule() {
  const mod=MODULES[state.currentModule];
  const score=state.currentScore;
  const total=mod.questions.length;
  const xpEarned=score*10;
  state.moduleScores[state.currentModule]=score;
  if(!state.completedModules.includes(state.currentModule)) state.completedModules.push(state.currentModule);
  state.totalXP+=xpEarned;
  saveState();
  if(score>=Math.ceil(total*.7)) launchConfetti();
  renderResults(score,total,xpEarned);
  showScreen('results');
}

function renderResults(score,total,xpEarned) {
  const pct=Math.round((score/total)*100);
  const labelMap={100:'Perfect Score! 🔥',85:'Excellent! Almost there.',70:'Good work! Keep going.',50:"Halfway there. Review and retry!",0:"Keep studying — you've got this."};
  const label=Object.keys(labelMap).reverse().find(k=>pct>=parseInt(k));
  const stars=score===total?3:score>=Math.ceil(total*.7)?2:1;

  document.getElementById('resultsEyebrow').textContent=`MODULE ${state.currentModule+1} COMPLETE`;
  document.getElementById('resultsBig').textContent=score;
  document.getElementById('resultsDenom').textContent=`/${total}`;
  document.getElementById('resultsLabel').textContent=labelMap[label];
  document.getElementById('resultsBadges').innerHTML=`
    <div class="badge-item"><span class="bi">⭐</span><strong>${['','★','★★','★★★'][stars]}</strong>Stars</div>
    <div class="badge-item"><span class="bi">⚡</span><strong>+${xpEarned} XP</strong>Earned</div>
    <div class="badge-item"><span class="bi">📊</span><strong>${pct}%</strong>Accuracy</div>
    <div class="badge-item"><span class="bi">🔥</span><strong>${state.streak}</strong>End Streak</div>
  `;
  document.getElementById('reviewList').innerHTML=`<h3>QUESTION REVIEW</h3>`+
    state.reviewLog.map(r=>`
      <div class="review-item">
        <div class="review-dot ${r.correct?'c':'w'}"></div>
        <div>
          <div class="review-q">${r.q}</div>
          <div class="review-a">${r.correct?'✓ Correct':'✗ Answer: '+r.answer}</div>
        </div>
      </div>`).join('');
}

function retryModule() { startModule(state.currentModule); }

function showXpPop(text) {
  const el=document.createElement('div');
  el.className='xp-pop';
  el.textContent=text;
  el.style.cssText=`top:${80+Math.random()*40}px;left:${50+Math.random()*30}%;`;
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),800);
}

let streakTimer;
function showStreakToast(n) {
  const t=document.getElementById('streakToast');
  t.textContent=`🔥 ${n}x STREAK!`;
  t.classList.add('show');
  clearTimeout(streakTimer);
  streakTimer=setTimeout(()=>t.classList.remove('show'),2000);
}

function launchConfetti() {
  const colors=['#d4ff3e','#3effd4','#ff5c3e','#fff','#a03eff','#3e8fff'];
  for(let i=0;i<60;i++) {
    const el=document.createElement('div');
    el.className='confetti-piece';
    el.style.cssText=`left:${Math.random()*100}vw;top:-10px;background:${colors[Math.floor(Math.random()*colors.length)]};width:${6+Math.random()*6}px;height:${6+Math.random()*6}px;border-radius:${Math.random()>.5?'50%':'2px'};animation-duration:${1.5+Math.random()*2}s;animation-delay:${Math.random()*.8}s;`;
    document.body.appendChild(el);
    setTimeout(()=>el.remove(),4000);
  }
}

loadState();
</script>
</body>
</html>
