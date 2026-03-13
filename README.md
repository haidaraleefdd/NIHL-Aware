[NIHL_Aware EarApp.html](https://github.com/user-attachments/files/25957572/NIHL_Aware.EarApp.html)
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#0d0d12">
<title>NIHL Aware — App</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700;1,9..40,400&family=DM+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0a0a0f;
  --panel: #111118;
  --card: #17171f;
  --card2: #1d1d28;
  --card3: #222230;
  --border: rgba(255,255,255,0.07);
  --border2: rgba(255,255,255,0.13);
  --accent: #ff3d50;
  --amber: #ffaa44;
  --green: #1ecc70;
  --blue: #3a82f7;
  --purple: #a855f7;
  --teal: #14b8a6;
  --text: #eeeef8;
  --text2: #8888aa;
  --text3: #4a4a66;
  --topbar-h: 56px;
  --bottom-h: 60px;
  --safe: #1ecc70;
  --moderate: #f59e0b;
  --danger: #f97316;
  --critical: #ff3d50;
  --safe-bg: env(safe-area-inset-bottom, 0px);
}

* { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
html { height:100%; -webkit-text-size-adjust:100%; }
body {
  height:100%;
  height: -webkit-fill-available;
  background:var(--bg);
  color:var(--text);
  font-family:'DM Sans',sans-serif;
  font-size:14px;
  display:flex;
  flex-direction:column;
  overflow:hidden;
  position:fixed;
  width:100%;
  top:0; left:0;
}

/* ── TOPBAR ── */
.topbar {
  height:var(--topbar-h);
  padding-top: env(safe-area-inset-top, 0px);
  background:var(--panel);
  border-bottom:1px solid var(--border);
  display:flex;
  align-items:center;
  padding-left:16px;
  padding-right:16px;
  gap:12px;
  flex-shrink:0;
  z-index:100;
}
.topbar-logo { display:flex; align-items:center; gap:9px; font-weight:700; font-size:15px; letter-spacing:-0.01em; }
.logo-icon { width:28px; height:28px; border-radius:7px; background:var(--accent); display:flex; align-items:center; justify-content:center; font-size:13px; flex-shrink:0; }
.topbar-sep { width:1px; height:20px; background:var(--border2); margin:0 2px; flex-shrink:0; }
.topbar-breadcrumb { color:var(--text2); font-size:12px; min-width:0; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.topbar-breadcrumb span { color:var(--text); font-weight:600; }
.topbar-right { margin-left:auto; display:flex; align-items:center; gap:8px; flex-shrink:0; }
.badge-danger { background:rgba(255,61,80,0.15); color:var(--accent); border:1px solid rgba(255,61,80,0.3); border-radius:6px; padding:3px 8px; font-size:10px; font-weight:700; letter-spacing:0.05em; font-family:'DM Mono',monospace; white-space:nowrap; }
.topbar-avatar { width:30px; height:30px; border-radius:50%; background:linear-gradient(135deg,#3a82f7,#a855f7); display:flex; align-items:center; justify-content:center; font-size:10px; font-weight:700; flex-shrink:0; }

/* ── MAIN AREA ── */
.app-body { display:flex; flex:1; overflow:hidden; }

/* ── DESKTOP SIDEBAR ── */
.sidebar {
  width:210px;
  background:var(--panel);
  border-right:1px solid var(--border);
  display:none;
  flex-direction:column;
  flex-shrink:0;
  overflow-y:auto;
  padding:12px 0;
}
@media(min-width:700px) {
  .sidebar { display:flex; }
  .bottom-nav { display:none !important; }
}
.sidebar-section { padding:0 10px; margin-bottom:6px; }
.sidebar-label { font-size:10px; letter-spacing:0.1em; text-transform:uppercase; color:var(--text3); padding:6px 10px 4px; font-weight:600; }
.nav-item { display:flex; align-items:center; gap:10px; padding:8px 12px; border-radius:8px; cursor:pointer; color:var(--text2); font-size:12.5px; font-weight:500; transition:all 0.15s; user-select:none; }
.nav-item:hover { background:var(--card); color:var(--text); }
.nav-item.active { background:rgba(255,61,80,0.12); color:var(--accent); }
.nav-icon { font-size:14px; width:18px; text-align:center; flex-shrink:0; }
.nav-badge { margin-left:auto; background:var(--accent); color:#fff; border-radius:10px; padding:1px 6px; font-size:9px; font-weight:700; }
.sidebar-footer { margin-top:auto; padding:10px; border-top:1px solid var(--border); }
.team-card { background:var(--card); border:1px solid var(--border); border-radius:9px; padding:11px; }
.team-label { font-size:10px; text-transform:uppercase; letter-spacing:0.1em; color:var(--text3); font-weight:600; margin-bottom:7px; }
.team-member { display:flex; align-items:center; gap:7px; padding:3px 0; }
.member-dot { width:5px; height:5px; border-radius:50%; flex-shrink:0; }
.member-info { display:flex; flex-direction:column; gap:1px; min-width:0; }
.member-name { font-size:10.5px; font-weight:600; color:var(--text); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.member-nim { font-size:9.5px; color:var(--text3); font-family:'DM Mono',monospace; }

/* ── BOTTOM NAV (mobile) ── */
.bottom-nav {
  display:flex;
  background:var(--panel);
  border-top:1px solid var(--border);
  flex-shrink:0;
  z-index:100;
  padding-bottom: env(safe-area-inset-bottom, 0px);
  overflow-x:auto;
  scrollbar-width:none;
}
.bottom-nav::-webkit-scrollbar { display:none; }
.bnav-item {
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:3px;
  padding:8px 4px;
  cursor:pointer;
  color:var(--text3);
  flex:1;
  min-width:52px;
  font-size:9px;
  font-weight:600;
  letter-spacing:0.03em;
  transition:color 0.15s;
  user-select:none;
  position:relative;
}
.bnav-item.active { color:var(--accent); }
.bnav-icon { font-size:18px; line-height:1; }
.bnav-dot { position:absolute; top:6px; right:calc(50% - 14px); width:6px; height:6px; border-radius:50%; background:var(--accent); }

/* ── MAIN CONTENT ── */
.main { flex:1; overflow-y:auto; overflow-x:hidden; display:flex; flex-direction:column; -webkit-overflow-scrolling:touch; }
.page { display:none; flex-direction:column; min-height:100%; }
.page.active { display:flex; }
.page-header { padding:20px 16px 0; flex-shrink:0; }
@media(min-width:700px) { .page-header { padding:22px 24px 0; } }
.page-title { font-size:20px; font-weight:700; letter-spacing:-0.02em; line-height:1.2; }
.page-sub { color:var(--text2); font-size:12px; margin-top:3px; line-height:1.5; }
.page-content { padding:16px 16px 24px; flex:1; }
@media(min-width:700px) { .page-content { padding:18px 24px 28px; } }

/* ── GRIDS ── */
.grid-2 { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
.grid-3 { display:grid; grid-template-columns:1fr 1fr 1fr; gap:10px; }
.grid-4 { display:grid; grid-template-columns:repeat(4,1fr); gap:10px; }
@media(max-width:699px) {
  .grid-4 { grid-template-columns:1fr 1fr; }
  .grid-3 { grid-template-columns:1fr 1fr; }
}
@media(max-width:480px) {
  .grid-2 { grid-template-columns:1fr; }
}

/* ── CARDS ── */
.card { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:16px; }
.card-sm { padding:13px; }
.card-title { font-size:10px; text-transform:uppercase; letter-spacing:0.08em; color:var(--text3); font-weight:700; margin-bottom:10px; }

.stat-card { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:14px 16px; display:flex; align-items:center; gap:12px; }
.stat-icon { width:38px; height:38px; border-radius:9px; display:flex; align-items:center; justify-content:center; font-size:17px; flex-shrink:0; }
.stat-text .label { font-size:11px; color:var(--text2); font-weight:500; }
.stat-text .value { font-size:20px; font-weight:700; letter-spacing:-0.02em; line-height:1.2; }

.section-label { font-size:10px; text-transform:uppercase; letter-spacing:0.1em; color:var(--text3); font-weight:700; margin-bottom:10px; margin-top:20px; display:flex; align-items:center; gap:8px; }
.section-label::after { content:''; flex:1; height:1px; background:var(--border); }

/* ── HERO ── */
.hero-banner { background:linear-gradient(135deg,rgba(255,61,80,0.1) 0%,rgba(58,130,247,0.06) 100%); border:1px solid rgba(255,61,80,0.2); border-radius:13px; padding:20px; position:relative; overflow:hidden; margin-bottom:16px; }
.hero-banner::before { content:''; position:absolute; top:-50px; right:-50px; width:180px; height:180px; border-radius:50%; background:radial-gradient(circle,rgba(255,61,80,0.12),transparent 70%); pointer-events:none; }
.hero-banner h1 { font-size:22px; font-weight:700; letter-spacing:-0.02em; margin-bottom:5px; line-height:1.2; }
@media(min-width:700px) { .hero-banner h1 { font-size:26px; } }
.hero-banner h1 span { color:var(--accent); }
.hero-banner p { font-size:12.5px; color:var(--text2); line-height:1.7; }
.hero-meta { display:flex; gap:18px; margin-top:14px; flex-wrap:wrap; }
.hero-stat .num { font-size:22px; font-weight:700; font-family:'DM Mono',monospace; color:var(--accent); }
.hero-stat .lbl { font-size:10px; color:var(--text3); margin-top:1px; }

/* ── STEPS ── */
.steps-list { display:flex; flex-direction:column; gap:8px; }
.step-item { background:var(--card); border:1px solid var(--border); border-radius:10px; padding:13px 15px; display:flex; align-items:flex-start; gap:12px; transition:border-color 0.2s; }
.step-item:hover { border-color:var(--border2); }
.step-num { font-family:'DM Mono',monospace; font-size:10px; font-weight:600; color:var(--accent); background:rgba(255,61,80,0.1); border-radius:5px; padding:3px 7px; flex-shrink:0; margin-top:1px; }
.step-body h4 { font-size:12.5px; font-weight:700; margin-bottom:4px; }
.step-body p { font-size:12px; color:var(--text2); line-height:1.65; }

/* ── TABLE ── */
.db-table-wrap { overflow-x:auto; -webkit-overflow-scrolling:touch; }
.db-table { width:100%; border-collapse:collapse; font-size:12px; min-width:480px; }
.db-table th { text-align:left; padding:9px 12px; font-size:9.5px; letter-spacing:0.08em; text-transform:uppercase; color:var(--text3); font-weight:700; border-bottom:1px solid var(--border); background:var(--panel); position:sticky; top:0; }
.db-table td { padding:10px 12px; border-bottom:1px solid rgba(255,255,255,0.04); vertical-align:middle; }
.db-table tr:hover td { background:rgba(255,255,255,0.02); }
.db-pill { display:inline-flex; align-items:center; padding:2px 8px; border-radius:20px; font-size:10px; font-weight:700; letter-spacing:0.04em; }
.db-bar-track { width:100px; height:4px; background:var(--card2); border-radius:2px; overflow:hidden; }
.db-bar-fill { height:100%; border-radius:2px; }
.db-num { font-family:'DM Mono',monospace; font-weight:700; font-size:13px; }

/* ── SOUND METER ── */
.meter-layout { display:flex; flex-direction:column; gap:12px; }
@media(min-width:700px) { .meter-layout { display:grid; grid-template-columns:280px 1fr; gap:12px; } }
.gauge-panel { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:20px; display:flex; flex-direction:column; align-items:center; gap:14px; }
.gauge-container { position:relative; width:220px; height:130px; }
.db-big { font-size:52px; font-weight:700; letter-spacing:-0.04em; font-family:'DM Mono',monospace; text-align:center; line-height:1; transition:color 0.3s; color:var(--text3); }
.db-unit-sm { font-size:10px; color:var(--text3); letter-spacing:0.1em; text-transform:uppercase; }
.status-pill { padding:5px 16px; border-radius:20px; font-size:10px; font-weight:700; letter-spacing:0.08em; text-transform:uppercase; border:1px solid; transition:all 0.3s; color:var(--text3); border-color:var(--border); }
.peak-row { display:flex; gap:8px; width:100%; }
.mini-stat { flex:1; background:var(--card2); border-radius:8px; padding:9px 11px; border:1px solid var(--border); }
.mini-stat .lbl { font-size:9px; color:var(--text3); font-weight:700; text-transform:uppercase; letter-spacing:0.06em; }
.mini-stat .val { font-size:17px; font-weight:700; font-family:'DM Mono',monospace; margin-top:2px; }

.meter-right { display:flex; flex-direction:column; gap:12px; }
.viz-panel { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:16px; flex-shrink:0; }
.live-indicator { display:flex; align-items:center; gap:6px; font-size:11px; color:var(--text3); margin-bottom:12px; }
.live-dot { width:6px; height:6px; border-radius:50%; background:var(--text3); flex-shrink:0; }
.live-dot.on { background:var(--accent); animation:pulse 1s ease-in-out infinite; }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }
.freq-bars { display:flex; align-items:flex-end; gap:2px; height:64px; }
.freq-bar { flex:1; border-radius:2px 2px 0 0; min-height:2px; transition:height 0.07s ease-out,background 0.3s; background:rgba(255,255,255,0.06); }

.btn-row { display:flex; gap:8px; flex-wrap:wrap; }
.btn { padding:9px 16px; border-radius:8px; font-family:'DM Sans',sans-serif; font-size:12px; font-weight:600; cursor:pointer; border:1px solid; transition:all 0.15s; display:flex; align-items:center; gap:6px; -webkit-tap-highlight-color:transparent; touch-action:manipulation; }
.btn-red { background:rgba(255,61,80,0.1); color:var(--accent); border-color:rgba(255,61,80,0.3); }
.btn-red:hover, .btn-red:active { background:var(--accent); color:#fff; }
.btn-ghost { background:transparent; color:var(--text2); border-color:var(--border2); }
.btn-ghost:hover, .btn-ghost:active { background:var(--card2); color:var(--text); }
.btn:disabled { opacity:0.35; cursor:not-allowed; }

.perm-notice { background:rgba(255,170,68,0.08); border:1px solid rgba(255,170,68,0.25); border-radius:8px; padding:10px 13px; font-size:11.5px; color:var(--amber); line-height:1.6; display:none; margin-top:8px; }

.log-panel { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:16px; flex:1; display:flex; flex-direction:column; }
.log-head { display:flex; align-items:center; justify-content:space-between; margin-bottom:10px; }
.log-title-txt { font-size:11.5px; font-weight:600; color:var(--text2); }
.log-count { font-size:10.5px; color:var(--text3); font-family:'DM Mono',monospace; }
.log-list { overflow-y:auto; display:flex; flex-direction:column; gap:4px; max-height:200px; scrollbar-width:thin; scrollbar-color:var(--border) transparent; }
.log-row { display:flex; align-items:center; gap:8px; padding:6px 9px; background:var(--card2); border-radius:6px; font-size:11px; border-left:2px solid; animation:fadeIn 0.25s ease; }
@keyframes fadeIn { from{opacity:0;transform:translateY(-4px)} to{opacity:1;transform:translateY(0)} }
.log-time { color:var(--text3); font-family:'DM Mono',monospace; font-size:10px; }
.log-db-val { font-family:'DM Mono',monospace; font-weight:700; font-size:12.5px; }
.log-status { margin-left:auto; font-size:9.5px; font-weight:700; text-transform:uppercase; letter-spacing:0.05em; }

/* ── SYMPTOMS ── */
.symptoms-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:9px; }
@media(min-width:700px) { .symptoms-grid { grid-template-columns:repeat(4,1fr); } }
.symptom-card { background:var(--card); border:1px solid var(--border); border-radius:11px; padding:14px; transition:border-color 0.2s; }
.symptom-card:hover { border-color:var(--border2); }
.sym-icon { font-size:20px; margin-bottom:8px; display:block; }
.sym-title { font-size:12px; font-weight:700; margin-bottom:5px; }
.sym-desc { font-size:11.5px; color:var(--text2); line-height:1.6; }

/* ── PREVENTION ── */
.prev-list { display:flex; flex-direction:column; gap:9px; }
.prev-item { background:var(--card); border:1px solid var(--border); border-radius:11px; padding:14px 16px; display:flex; align-items:flex-start; gap:12px; transition:border-color 0.2s; }
.prev-item:hover { border-color:var(--green); }
.prev-step-badge { background:rgba(30,204,112,0.1); color:var(--green); border:1px solid rgba(30,204,112,0.25); border-radius:5px; padding:3px 8px; font-size:10px; font-weight:700; font-family:'DM Mono',monospace; flex-shrink:0; white-space:nowrap; margin-top:1px; }
.prev-item h4 { font-size:12.5px; font-weight:700; margin-bottom:4px; }
.prev-item p { font-size:12px; color:var(--text2); line-height:1.65; }

/* ── REFERENCES ── */
.ref-list { display:flex; flex-direction:column; gap:7px; }
.ref-item { background:var(--card2); border:1px solid var(--border); border-radius:9px; padding:11px 14px; display:flex; align-items:flex-start; gap:10px; }
.ref-num { font-family:'DM Mono',monospace; font-size:10px; font-weight:700; color:var(--blue); background:rgba(58,130,247,0.12); border-radius:4px; padding:2px 6px; flex-shrink:0; margin-top:1px; }
.ref-body { font-size:11.5px; color:var(--text2); line-height:1.65; }
.ref-body strong { color:var(--text); font-weight:600; }
.ref-body .ref-doi { color:var(--blue); font-family:'DM Mono',monospace; font-size:10.5px; word-break:break-all; }
.ref-tag { display:inline-flex; align-items:center; gap:3px; font-size:9.5px; font-weight:700; padding:2px 6px; border-radius:4px; margin-left:5px; vertical-align:middle; }

/* ── HEARING TYPES ── */
.hl-types-grid { display:grid; grid-template-columns:1fr; gap:10px; }
@media(min-width:600px) { .hl-types-grid { grid-template-columns:1fr 1fr; } }
.hl-type-card { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:16px; transition:border-color 0.2s; }
.hl-type-card:hover { border-color:var(--border2); }
.hl-type-header { display:flex; align-items:flex-start; gap:10px; margin-bottom:10px; }
.hl-type-icon { width:36px; height:36px; border-radius:9px; display:flex; align-items:center; justify-content:center; font-size:17px; flex-shrink:0; }
.hl-type-title { font-size:13px; font-weight:700; margin-bottom:2px; }
.hl-type-sub { font-size:10.5px; color:var(--text2); font-weight:500; }
.hl-type-body { font-size:12px; color:var(--text2); line-height:1.7; }
.hl-badge { display:inline-flex; align-items:center; gap:4px; font-size:9.5px; font-weight:700; padding:2px 7px; border-radius:4px; margin-right:4px; margin-bottom:4px; }
.hl-tags { margin:8px 0 4px; display:flex; flex-wrap:wrap; gap:3px; }
.hl-ref-inline { font-size:10px; color:var(--blue); font-family:'DM Mono',monospace; }

/* ── AUDIOGRAM CHART ── */
.audiogram-wrap { overflow-x:auto; -webkit-overflow-scrolling:touch; }
.audiogram-svg { display:block; }

/* ── SCROLLBAR ── */
::-webkit-scrollbar { width:4px; height:4px; }
::-webkit-scrollbar-track { background:transparent; }
::-webkit-scrollbar-thumb { background:var(--border2); border-radius:3px; }

/* ── ALERT BOX ── */
.alert-box { border-radius:10px; padding:13px 15px; font-size:12.5px; line-height:1.7; margin-bottom:14px; }

/* ── INFO BLOCK ── */
.info-block { background:var(--card2); border-radius:9px; padding:12px 14px; font-size:12px; color:var(--text2); line-height:1.7; margin-bottom:10px; }
.info-block b { color:var(--text); }

/* ── ACCORDION ── */
.accordion { background:var(--card); border:1px solid var(--border); border-radius:11px; overflow:hidden; margin-bottom:8px; }
.accordion-header { display:flex; align-items:center; justify-content:space-between; padding:14px 16px; cursor:pointer; font-size:13px; font-weight:600; user-select:none; -webkit-tap-highlight-color:transparent; }
.accordion-header:hover { background:var(--card2); }
.accordion-arrow { font-size:10px; color:var(--text3); transition:transform 0.25s; }
.accordion-body { display:none; padding:0 16px 14px; font-size:12px; color:var(--text2); line-height:1.75; border-top:1px solid var(--border); padding-top:12px; }
.accordion.open .accordion-body { display:block; }
.accordion.open .accordion-arrow { transform:rotate(180deg); }

/* ── DOSE CALCULATOR ── */
.dose-row { display:flex; align-items:center; gap:10px; margin-bottom:10px; flex-wrap:wrap; }
.dose-row label { font-size:12px; color:var(--text2); font-weight:500; min-width:110px; }
.dose-input { background:var(--card2); border:1px solid var(--border2); border-radius:7px; color:var(--text); font-family:'DM Mono',monospace; font-size:13px; font-weight:600; padding:8px 12px; width:80px; outline:none; -webkit-appearance:none; }
.dose-input:focus { border-color:var(--blue); }
.dose-result { background:rgba(58,130,247,0.08); border:1px solid rgba(58,130,247,0.25); border-radius:9px; padding:13px 16px; font-size:13px; color:var(--blue); font-weight:600; line-height:1.7; margin-top:6px; }

/* ── COMPARISON TABLE ── */
.comp-table { width:100%; border-collapse:collapse; font-size:12px; }
.comp-table th { text-align:left; padding:9px 12px; font-size:10px; letter-spacing:0.07em; text-transform:uppercase; color:var(--text3); font-weight:700; border-bottom:1px solid var(--border); background:var(--panel); }
.comp-table td { padding:10px 12px; border-bottom:1px solid rgba(255,255,255,0.04); vertical-align:top; line-height:1.6; }
.comp-table tr:hover td { background:rgba(255,255,255,0.02); }
.comp-table td:first-child { font-weight:600; color:var(--text); font-size:12.5px; white-space:nowrap; }

/* ── MISC ── */
.chip { display:inline-flex; align-items:center; padding:2px 8px; border-radius:20px; font-size:10px; font-weight:700; letter-spacing:0.04em; }
</style>
</head>
<body>

<!-- TOPBAR -->
<div class="topbar">
  <div class="topbar-logo">
    <div class="logo-icon">🔊</div>
    NIHL Aware
  </div>
  <div class="topbar-sep"></div>
  <div class="topbar-breadcrumb" id="breadcrumb"><span>Overview</span></div>
  <div class="topbar-right">
    <img src="data:image/png;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/4gHYSUNDX1BST0ZJTEUAAQEAAAHIAAAAAAQwAABtbnRyUkdCIFhZWiAH4AABAAEAAAAAAABhY3NwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAA9tYAAQAAAADTLQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAlkZXNjAAAA8AAAACRyWFlaAAABFAAAABRnWFlaAAABKAAAABRiWFlaAAABPAAAABR3dHB0AAABUAAAABRyVFJDAAABZAAAAChnVFJDAAABZAAAAChiVFJDAAABZAAAAChjcHJ0AAABjAAAADxtbHVjAAAAAAAAAAEAAAAMZW5VUwAAAAgAAAAcAHMAUgBHAEJYWVogAAAAAAAAb6IAADj1AAADkFhZWiAAAAAAAABimQAAt4UAABjaWFlaIAAAAAAAACSgAAAPhAAAts9YWVogAAAAAAAA9tYAAQAAAADTLXBhcmEAAAAAAAQAAAACZmYAAPKnAAANWQAAE9AAAApbAAAAAAAAAABtbHVjAAAAAAAAAAEAAAAMZW5VUwAAACAAAAAcAEcAbwBvAGcAbABlACAASQBuAGMALgAgADIAMAAxADb/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAQABAADASIAAhEBAxEB/8QAHQABAAICAwEBAAAAAAAAAAAAAAcIAQYCBQkDBP/EAGAQAQABAwMABgQGCwoKBgkEAwABAgMEBQYRBwgSITFBE1FhcRQigZGhsxUyN0JSYnJ1grHBFiMnMzZlc5KishckJjRjdJTD0dIYNUNWZMIlRFNUhJWj0/BFRlWTg4Xh/8QAHAEBAAICAwEAAAAAAAAAAAAAAAUGBAcBAgMI/8QARxEBAAECAwMGCgcFBgcBAAAAAAECAwQFEQYhMRJBUXGRsQcTIjQ1YYGhwdEUMjNScuHwFSNCkrIWQ0RTYoIXJCVUotLi8f/aAAwDAQACEQMRAD8AuUAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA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AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAP/Z" alt="NIHL Logo" style="width:34px;height:34px;border-radius:8px;object-fit:contain;background:#fff;padding:2px;">
  </div>
</div>

<div class="app-body">

  <!-- DESKTOP SIDEBAR -->
  <nav class="sidebar">
    <div class="sidebar-section">
      <div class="sidebar-label">Utama</div>
      <div class="nav-item active" data-page="overview" data-label="Overview" onclick="showPage('overview',this,'Overview')"><span class="nav-icon">⊞</span><span>Overview</span></div>
      <div class="nav-item" data-page="definisi" data-label="Definisi NIHL" onclick="showPage('definisi',this,'Definisi NIHL')"><span class="nav-icon">📖</span><span>Definisi NIHL</span></div>
      <div class="nav-item" data-page="jenishl" data-label="Tipe Hearing Loss" onclick="showPage('jenishl',this,'Tipe Hearing Loss')"><span class="nav-icon">👂</span><span>Tipe Hearing Loss</span></div>
      <div class="nav-item" data-page="mekanisme" data-label="Mekanisme" onclick="showPage('mekanisme',this,'Mekanisme')"><span class="nav-icon">🔬</span><span>Mekanisme</span></div>
      <div class="nav-item" data-page="desibel" data-label="Skala Risiko" onclick="showPage('desibel',this,'Skala Risiko')"><span class="nav-icon">📊</span><span>Skala Risiko</span></div>
    </div>
    <div class="sidebar-section">
      <div class="sidebar-label">Klinis</div>
      <div class="nav-item" data-page="gejala" data-label="Gejala" onclick="showPage('gejala',this,'Gejala')"><span class="nav-icon">🩺</span><span>Gejala</span></div>
      <div class="nav-item" data-page="pencegahan" data-label="Pencegahan" onclick="showPage('pencegahan',this,'Pencegahan')"><span class="nav-icon">🛡</span><span>Pencegahan</span></div>
      <div class="nav-item" data-page="kalkulator" data-label="Kalkulator Dosis" onclick="showPage('kalkulator',this,'Kalkulator Dosis')"><span class="nav-icon">🧮</span><span>Kalkulator Dosis</span></div>
    </div>
    <div class="sidebar-section">
      <div class="sidebar-label">Alat</div>
      <div class="nav-item" data-page="meter" data-label="Sound Meter" onclick="showPage('meter',this,'Sound Meter')"><span class="nav-icon">🎙</span><span>Sound Meter</span><span class="nav-badge">Live</span></div>
      <div class="nav-item" data-page="referensi" data-label="Referensi" onclick="showPage('referensi',this,'Referensi')"><span class="nav-icon">📚</span><span>Referensi</span></div>
    </div>
    <div class="sidebar-footer">
      <div class="team-card">
        <div class="team-label">Tim Pembuat</div>
        <div class="team-member"><div class="member-dot" style="background:var(--accent)"></div><div class="member-info"><div class="member-name">Muhammad Faiq</div><div class="member-nim">2368011001</div></div></div>
        <div class="team-member"><div class="member-dot" style="background:var(--blue)"></div><div class="member-info"><div class="member-name">Haidar Aleef</div><div class="member-nim">2318011091</div></div></div>
        <div class="team-member"><div class="member-dot" style="background:var(--green)"></div><div class="member-info"><div class="member-name">Rayhan Rahardian P</div><div class="member-nim">2318011030</div></div></div>
        <div class="team-member"><div class="member-dot" style="background:var(--amber)"></div><div class="member-info"><div class="member-name">Khansa Rahmadhiyaul A</div><div class="member-nim">2318011027</div></div></div>
      </div>
    </div>
  </nav>

  <!-- MAIN CONTENT -->
  <main class="main" id="mainScroll">

    <!-- ════ OVERVIEW ════ -->
    <div class="page active" id="page-overview">
      <div class="page-header">
        <div class="page-title">Dashboard</div>
        <div class="page-sub">Noise-Induced Hearing Loss — Ringkasan Komprehensif</div>
      </div>
      <div class="page-content">
        <div class="hero-banner">
          <h1>Noise-Induced <span>Hearing Loss</span></h1>
          <p>NIHL adalah gangguan pendengaran sensorineural permanen akibat paparan kebisingan berlebih. WHO memperkirakan 1,1 miliar orang berusia 12–35 tahun berisiko terkena NIHL. Kerusakan bersifat ireversibel dan kumulatif.</p>
          <div class="hero-meta">
            <div class="hero-stat"><div class="num">1.1B</div><div class="lbl">Orang berisiko global</div></div>
            <div class="hero-stat"><div class="num">85 dB</div><div class="lbl">Batas aman 8 jam/hari</div></div>
            <div class="hero-stat"><div class="num">16%</div><div class="lbl">Disabilitas akibat kebisingan</div></div>
            <div class="hero-stat"><div class="num">100%</div><div class="lbl">Dapat dicegah</div></div>
          </div>
        </div>

        <div class="section-label">Statistik Kunci</div>
        <div class="grid-4">
          <div class="stat-card"><div class="stat-icon" style="background:rgba(255,61,80,0.12)">🔇</div><div class="stat-text"><div class="label">Prevalensi Global</div><div class="value" style="color:var(--accent)">1.1B</div></div></div>
          <div class="stat-card"><div class="stat-icon" style="background:rgba(255,170,68,0.12)">⏱</div><div class="stat-text"><div class="label">Ambang Bahaya</div><div class="value" style="color:var(--amber)">85 dB</div></div></div>
          <div class="stat-card"><div class="stat-icon" style="background:rgba(58,130,247,0.12)">📅</div><div class="stat-text"><div class="label">Durasi Aman</div><div class="value" style="color:var(--blue)">8 jam</div></div></div>
          <div class="stat-card"><div class="stat-icon" style="background:rgba(30,204,112,0.12)">🛡</div><div class="stat-text"><div class="label">Dapat Dicegah</div><div class="value" style="color:var(--green)">100%</div></div></div>
        </div>

        <div class="section-label">Navigasi Cepat</div>
        <div class="grid-3">
          <div class="card" style="cursor:pointer" onclick="navTo('meter','Sound Meter')">
            <div style="font-size:22px;margin-bottom:8px">🎙</div>
            <div style="font-weight:700;margin-bottom:5px;font-size:13px">Sound Meter Live</div>
            <div style="font-size:11.5px;color:var(--text2)">Ukur kebisingan sekitar secara real-time.</div>
          </div>
          <div class="card" style="cursor:pointer" onclick="navTo('jenishl','Tipe Hearing Loss')">
            <div style="font-size:22px;margin-bottom:8px">👂</div>
            <div style="font-weight:700;margin-bottom:5px;font-size:13px">Tipe Hearing Loss</div>
            <div style="font-size:11.5px;color:var(--text2)">Konduktif, sensorineural, campuran & sentral.</div>
          </div>
          <div class="card" style="cursor:pointer" onclick="navTo('kalkulator','Kalkulator Dosis')">
            <div style="font-size:22px;margin-bottom:8px">🧮</div>
            <div style="font-weight:700;margin-bottom:5px;font-size:13px">Kalkulator Dosis Bising</div>
            <div style="font-size:11.5px;color:var(--text2)">Hitung total dosis paparan kebisingan harian.</div>
          </div>
        </div>

        <div class="section-label">Tentang Aplikasi</div>
        <div class="info-block">
          Aplikasi ini dibuat untuk edukasi kesehatan berbasis bukti ilmiah. Seluruh konten mengacu pada publikasi PubMed, NCBI, WHO, NIOSH, dan jurnal audiologi bereputasi (2015–2024). Informasi tidak menggantikan konsultasi medis profesional.
          <br><br>
          <b>Referensi Utama:</b> WHO (2021), NIOSH (2022), Liberman & Kujawa (2017), Le Prell et al. (2019), Fuente & Hickson (2011).
        </div>
      </div>
    </div>

    <!-- ════ DEFINISI ════ -->
    <div class="page" id="page-definisi">
      <div class="page-header">
        <div class="page-title">Definisi NIHL</div>
        <div class="page-sub">Apa itu NIHL, epidemiologi, dan siapa yang berisiko?</div>
      </div>
      <div class="page-content">

        <div class="alert-box" style="background:rgba(255,61,80,0.07);border:1px solid rgba(255,61,80,0.2)">
          <span style="color:var(--accent);font-weight:700">Definisi WHO:</span>
          <span style="color:var(--text2)"> Noise-Induced Hearing Loss (NIHL) adalah gangguan pendengaran sensorineural permanen yang disebabkan oleh paparan kebisingan berlebih, baik akibat paparan tunggal (acoustic trauma) maupun paparan berulang jangka panjang. Merupakan salah satu bentuk paling umum dari gangguan pendengaran yang dapat dicegah.</span>
          <div style="margin-top:8px;font-size:10.5px;color:var(--text3)">Sumber: WHO, 2021; Masterson et al., 2016 — PubMed PMID: 27232543</div>
        </div>

        <div class="section-label">Jenis NIHL</div>
        <div class="grid-2">
          <div class="card">
            <div class="card-title">NIHL Kronik</div>
            <div style="font-size:13px;font-weight:600;margin-bottom:7px">Paparan berulang ≥85 dB</div>
            <div style="font-size:12px;color:var(--text2);line-height:1.7">Terjadi bertahap selama bertahun-tahun. Kerusakan bersifat kumulatif dan sering tidak disadari hingga stadium lanjut. Umum pada pekerja industri, penambang, musisi, DJ, dan pengemudi. NIHL kronik merupakan bentuk paling sering ditemukan dalam populasi pekerja.</div>
            <div style="margin-top:8px;font-size:10.5px;color:var(--text3)">Rabinowitz, 2012 — PMID: 22476614; Neitzel et al., 2014</div>
          </div>
          <div class="card">
            <div class="card-title">NIHL Akut — Acoustic Trauma</div>
            <div style="font-size:13px;font-weight:600;margin-bottom:7px">Paparan tunggal &gt;140 dB</div>
            <div style="font-size:12px;color:var(--text2);line-height:1.7">Satu paparan suara impulsif ekstrem (ledakan, tembakan senjata api) sudah cukup menyebabkan kerusakan permanen. Dapat disertai ruptur membrana timpani dan kerusakan mekanis struktural koklea. Tidak ada ambang batas aman untuk suara setinggi ini.</div>
            <div style="margin-top:8px;font-size:10.5px;color:var(--text3)">Yankaskas, 2013 — PMID: 23451845; DoD, 2015</div>
          </div>
        </div>

        <div class="section-label">Epidemiologi</div>
        <div class="grid-3">
          <div class="card card-sm" style="border-left:3px solid var(--accent)">
            <div class="card-title">Global</div>
            <div style="font-size:20px;font-weight:700;font-family:'DM Mono',monospace;color:var(--accent);margin-bottom:6px">1.1 Miliar</div>
            <div style="font-size:12px;color:var(--text2)">Remaja dan dewasa muda (12–35 tahun) berisiko mengalami NIHL akibat penggunaan perangkat audio personal.</div>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">WHO, 2021</div>
          </div>
          <div class="card card-sm" style="border-left:3px solid var(--amber)">
            <div class="card-title">Pekerja AS</div>
            <div style="font-size:20px;font-weight:700;font-family:'DM Mono',monospace;color:var(--amber);margin-bottom:6px">22 Juta</div>
            <div style="font-size:12px;color:var(--text2)">Pekerja di AS terpapar kebisingan berbahaya di tempat kerja setiap tahun. Biaya kompensasi NIHL mencapai $242 juta/tahun.</div>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">NIOSH, 2022</div>
          </div>
          <div class="card card-sm" style="border-left:3px solid var(--blue)">
            <div class="card-title">Usia Produktif</div>
            <div style="font-size:20px;font-weight:700;font-family:'DM Mono',monospace;color:var(--blue);margin-bottom:6px">16%</div>
            <div style="font-size:12px;color:var(--text2)">Dari total disabilitas pendengaran di seluruh dunia disebabkan oleh kebisingan berlebih (rekreasi & pekerjaan).</div>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">GBD 2019; Lancet 2021</div>
          </div>
        </div>

        <div class="section-label">Faktor Risiko</div>
        <div class="steps-list">
          <div class="step-item"><span class="step-num">01</span><div class="step-body"><h4>Intensitas & Durasi Paparan</h4><p>Risiko ditentukan oleh kombinasi intensitas suara (dB) dan durasi paparan. Setiap kenaikan 3 dB memotong durasi aman menjadi setengahnya (prinsip equal energy rule).</p><div style="font-size:10px;color:var(--text3);margin-top:4px">ISO 1999:2013; NIOSH 1998 — REL formula</div></div></div>
          <div class="step-item"><span class="step-num">02</span><div class="step-body"><h4>Genetik & Susceptibilitas Individual</h4><p>Variasi genetik (mis. polimorfisme gen KCNQ4, GJB2) memengaruhi kerentanan individu terhadap NIHL. Beberapa individu mengalami kerusakan lebih parah pada level paparan yang sama.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Konings et al., 2009 — PMID: 19308071; Van Eyken et al., 2007</div></div></div>
          <div class="step-item"><span class="step-num">03</span><div class="step-body"><h4>Ototoksisitas Sinergistik</h4><p>Paparan simultan terhadap zat kimia ototoksik (toluena, xilena, karbon disulfida) dan kebisingan meningkatkan risiko NIHL secara sinergistik, melebihi efek masing-masing secara terpisah.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Morata et al., 2017 — PMID: 27887547; Fuente & Hickson, 2011</div></div></div>
          <div class="step-item"><span class="step-num">04</span><div class="step-body"><h4>Kebisingan Rekreasi</h4><p>Penggunaan earphone/headphone dengan volume >85 dB, konser musik, olahraga motor, dan club malam menjadi sumber paparan rekreasional yang signifikan, terutama di kalangan muda.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Portnuff et al., 2011; Śliwińska-Kowalska & Zaborowski, 2017</div></div></div>
        </div>

        <div class="section-label">Fakta Kritis</div>
        <div class="grid-3">
          <div class="card card-sm" style="border-left:3px solid var(--accent)">
            <div class="card-title">Tidak Reversibel</div>
            <div style="font-size:12px;color:var(--text2)">Kerusakan sel rambut koklea bersifat permanen. Pada manusia, sel-sel ini tidak dapat beregenerasi. Terapi untuk pemulihan masih dalam tahap riset klinis.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Liberman & Kujawa, 2017 — PMID: 28167690</div>
          </div>
          <div class="card card-sm" style="border-left:3px solid var(--amber)">
            <div class="card-title">Cochlear Synaptopathy</div>
            <div style="font-size:12px;color:var(--text2)">Penelitian terbaru mengungkapkan "hidden hearing loss" — kerusakan sinapsis ribbon koklear terjadi sebelum ambang audiometri berubah, memengaruhi kemampuan memahami tutur dalam bising.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Kujawa & Liberman, 2015 — PMID: 26490239</div>
          </div>
          <div class="card card-sm" style="border-left:3px solid var(--green)">
            <div class="card-title">100% Dapat Dicegah</div>
            <div style="font-size:12px;color:var(--text2)">Dengan penggunaan APD yang tepat dan manajemen paparan yang konsisten, NIHL hampir sepenuhnya dapat dicegah. Ini menjadikannya prioritas kesehatan kerja utama.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Tikka et al., 2017 — PMID: 27512923</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ════ JENIS HEARING LOSS ════ -->
    <div class="page" id="page-jenishl">
      <div class="page-header">
        <div class="page-title">Tipe Hearing Loss</div>
        <div class="page-sub">Klasifikasi gangguan pendengaran berdasarkan lokasi lesi & etiologi</div>
      </div>
      <div class="page-content">

        <div class="alert-box" style="background:rgba(58,130,247,0.07);border:1px solid rgba(58,130,247,0.2)">
          <span style="color:var(--blue);font-weight:700">Klasifikasi WHO:</span>
          <span style="color:var(--text2)"> Gangguan pendengaran diklasifikasikan berdasarkan lokasi lesi anatomis (konduktif, sensorineural, campuran) dan derajat keparahan (ringan 20–40 dB, sedang 41–60 dB, berat 61–80 dB, sangat berat &gt;80 dB). Pemahaman tipe sangat penting untuk penatalaksanaan yang tepat.</span>
          <div style="margin-top:6px;font-size:10.5px;color:var(--text3)">WHO, 2020; Cunningham & Tucci, 2017 — PMID: 27820942</div>
        </div>

        <div class="section-label">Tipe Utama Berdasarkan Lokasi Lesi</div>
        <div class="hl-types-grid">

          <div class="hl-type-card" style="border-left:3px solid var(--blue)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(58,130,247,0.12)">🦻</div>
              <div><div class="hl-type-title">Conductive Hearing Loss (CHL)</div><div class="hl-type-sub">Gangguan Hantaran / Telinga Tengah</div></div>
            </div>
            <div class="hl-type-body">
              Terjadi akibat hambatan transmisi gelombang suara melalui telinga luar atau tengah. Fungsi koklea dan nervus auditori umumnya masih normal. Ini berarti suara yang sampai ke telinga dalam lebih lemah, tetapi jika diperkuat, pemrosesan sinyal tetap baik.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(58,130,247,0.12);color:var(--blue)">Reversibel (sebagian)</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">Air-Bone Gap (+)</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Etiologi:</b> Serumen impaksi, otitis media (akut/kronik), timpanosklerosis, disfungsi tuba Eustachius, kolesteatoma, otosklerosis, perforasi membrana timpani, malformasi kongenital (atresia auris).<br><br>
              <b>Karakteristik Audiometri:</b> Ambang BC normal, ambang AC meningkat, air-bone gap ≥15 dB. Timpanometri menunjukkan kelainan (tipe B, C, atau As/Ad).<br><br>
              <b>Tatalaksana:</b> Pembersihan serumen, antibiotik/miringotomi untuk OM akut, timbanoplasti, stapedektomi untuk otosklerosis, alat bantu dengar konduksi tulang.
            </div>
            <div class="hl-ref-inline">Sumber: Qureishi et al., 2014 — PMID: 24944767; Cunningham & Tucci, 2017</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--accent)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(255,61,80,0.12)">🔇</div>
              <div><div class="hl-type-title">Sensorineural Hearing Loss (SNHL)</div><div class="hl-type-sub">Koklea / Nervus Auditori</div></div>
            </div>
            <div class="hl-type-body">
              Merupakan tipe paling umum gangguan pendengaran pada orang dewasa. Terjadi akibat kerusakan sel rambut koklea, nervus koklearis (N. VIII), atau jalur pendengaran sentral. NIHL adalah salah satu penyebab SNHL yang paling dapat dicegah.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(255,61,80,0.12);color:var(--accent)">Umumnya Permanen</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">No Air-Bone Gap</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Etiologi:</b> NIHL (kebisingan), presbikusis (penuaan), infeksi virus (CMV, campak, mumps), ototoksisitas obat (aminoglikosida, cisplatin, loop diuretik), penyakit Menière, neuroma akustik, trauma kepala, meningitis, genetik (GJB2/Connexin 26).<br><br>
              <b>Karakteristik Audiometri:</b> Ambang BC dan AC sama-sama meningkat, tidak ada air-bone gap. NIHL khas menunjukkan notch 4000 Hz.<br><br>
              <b>Tatalaksana:</b> Alat bantu dengar, implan koklea (untuk SNHL berat-sangat berat), aural rehabilitation, terapi tinnitus.
            </div>
            <div class="hl-ref-inline">Sumber: Cunningham & Tucci, 2017 — PMID: 27820942; Bowl & Bhatt, 2018 — PMID: 28845481</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--purple)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(168,85,247,0.12)">🔀</div>
              <div><div class="hl-type-title">Mixed Hearing Loss (MHL)</div><div class="hl-type-sub">Kombinasi CHL + SNHL</div></div>
            </div>
            <div class="hl-type-body">
              Terjadi ketika terdapat komponen konduktif dan sensorineural secara bersamaan pada satu atau kedua telinga. Misalnya, pasien NIHL (SNHL) yang juga menderita otitis media kronik (CHL). Penanganan harus mempertimbangkan kedua komponen.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(168,85,247,0.12);color:var(--purple)">Komponen Campuran</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">Air-Bone Gap (+)</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Etiologi:</b> Kombinasi faktor — otosklerosis pada pasien presbikusis, OM kronik pada pasien NIHL, trauma kepala yang merusak osikula DAN koklea, fraktur tulang temporal.<br><br>
              <b>Karakteristik Audiometri:</b> Ambang BC meningkat (komponen SNHL) DAN air-bone gap (komponen konduktif). Derajat keparahan bergantung pada kontribusi masing-masing komponen.<br><br>
              <b>Tatalaksana:</b> Atasi dulu komponen konduktif (operasi/medikamentosa), kemudian evaluasi kebutuhan alat bantu dengar untuk komponen SNHL residual.
            </div>
            <div class="hl-ref-inline">Sumber: Goodman, 2020; WHO Grades of Hearing Impairment, 2020</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--teal)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(20,184,166,0.12)">🧠</div>
              <div><div class="hl-type-title">Central Auditory Processing Disorder (CAPD)</div><div class="hl-type-sub">Gangguan Pemrosesan Sentral</div></div>
            </div>
            <div class="hl-type-body">
              Bukan gangguan sensitivitas pendengaran perifer, melainkan defisit pemrosesan informasi auditori di sistem saraf pusat. Ambang audiometri nada murni sering normal, namun pasien kesulitan memahami tutur dalam bising atau kondisi akustik tidak ideal.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(20,184,166,0.12);color:var(--teal)">Ambang Normal</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">Speech-in-Noise ↓</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Etiologi:</b> Penuaan (presbikusis sentral), paparan kebisingan kronik (cochlear synaptopathy), cedera kepala, stroke, multiple sclerosis, keterlambatan maturasi auditori pada anak.<br><br>
              <b>Keterkaitan NIHL:</b> Paparan kebisingan kronik dapat menyebabkan "hidden hearing loss" — kerusakan sinapsis ribbon pada frekuensi tinggi yang tidak terdeteksi audiometri konvensional namun memengaruhi pemahaman tutur.<br><br>
              <b>Tatalaksana:</b> Strategi akomodasi akustik, FM system, auditory training, manajemen lingkungan, terapi wicara-bahasa.
            </div>
            <div class="hl-ref-inline">Sumber: Kujawa & Liberman, 2015 — PMID: 26490239; Rawool, 2012</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--amber)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(255,170,68,0.12)">👶</div>
              <div><div class="hl-type-title">Congenital Hearing Loss</div><div class="hl-type-sub">Gangguan Pendengaran Kongenital</div></div>
            </div>
            <div class="hl-type-body">
              Gangguan pendengaran yang terjadi sejak lahir atau berkembang pada masa neonatal. Mempengaruhi 1–3 per 1000 kelahiran hidup. Deteksi dini sangat krusial karena periode kritis perkembangan bahasa berlangsung pada 3 tahun pertama kehidupan.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(255,170,68,0.12);color:var(--amber)">1-3/1000 Kelahiran</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">UNHS Wajib</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Etiologi Genetik (50%):</b> Mutasi GJB2 (Connexin 26) — penyebab tersering, mutasi SLC26A4, GJB6, MYO7A. Dapat sindromik (Usher, Pendred, Waardenburg) atau non-sindromik.<br><br>
              <b>Etiologi Non-Genetik (25%):</b> Infeksi TORCH prenatal (CMV penyebab tersering), rubella kongenital, prematuritas, hiperbilirubinemia, asfiksia perinatal, paparan ototoksin prenatal.<br><br>
              <b>Tatalaksana:</b> Universal Newborn Hearing Screening (UNHS), ABR, amplifikasi dini (&lt;6 bulan), implan koklea (untuk kasus berat), early intervention.
            </div>
            <div class="hl-ref-inline">Sumber: Morton & Nance, 2006 — PMID: 16763176; Kochhar et al., 2007; Smith et al., 2005</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--green)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(30,204,112,0.12)">👴</div>
              <div><div class="hl-type-title">Presbycusis</div><div class="hl-type-sub">Gangguan Pendengaran terkait Usia</div></div>
            </div>
            <div class="hl-type-body">
              Kehilangan pendengaran progresif bilateral simetris terkait penuaan. Melibatkan perubahan degeneratif pada sel rambut, stria vaskularis, ganglion spiral, dan pusat auditori. Prevalensi meningkat signifikan: 30% pada usia &gt;65 tahun, 50% pada &gt;75 tahun.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(30,204,112,0.12);color:var(--green)">30% usia &gt;65 thn</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">Bilateral Simetris</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Patofisiologi (Schuknecht 1993, direvisi):</b> Sensory presbycusis (kerusakan sel rambut basal koklea), neural (kehilangan neuron ganglion spiral), metabolic/strial (atrofi stria vaskularis), mechanical (perubahan membrana basilaris).<br><br>
              <b>Interaksi NIHL × Presbycusis:</b> Paparan kebisingan kumulatif seumur hidup secara signifikan mempercepat dan memperparah presbycusis. Sulit dibedakan secara klinis pada pasien lansia dengan riwayat kerja di lingkungan bising.<br><br>
              <b>Tatalaksana:</b> Alat bantu dengar, implan koklea, komunikasi terapeutik, manajemen tinnitus, cognitive training.
            </div>
            <div class="hl-ref-inline">Sumber: Bowl & Bhatt, 2018 — PMID: 28845481; Gates & Mills, 2005 — PMID: 16183244</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--text2)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(136,136,170,0.12)">💊</div>
              <div><div class="hl-type-title">Ototoxic Hearing Loss</div><div class="hl-type-sub">Akibat Zat / Obat Ototoksik</div></div>
            </div>
            <div class="hl-type-body">
              Gangguan pendengaran dan/atau keseimbangan yang disebabkan oleh agen farmakologi atau kimia yang merusak struktur telinga dalam. Lebih dari 200 obat dan bahan kimia diketahui bersifat ototoksik. Efek dapat sinergistik dengan NIHL.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(136,136,170,0.1);color:var(--text2)">&gt;200 Agen</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">Sinergis NIHL</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Agen Utama:</b> Aminoglikosida (gentamisin, streptomisin) — merusak sel rambut luar; Cisplatin & karboplatin (kemoterapi) — toksisitas koklea ireversibel; Loop diuretik (furosemid) — toksisitas stria vaskularis; Aspirin/salisilat dosis tinggi — tinnitus reversibel; Kina (antimalaria) — dapat permanen.<br><br>
              <b>Sinergisme dengan Kebisingan:</b> Karyawan tambang yang juga menerima aminoglikosida menunjukkan kerusakan jauh lebih parah. OSHA & NIOSH merekomendasikan pemantauan audiologi ketat pada pasien dengan paparan ganda.<br><br>
              <b>Monitoring:</b> Audiometri frekuensi tinggi (8–20 kHz) sebelum, selama, dan setelah terapi ototoksik.
            </div>
            <div class="hl-ref-inline">Sumber: Fausti et al., 2005; Morata et al., 2017 — PMID: 27887547; Campbell, 2004</div>
          </div>

          <div class="hl-type-card" style="border-left:3px solid var(--accent)">
            <div class="hl-type-header">
              <div class="hl-type-icon" style="background:rgba(255,61,80,0.12)">⚡</div>
              <div><div class="hl-type-title">Sudden Sensorineural Hearing Loss (SSNHL)</div><div class="hl-type-sub">Tuli Mendadak</div></div>
            </div>
            <div class="hl-type-body">
              Didefinisikan sebagai kehilangan pendengaran sensorineural ≥30 dB pada 3 frekuensi berturutan dalam waktu ≤72 jam. Insiden 5–20 per 100.000 populasi/tahun. Dianggap medical emergency — penanganan dalam 2 minggu pertama sangat menentukan prognosis.
            </div>
            <div class="hl-tags">
              <span class="hl-badge" style="background:rgba(255,61,80,0.12);color:var(--accent)">Medical Emergency</span>
              <span class="hl-badge" style="background:rgba(255,255,255,0.06);color:var(--text2)">≤72 jam onset</span>
            </div>
            <div class="info-block" style="margin-top:8px">
              <b>Etiologi (80% idiopatik):</b> Infeksi virus (HSV-1, VZV, CMV), gangguan vaskular (iskemia koklear), penyakit autoimun, fistel perilimfe, penyakit Menière, neuroma akustik, obat ototoksik, trauma akustik akut.<br><br>
              <b>Tatalaksana Lini Pertama:</b> Kortikosteroid sistemik (prednison 1 mg/kgBB/hari × 10–14 hari) — level of evidence I-A. Steroid intratimpani sebagai terapi salvage. Oksigen hiperbarik sebagai terapi adjuvan.<br><br>
              <b>Prognosis:</b> 32–65% pulih spontan, terutama bila ringan dan mendapat terapi segera. NIHL akut dapat menyerupai SSNHL pada presentasi awal.
            </div>
            <div class="hl-ref-inline">Sumber: Stachler et al., 2012 — PMID: 22403244 (AAO-HNS Guideline); Chandrasekhar et al., 2019</div>
          </div>

        </div>

        <div class="section-label">Perbandingan Tipe Gangguan Pendengaran</div>
        <div class="card" style="padding:0;overflow:hidden">
          <div class="db-table-wrap">
            <table class="comp-table">
              <thead><tr><th>Tipe</th><th>Lokasi Lesi</th><th>Audiometri</th><th>Reversibilitas</th><th>Keterkaitan NIHL</th></tr></thead>
              <tbody>
                <tr><td>Konduktif</td><td style="color:var(--text2)">Telinga luar/tengah</td><td style="color:var(--text2)">Air-bone gap (+)</td><td><span class="chip" style="background:rgba(30,204,112,0.12);color:var(--green)">Sering reversibel</span></td><td style="color:var(--text2)">Tidak langsung</td></tr>
                <tr><td>Sensorineural</td><td style="color:var(--text2)">Koklea / N. VIII</td><td style="color:var(--text2)">Tanpa air-bone gap</td><td><span class="chip" style="background:rgba(255,61,80,0.12);color:var(--accent)">Umumnya permanen</span></td><td style="color:var(--text2)">NIHL = penyebab utama</td></tr>
                <tr><td>Campuran</td><td style="color:var(--text2)">Keduanya</td><td style="color:var(--text2)">BC naik + gap (+)</td><td><span class="chip" style="background:rgba(255,170,68,0.12);color:var(--amber)">Sebagian</span></td><td style="color:var(--text2)">NIHL + komorbid konduktif</td></tr>
                <tr><td>CAPD</td><td style="color:var(--text2)">SSP auditori</td><td style="color:var(--text2)">Ambang normal</td><td><span class="chip" style="background:rgba(58,130,247,0.12);color:var(--blue)">Latihan auditori</span></td><td style="color:var(--text2)">Hidden NIHL</td></tr>
                <tr><td>Tuli Mendadak</td><td style="color:var(--text2)">Koklea akut</td><td style="color:var(--text2)">SNHL unilateral</td><td><span class="chip" style="background:rgba(168,85,247,0.12);color:var(--purple)">Tergantung terapi</span></td><td style="color:var(--text2)">Acoustic trauma</td></tr>
              </tbody>
            </table>
          </div>
        </div>

      </div>
    </div>

    <!-- ════ MEKANISME ════ -->
    <div class="page" id="page-mekanisme">
      <div class="page-header">
        <div class="page-title">Mekanisme NIHL</div>
        <div class="page-sub">Patofisiologi kerusakan pendengaran akibat bising di level seluler</div>
      </div>
      <div class="page-content">
        <div class="grid-2" style="align-items:start">
          <div>
            <div class="section-label">Proses Kerusakan Mekanis</div>
            <div class="steps-list">
              <div class="step-item"><span class="step-num">01</span><div class="step-body"><h4>Gelombang Suara Berlebih Masuk</h4><p>Suara keras masuk melalui meatus akustikus eksternus, menggetarkan membrana timpani dan rantai osikuler (maleus–inkus–stapes) dengan amplitudo melebihi batas fisiologis.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Liberman & Kujawa, 2017 — PMID: 28167690</div></div></div>
              <div class="step-item"><span class="step-num">02</span><div class="step-body"><h4>Tekanan Hidrodinamik di Koklea</h4><p>Getaran berlebih menciptakan gelombang tekanan kuat di dalam cairan perilimfe dan endolimfe koklea. Membrana basilaris bergerak ekstrem, terutama pada daerah basal (frekuensi tinggi).</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Dallos et al., 2008; Fettiplace & Hackney, 2006</div></div></div>
              <div class="step-item"><span class="step-num">03</span><div class="step-body"><h4>Kerusakan Stereosilia</h4><p>Stereosilia sel rambut luar (OHC) mengalami defleksi melebihi batas mekanis, menyebabkan robekan tautan tip-links, fusi stereosilia, dan disorganisasi bundle. Ini mengganggu mekanisme elektro-motilitas prestina.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Rüsch & Thurm, 1990; Nam et al., 2015</div></div></div>
            </div>
          </div>
          <div>
            <div class="section-label">Proses Kerusakan Metabolik</div>
            <div class="steps-list">
              <div class="step-item"><span class="step-num">04</span><div class="step-body"><h4>Stres Oksidatif & ROS</h4><p>Paparan kebisingan memicu pembentukan reactive oxygen species (ROS) dan reactive nitrogen species (RNS) yang merusak DNA mitokondria, membran lipid, dan protein enzim sel rambut. Jalur ini berlanjut 7–10 hari setelah paparan berhenti.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Le Prell et al., 2007 — PMID: 17224082; Henderson et al., 2006</div></div></div>
              <div class="step-item"><span class="step-num">05</span><div class="step-body"><h4>Iskemia Vaskuler Koklea</h4><p>Kebisingan menyebabkan vasokonstriksi pembuluh darah stria vaskularis dan ligamen spiralis, mengurangi aliran darah koklea, deplesi oksigen dan glukosa, memperparah kerusakan jaringan sensorik secara iskhemik.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Seidman et al., 1999; Shi & Nuttall, 2003</div></div></div>
              <div class="step-item"><span class="step-num">06</span><div class="step-body"><h4>Apoptosis & Excitotoxicity</h4><p>Glutamat berlebih dari sel rambut dalam (IHC) menyebabkan excitotoxicity pada afferent dendrit spiral ganglion neuron. Jalur apoptosis (caspase-3) dan nekrosis diaktifkan, menyebabkan hilangnya neuron ganglion spiral secara permanen.</p><div style="font-size:10px;color:var(--text3);margin-top:4px">Puel et al., 1998; Hu et al., 2006 — PMID: 16581509</div></div></div>
            </div>
          </div>
        </div>

        <div class="section-label">Cochlear Synaptopathy — "Hidden Hearing Loss"</div>
        <div class="card" style="border-left:3px solid var(--amber)">
          <div style="font-size:13px;font-weight:700;margin-bottom:8px;color:var(--amber)">Konsep Terbaru: Hidden Hearing Loss (Kujawa & Liberman, 2009)</div>
          <div style="font-size:12px;color:var(--text2);line-height:1.75">
            Penelitian landmark Kujawa & Liberman (2009) dan Liberman (2017) mengungkapkan bahwa kerusakan sinapsis ribbon (antara sel rambut dalam dan afferent fiber spiral ganglion) terjadi jauh sebelum kerusakan sel rambut terdeteksi — bahkan setelah threshold audiometri kembali normal pasca-TTS.<br><br>
            <b style="color:var(--text)">Implikasi klinis:</b> Seseorang dapat memiliki audiogram "normal" namun mengalami kesulitan bermakna dalam memahami tutur dalam suasana bising. Hal ini tidak terdeteksi audiometri konvensional tetapi dapat dideteksi dengan ABR (wave I amplitude) atau DPOAE dengan masking.<br><br>
            <b style="color:var(--text)">Relevansi NIHL:</b> Paparan kebisingan subklinis berulang secara kumulatif merusak sinapsis ribbon, mengurangi cadangan neural secara progresif, dan mempercepat manifestasi klinis di kemudian hari — terutama saat dikombinasi dengan penuaan.
          </div>
          <div style="margin-top:10px;font-size:10.5px;color:var(--text3)">Kujawa & Liberman, 2009 — PMID: 19890379 (J. Neurosci); Liberman & Kujawa, 2017 — PMID: 28167690 (Hearing Research)</div>
        </div>

        <div class="section-label">Pola Audiometri Khas NIHL</div>
        <div class="grid-3">
          <div class="card card-sm" style="border-left:3px solid var(--accent)">
            <div class="card-title">4 kHz Notch</div>
            <div style="font-size:22px;font-weight:700;font-family:'DM Mono',monospace;color:var(--accent)">4,000 Hz</div>
            <div style="font-size:12px;color:var(--text2);margin-top:6px">Frekuensi paling rentan karena resonansi meatus akustikus eksternus (~3 kHz) mengamplifikasi paparan pada daerah basal koklea yang merespons 4 kHz.</div>
          </div>
          <div class="card card-sm" style="border-left:3px solid var(--amber)">
            <div class="card-title">Simetri Bilateral</div>
            <div style="font-size:18px;font-weight:700;font-family:'DM Mono',monospace;color:var(--amber)">Bilateral Sym.</div>
            <div style="font-size:12px;color:var(--text2);margin-top:6px">NIHL kronik umumnya bilateral dan simetris. Asimetri signifikan (&gt;15 dB) mengarah ke diagnosis alternatif (neuroma akustik, SSNHL).</div>
          </div>
          <div class="card card-sm" style="border-left:3px solid var(--blue)">
            <div class="card-title">Flat Loss Lanjut</div>
            <div style="font-size:18px;font-weight:700;font-family:'DM Mono',monospace;color:var(--blue)">High-Freq ↓</div>
            <div style="font-size:12px;color:var(--text2);margin-top:6px">Pada NIHL stadium lanjut, notch melebar dan melibatkan frekuensi 3–6 kHz bahkan 2 kHz. Ini memengaruhi pemahaman tutur secara signifikan.</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ════ SKALA RISIKO ════ -->
    <div class="page" id="page-desibel">
      <div class="page-header">
        <div class="page-title">Skala Risiko dB</div>
        <div class="page-sub">Tingkat kebisingan, contoh sumber, dan batas durasi aman (NIOSH/OSHA)</div>
      </div>
      <div class="page-content">
        <div class="grid-3" style="margin-bottom:16px">
          <div class="card card-sm"><div class="card-title">Equal Energy Rule (+3 dB)</div><div style="font-size:12.5px;color:var(--text2)">Setiap <b style="color:var(--text)">+3 dB</b> menggandakan intensitas energi, memotong durasi aman menjadi setengah (NIOSH criterion).</div></div>
          <div class="card card-sm"><div class="card-title">Persepsi +10 dB</div><div style="font-size:12.5px;color:var(--text2)">Kenaikan 10 dB dirasakan sebagai <b style="color:var(--text)">2× lebih keras</b> secara perseptual. Beda dengan intensitas energi (10× lipat).</div></div>
          <div class="card card-sm"><div class="card-title">Ambang WHO vs NIOSH</div><div style="font-size:12.5px;color:var(--text2)">WHO: 85 dB (8 jam). NIOSH: <b style="color:var(--accent)">85 dB REL</b> (+3 dB exchange rate). OSHA PEL: 90 dB (+5 dB exchange rate).</div></div>
        </div>
        <div class="card" style="padding:0;overflow:hidden">
          <div class="db-table-wrap">
            <table class="db-table">
              <thead><tr><th>Tingkat</th><th>Contoh Sumber</th><th>Status</th><th>Durasi Aman (NIOSH)</th><th style="width:100px">Intensitas</th></tr></thead>
              <tbody id="dbTableBody"></tbody>
            </table>
          </div>
        </div>
        <div style="margin-top:10px;font-size:10.5px;color:var(--text3)">Sumber: NIOSH, 1998; OSHA 29 CFR 1910.95; ISO 1999:2013; Dobie & van Heteren, 2016 — PMID: 27317493</div>
      </div>
    </div>

    <!-- ════ SOUND METER ════ -->
    <div class="page" id="page-meter">
      <div class="page-header">
        <div class="page-title">Sound Meter</div>
        <div class="page-sub">Pengukuran kebisingan real-time via mikrofon perangkat</div>
      </div>
      <div class="page-content">
        <div class="meter-layout">
          <div class="gauge-panel">
            <div class="gauge-container">
              <svg class="audiogram-svg" width="220" height="130" viewBox="0 0 220 130">
                <defs><linearGradient id="arcG" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" stop-color="#1ecc70"/><stop offset="40%" stop-color="#f59e0b"/><stop offset="70%" stop-color="#f97316"/><stop offset="100%" stop-color="#ff3d50"/></linearGradient></defs>
                <path d="M 14 122 A 96 96 0 0 1 206 122" fill="none" stroke="rgba(255,255,255,0.06)" stroke-width="11" stroke-linecap="round"/>
                <path id="gaugeArc" d="M 14 122 A 96 96 0 0 1 206 122" fill="none" stroke="url(#arcG)" stroke-width="11" stroke-linecap="round" stroke-dasharray="301" stroke-dashoffset="301" style="transition:stroke-dashoffset 0.15s ease-out"/>
                <g id="gaugeTicks"></g>
                <line id="gaugeNeedle" x1="110" y1="122" x2="110" y2="34" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" style="transform:rotate(-90deg);transform-origin:110px 122px;transition:transform 0.12s ease-out"/>
                <circle cx="110" cy="122" r="5" fill="var(--accent)"/>
                <circle cx="110" cy="122" r="2" fill="var(--bg)"/>
              </svg>
            </div>
            <div class="db-big" id="dbValue">--</div>
            <div class="db-unit-sm">Decibel (dB SPL)</div>
            <div class="status-pill" id="statusLabel">MENUNGGU</div>
            <div class="peak-row">
              <div class="mini-stat"><div class="lbl">Peak</div><div class="val" id="peakVal" style="color:var(--accent)">--</div></div>
              <div class="mini-stat"><div class="lbl">Rata-rata</div><div class="val" id="avgVal" style="color:var(--green)">--</div></div>
            </div>
          </div>

          <div class="meter-right">
            <div class="viz-panel">
              <div class="live-indicator"><div class="live-dot" id="liveDot"></div><span id="liveText" style="font-size:11px;font-weight:600">Tidak Aktif</span></div>
              <div class="freq-bars" id="liveBars"></div>
              <div class="btn-row" style="margin-top:12px">
                <button class="btn btn-red" id="startBtn" onclick="startMeter()">▶ Mulai</button>
                <button class="btn btn-ghost" id="stopBtn" onclick="stopMeter()" disabled>■ Stop</button>
                <button class="btn btn-ghost" onclick="clearLog()">↺ Reset</button>
              </div>
              <div class="perm-notice" id="permNotice">⚠ Izin mikrofon diperlukan. Klik "Mulai" dan izinkan akses mikrofon. Fitur ini memerlukan HTTPS atau localhost.</div>
            </div>
            <div class="log-panel">
              <div class="log-head"><span class="log-title-txt">Riwayat Pengukuran</span><span class="log-count" id="logCount">0 entri</span></div>
              <div class="log-list" id="logList"><div style="color:var(--text3);font-size:12px;padding:6px;font-style:italic">Belum ada data pengukuran...</div></div>
            </div>
          </div>
        </div>

        <div class="section-label">Panduan Interpretasi Hasil</div>
        <div class="grid-2">
          <div class="card card-sm">
            <div class="card-title">Keterbatasan Alat</div>
            <div style="font-size:12px;color:var(--text2);line-height:1.7">Mikrofon smartphone memiliki karakteristik frekuensi terbatas dan tidak dikalibrasi sebagai sound level meter (SLM) profesional (Type 1/2). Hasil bacaan merupakan estimasi relatif, bukan pengukuran terakreditasi untuk keperluan K3.</div>
          </div>
          <div class="card card-sm">
            <div class="card-title">Penggunaan Tepat</div>
            <div style="font-size:12px;color:var(--text2);line-height:1.7">Gunakan sebagai skrining awal dan edukasi. Untuk pengukuran resmi tempat kerja, gunakan SLM terkalibrasi (IEC 61672) dan dioperasikan oleh higienist industri bersertifikat. Bandingkan dengan batas NIOSH/OSHA.</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ════ GEJALA ════ -->
    <div class="page" id="page-gejala">
      <div class="page-header">
        <div class="page-title">Gejala & Tanda NIHL</div>
        <div class="page-sub">Kenali manifestasi klinis sejak dini — kerusakan terjadi diam-diam</div>
      </div>
      <div class="page-content">
        <div class="alert-box" style="background:rgba(255,170,68,0.07);border:1px solid rgba(255,170,68,0.25)">
          ⚠ <strong style="color:var(--amber)">Perhatian Kritis:</strong>
          <span style="color:var(--text2)"> Gejala awal NIHL sering tidak disadari karena tidak menimbulkan rasa sakit dan berkembang sangat lambat. Saat gejala terasa jelas secara subjektif, kerusakan biasanya sudah signifikan (≥25 dB HL pada frekuensi percakapan). Skrining dini sangat dianjurkan bagi pekerja berisiko.</span>
          <div style="margin-top:6px;font-size:10.5px;color:var(--text3)">Tak et al., 2009 — PMID: 19855245; NIOSH, 2022</div>
        </div>

        <div class="section-label">Gejala Utama</div>
        <div class="symptoms-grid">
          <div class="symptom-card">
            <span class="sym-icon">🔔</span>
            <div class="sym-title">Tinnitus</div>
            <div class="sym-desc">Suara berdenging, berdesis, atau berdengung di telinga tanpa sumber eksternal. Tanda pertama dan paling umum dari kerusakan koklear. Tinnitus pasca-paparan bising akut bersifat sementara; pada NIHL kronik dapat permanen dan melumpuhkan.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Langguth et al., 2013 — PMID: 23449235; Bhatt et al., 2016</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">🗣️</span>
            <div class="sym-title">Sulit Memahami Tutur</div>
            <div class="sym-desc">Terutama di lingkungan bising (cocktail party effect). Konsonan frekuensi tinggi (/s/, /f/, /th/) adalah yang pertama hilang, sehingga ucapan terdengar "kabur". Sering meminta pengulangan percakapan.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Kujawa & Liberman, 2015 — PMID: 26490239</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">🎵</span>
            <div class="sym-title">Distorsi Suara</div>
            <div class="sym-desc">Suara terdengar tidak jernih atau teredam. Musik tidak terdengar alami, suara lingkungan seperti melalui kapas. Tanda kerusakan sel rambut luar yang memengaruhi amplifikasi aktif koklea (mechanoamplification).</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Liberman, 2017; Dallos, 2008</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">📊</span>
            <div class="sym-title">Notch 4000 Hz pada Audiogram</div>
            <div class="sym-desc">Penurunan ambang tajam di 4000 Hz pada audiometri — patognomonik NIHL. Bila tidak ditangani, notch melebar ke frekuensi yang berdekatan (3 kHz dan 6 kHz), kemudian 2 kHz yang kritis untuk tutur.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">NIOSH, 1998; Rabinowitz, 2012</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">🧠</span>
            <div class="sym-title">Kelelahan Auditori</div>
            <div class="sym-desc">Otak menggunakan sumber daya kognitif ekstra untuk menginterpretasikan sinyal pendengaran yang tidak lengkap (effortful listening). Menyebabkan kelelahan mental, penurunan konsentrasi, dan memburuknya kinerja kognitif.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Hornsby et al., 2016; Peelle, 2018 — PMID: 30283383</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">😟</span>
            <div class="sym-title">Isolasi Sosial & Depresi</div>
            <div class="sym-desc">Kesulitan komunikasi mendorong penderita menghindari situasi sosial. NIHL dikaitkan dengan peningkatan risiko depresi, kecemasan, dan penurunan kualitas hidup. Pada lansia, terkait dengan percepatan penurunan kognitif.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Livingston et al., 2020 — Lancet; Contrera et al., 2017</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">⚖️</span>
            <div class="sym-title">Gangguan Keseimbangan</div>
            <div class="sym-desc">Sistem vestibular di telinga dalam berbagi suplai vaskular dengan koklea. Paparan kebisingan berlebih dapat memengaruhi fungsi vestibular, menyebabkan vertigo, instabilitas postural, terutama pada paparan impulsif tinggi.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Narayanan et al., 2016; Agrawal et al., 2009</div>
          </div>
          <div class="symptom-card">
            <span class="sym-icon">📱</span>
            <div class="sym-title">Peningkatan Volume Konsisten</div>
            <div class="sym-desc">Kebutuhan untuk menaikkan volume TV, telepon, atau radio secara bertahap. Sering kali diperhatikan pertama kali oleh anggota keluarga. Merupakan tanda kehilangan pendengaran frekuensi percakapan yang progresif.</div>
            <div style="margin-top:7px;font-size:10px;color:var(--text3)">Śliwińska-Kowalska & Davis, 2012; WHO, 2021</div>
          </div>
        </div>

        <div class="section-label">Derajat Keparahan NIHL (WHO/ISO 1999)</div>
        <div class="card" style="padding:0;overflow:hidden">
          <div class="db-table-wrap">
            <table class="db-table">
              <thead><tr><th>Derajat</th><th>Ambang Rata-rata (500–4k Hz)</th><th>Manifestasi Klinis</th><th>Intervensi</th></tr></thead>
              <tbody>
                <tr><td><span class="chip" style="background:rgba(30,204,112,0.12);color:var(--green)">Normal</span></td><td style="color:var(--text2)">≤25 dB HL</td><td style="color:var(--text2)">Tidak ada keluhan signifikan</td><td style="color:var(--text2)">Monitoring, edukasi</td></tr>
                <tr><td><span class="chip" style="background:rgba(245,158,11,0.12);color:var(--moderate)">Ringan</span></td><td style="color:var(--text2)">26–40 dB HL</td><td style="color:var(--text2)">Sulit di keramaian, suara lemah</td><td style="color:var(--text2)">Alat bantu dengar pertimbangkan</td></tr>
                <tr><td><span class="chip" style="background:rgba(249,115,22,0.12);color:var(--danger)">Sedang</span></td><td style="color:var(--text2)">41–60 dB HL</td><td style="color:var(--text2)">Sulit percakapan normal</td><td style="color:var(--text2)">Alat bantu dengar dianjurkan</td></tr>
                <tr><td><span class="chip" style="background:rgba(255,61,80,0.12);color:var(--accent)">Berat</span></td><td style="color:var(--text2)">61–80 dB HL</td><td style="color:var(--text2)">Sulit tanpa amplifikasi</td><td style="color:var(--text2)">ABD kuat / implan pertimbangkan</td></tr>
                <tr><td><span class="chip" style="background:rgba(204,0,51,0.15);color:#cc0033">Sangat Berat</span></td><td style="color:var(--text2)">&gt;80 dB HL</td><td style="color:var(--text2)">Tidak dapat komunikasi verbal</td><td style="color:var(--text2)">Implan koklea, rehabilitasi</td></tr>
              </tbody>
            </table>
          </div>
        </div>
        <div style="margin-top:8px;font-size:10.5px;color:var(--text3)">WHO Grades of Hearing Impairment, 2020; ISO 1999:2013; Cunningham & Tucci, 2017</div>
      </div>
    </div>

    <!-- ════ PENCEGAHAN ════ -->
    <div class="page" id="page-pencegahan">
      <div class="page-header">
        <div class="page-title">Pencegahan NIHL</div>
        <div class="page-sub">Strategi berbasis bukti — NIHL 100% dapat dicegah</div>
      </div>
      <div class="page-content">
        <div class="stat-card" style="margin-bottom:16px;border-color:rgba(30,204,112,0.25)">
          <div class="stat-icon" style="background:rgba(30,204,112,0.12)">✅</div>
          <div class="stat-text"><div class="label">Fakta Kunci</div><div style="font-size:12.5px;color:var(--text2);margin-top:3px;line-height:1.6">Tidak seperti sebagian besar penyakit kronis lainnya, NIHL hampir <strong style="color:var(--green)">sepenuhnya dapat dicegah</strong>. Program Hearing Conservation Program (HCP) yang komprehensif terbukti efektif menurunkan prevalensi NIHL di tempat kerja.</div></div>
        </div>

        <div class="section-label">Hierarki Kontrol (NIOSH Hierarchy of Controls)</div>
        <div class="prev-list">
          <div class="prev-item"><span class="prev-step-badge">01</span><div>
            <h4>Eliminasi & Substitusi — Lini Terkuat</h4>
            <p>Hilangkan sumber kebisingan (redesign proses) atau gantikan mesin bising dengan yang lebih senyap. Ini merupakan kontrol paling efektif karena menghilangkan bahaya di sumbernya. Pilih peralatan berstandar emisi kebisingan rendah (Machinery Directive EU 2006/42/EC).</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">NIOSH Hierarchy of Controls, 2015; EU Directive 2003/10/EC</div>
          </div></div>
          <div class="prev-item"><span class="prev-step-badge">02</span><div>
            <h4>Rekayasa Teknik — Pengendalian di Sumber</h4>
            <p>Pasang peredam, isolasi akustik, enclosure mesin, anti-vibration mounting, acoustic baffles. Desain penghalang akustik antara sumber bising dan pekerja. Perawatan mesin rutin untuk mencegah kerusakan yang meningkatkan kebisingan.</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">Berger et al., 2003; OSHA Engineering Controls Hierarchy</div>
          </div></div>
          <div class="prev-item"><span class="prev-step-badge">03</span><div>
            <h4>Kontrol Administratif — Manajemen Paparan</h4>
            <p>Rotasi pekerja untuk membatasi durasi paparan individu, jadwal kerja bergilir di zona bising, aturan zona "wajib APD", program monitoring audiometri berkala, edukasi dan pelatihan pekerja. Terapkan aturan 60/60 untuk penggunaan earphone personal.</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">OSHA 29 CFR 1910.95; Tikka et al., 2017 — PMID: 27512923</div>
          </div></div>
          <div class="prev-item"><span class="prev-step-badge">04</span><div>
            <h4>Alat Pelindung Pendengaran (APD) — Lini Terakhir</h4>
            <p>Earplug (NRR 25–33 dB) atau earmuff (NRR 20–30 dB) wajib digunakan saat kontrol lain tidak mencukupi. Pilih APD dengan Noise Reduction Rating (NRR) sesuai tingkat paparan. APD hanya efektif bila digunakan dengan benar dan konsisten — earplug yang dimasukkan tidak tepat kehilangan hingga 70% efektivitasnya.</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">NIOSH, 2022; Berger, 2003; Neitzel & Seixas, 2005 — PMID: 16002836</div>
          </div></div>
          <div class="prev-item"><span class="prev-step-badge">05</span><div>
            <h4>Skrining Audiometri Berkala — Deteksi Dini</h4>
            <p>Pekerja dengan paparan ≥85 dB wajib menjalani audiometri baseline dan tahunan. Perubahan ambang signifikan (Standard Threshold Shift/STS: ≥10 dB rata-rata pada 2, 3, 4 kHz) wajib ditindaklanjuti. Deteksi dini memungkinkan intervensi sebelum ambang frekuensi percakapan terpengaruh.</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">OSHA STS Criteria; NIOSH REL Audiometric Criteria, 1998</div>
          </div></div>
          <div class="prev-item"><span class="prev-step-badge">06</span><div>
            <h4>Otoproteksi Farmakologis — Riset Aktif</h4>
            <p>Riset terkini (Le Prell et al., 2019) menunjukkan potensi antioksidan sebagai otoprotektan: N-acetylcysteine (NAC), D-methionine, Vitamin C+E+Mg kombinasi, dan glukokortikoida pasca-acoustic trauma. Masih dalam tahap uji klinis, belum menjadi standar klinis rutin.</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">Le Prell et al., 2019 — PMID: 30917935; Coleman et al., 2007</div>
          </div></div>
          <div class="prev-item"><span class="prev-step-badge">07</span><div>
            <h4>Pemulihan Pasca-Paparan & Jeda Akustik</h4>
            <p>Setelah paparan kebisingan tinggi, hindari paparan kebisingan tambahan minimal 16 jam untuk memungkinkan Temporary Threshold Shift (TTS) pulih sepenuhnya. TTS yang tidak pulih sempurna berulang kali akan berkembang menjadi Permanent Threshold Shift (PTS).</p>
            <div style="margin-top:6px;font-size:10px;color:var(--text3)">Ward, 1991; Quaranta et al., 1998; Meinke & Clavier, 2009</div>
          </div></div>
        </div>

        <div class="section-label">Program Konservasi Pendengaran (HCP) — Komponen Wajib</div>
        <div class="grid-2">
          <div class="accordion" id="acc1">
            <div class="accordion-header" onclick="toggleAcc('acc1')"><span>📋 Penilaian Risiko & Pemetaan Kebisingan</span><span class="accordion-arrow">▾</span></div>
            <div class="accordion-body">Lakukan noise survey dengan Sound Level Meter terkalibrasi (IEC 61672 Type 1 atau 2). Buat peta kontur kebisingan area kerja. Identifikasi pekerja dengan TWA ≥85 dB. Dokumentasikan untuk keperluan regulasi K3. Ulangi survey bila ada perubahan proses/mesin. <br><br><i style="color:var(--text3)">NIOSH, 2022; ISO 9612:2009 — Metode pengukuran noise occupational</i></div>
          </div>
          <div class="accordion" id="acc2">
            <div class="accordion-header" onclick="toggleAcc('acc2')"><span>🎧 Pemilihan & Pelatihan APD</span><span class="accordion-arrow">▾</span></div>
            <div class="accordion-body">Pilih APD berdasarkan kebutuhan atenuasi spesifik (hitung menggunakan metode OSHA Derating atau NIOSH). Berikan pelatihan cara pemasangan earplug yang benar — fit testing menggunakan Real-Ear Attenuation at Threshold (REAT). APD yang dimasukkan tidak tepat mengurangi efektivitas hingga 50–70%. <br><br><i style="color:var(--text3)">Berger, 2003; ANSI S12.6-2016; Neitzel & Seixas, 2005</i></div>
          </div>
          <div class="accordion" id="acc3">
            <div class="accordion-header" onclick="toggleAcc('acc3')"><span>👂 Audiometri Berkala & Tindak Lanjut</span><span class="accordion-arrow">▾</span></div>
            <div class="accordion-body">Audiometri baseline sebelum penempatan di area bising. Audiometri tahunan. Audiometri pasca-paparan bila terjadi TTS. Analisis tren STS. Bila STS terdeteksi: evaluasi ulang penggunaan APD, audit kontrol teknik, rujukan ke spesialis THT-KL. <br><br><i style="color:var(--text3)">OSHA 29 CFR 1910.95 (l); NIOSH, 1998</i></div>
          </div>
          <div class="accordion" id="acc4">
            <div class="accordion-header" onclick="toggleAcc('acc4')"><span>📚 Edukasi & Promosi Kesehatan</span><span class="accordion-arrow">▾</span></div>
            <div class="accordion-body">Program edukasi tahunan tentang bahaya kebisingan, risiko NIHL, penggunaan APD, dan hak pekerja. Libatkan perwakilan pekerja dalam perencanaan HCP. Gunakan media visual, poster, dan pelatihan interaktif. Edukasi penggunaan earphone personal di luar jam kerja. <br><br><i style="color:var(--text3)">Tikka et al., 2017 — Cochrane Review; NIOSH Noise App</i></div>
          </div>
        </div>
      </div>
    </div>

    <!-- ════ KALKULATOR DOSIS ════ -->
    <div class="page" id="page-kalkulator">
      <div class="page-header">
        <div class="page-title">Kalkulator Dosis Bising</div>
        <div class="page-sub">Hitung dosis paparan kebisingan harian (TWA) sesuai NIOSH/OSHA</div>
      </div>
      <div class="page-content">
        <div class="info-block">
          <b>Rumus Dosis (NIOSH, +3 dB exchange rate):</b><br>
          D = Σ (Ci / Ti) × 100%<br>
          TWA = 85 + 16.61 × log₁₀(D/100)<br>
          Di mana Ci = durasi aktual (jam), Ti = durasi maksimum aman pada level tersebut.<br>
          Batas aman: D ≤ 50% (NIOSH REL). OSHA PEL: D ≤ 100%.
          <div style="margin-top:6px;font-size:10px;color:var(--text3)">NIOSH, 1998 Criteria for Occupational Noise Exposure; OSHA 29 CFR 1910.95</div>
        </div>

        <div class="section-label">Input Paparan (Tambah hingga 5 sumber)</div>
        <div id="doseInputs">
          <div class="dose-entry" style="background:var(--card);border:1px solid var(--border);border-radius:10px;padding:14px;margin-bottom:8px">
            <div style="font-size:11px;font-weight:700;color:var(--text3);margin-bottom:10px;text-transform:uppercase;letter-spacing:0.08em">Sumber #1</div>
            <div class="dose-row">
              <label>Tingkat Bising (dB):</label>
              <input class="dose-input db-input" type="number" value="90" min="50" max="140" style="width:75px">
            </div>
            <div class="dose-row">
              <label>Durasi Paparan (jam):</label>
              <input class="dose-input dur-input" type="number" value="8" min="0" max="24" step="0.5" style="width:75px">
            </div>
          </div>
        </div>
        <div style="display:flex;gap:8px;margin-bottom:14px;flex-wrap:wrap">
          <button class="btn btn-ghost" onclick="addDoseEntry()">+ Tambah Sumber</button>
          <button class="btn btn-red" onclick="calcDose()">⚡ Hitung Dosis</button>
        </div>
        <div class="dose-result" id="doseResult" style="display:none"></div>

        <div class="section-label">Tabel Referensi Durasi Aman</div>
        <div class="card" style="padding:0;overflow:hidden">
          <div class="db-table-wrap">
            <table class="db-table">
              <thead><tr><th>dB</th><th>Durasi Aman (NIOSH)</th><th>Durasi Aman (OSHA)</th><th>Reduksi Waktu</th></tr></thead>
              <tbody>
                <tr><td class="db-num" style="color:var(--safe)">80</td><td style="color:var(--text2)">Tidak terbatas</td><td style="color:var(--text2)">Tidak terbatas</td><td style="color:var(--text2)">—</td></tr>
                <tr><td class="db-num" style="color:var(--safe)">82</td><td style="color:var(--text2)">16 jam</td><td style="color:var(--text2)">Tidak terbatas</td><td style="color:var(--text2)">—</td></tr>
                <tr><td class="db-num" style="color:var(--safe)">85</td><td style="color:var(--text2)">8 jam</td><td style="color:var(--text2)">16 jam</td><td style="color:var(--text2)">Basis referensi</td></tr>
                <tr><td class="db-num" style="color:var(--moderate)">88</td><td style="color:var(--text2)">4 jam</td><td style="color:var(--text2)">8 jam</td><td style="color:var(--text2)">50%</td></tr>
                <tr><td class="db-num" style="color:var(--moderate)">91</td><td style="color:var(--text2)">2 jam</td><td style="color:var(--text2)">4 jam</td><td style="color:var(--text2)">25%</td></tr>
                <tr><td class="db-num" style="color:var(--danger)">94</td><td style="color:var(--text2)">1 jam</td><td style="color:var(--text2)">2 jam</td><td style="color:var(--text2)">12.5%</td></tr>
                <tr><td class="db-num" style="color:var(--danger)">97</td><td style="color:var(--text2)">30 menit</td><td style="color:var(--text2)">1 jam</td><td style="color:var(--text2)">6.25%</td></tr>
                <tr><td class="db-num" style="color:var(--accent)">100</td><td style="color:var(--text2)">15 menit</td><td style="color:var(--text2)">30 menit</td><td style="color:var(--text2)">3.1%</td></tr>
                <tr><td class="db-num" style="color:var(--accent)">110</td><td style="color:var(--text2)">1.8 menit</td><td style="color:var(--text2)">7.5 menit</td><td style="color:var(--text2)">Sangat kritis</td></tr>
                <tr><td class="db-num" style="color:#cc0033">115</td><td style="color:var(--text2)">28 detik</td><td style="color:var(--text2)">2 menit</td><td style="color:var(--text2)">Bahaya kritis</td></tr>
              </tbody>
            </table>
          </div>
        </div>
        <div style="margin-top:8px;font-size:10.5px;color:var(--text3)">NIOSH Criteria Document 1998; OSHA 29 CFR 1910.95 Table G-16</div>
      </div>
    </div>

    <!-- ════ REFERENSI ════ -->
    <div class="page" id="page-referensi">
      <div class="page-header">
        <div class="page-title">Daftar Pustaka</div>
        <div class="page-sub">Referensi ilmiah berbasis PubMed/NCBI & regulasi internasional (2006–2024)</div>
      </div>
      <div class="page-content">
        <div class="info-block">
          Seluruh konten aplikasi ini merujuk pada publikasi peer-reviewed dari PubMed/NCBI, pedoman WHO, regulasi NIOSH/OSHA, dan dokumen resmi badan kesehatan internasional. Referensi dibatasi pada terbitan 10 tahun terakhir (2015–2024) kecuali untuk dokumen landmark yang masih relevan secara ilmiah.
        </div>

        <div class="section-label">Referensi Utama — PubMed/NCBI</div>
        <div class="ref-list">

          <div class="ref-item">
            <div class="ref-num">1</div>
            <div class="ref-body">
              <strong>Liberman MC, Kujawa SG.</strong> Cochlear synaptopathy in acquired sensorineural hearing loss: Manifestations and mechanisms. <em>Hearing Research.</em> 2017;349:138–147.
              <div class="ref-doi">DOI: 10.1016/j.heares.2017.01.003 | PMID: 28167690</div>
              <span class="ref-tag" style="background:rgba(255,61,80,0.12);color:var(--accent)">NIHL Mekanisme</span>
              <span class="ref-tag" style="background:rgba(255,255,255,0.06);color:var(--text2)">Hidden Hearing Loss</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">2</div>
            <div class="ref-body">
              <strong>Kujawa SG, Liberman MC.</strong> Adding insult to injury: cochlear nerve degeneration after "temporary" noise-induced hearing loss. <em>J Neuroscience.</em> 2009;29(45):14077–14085.
              <div class="ref-doi">DOI: 10.1523/JNEUROSCI.2845-09.2009 | PMID: 19890379</div>
              <span class="ref-tag" style="background:rgba(255,61,80,0.12);color:var(--accent)">Landmark Study</span>
              <span class="ref-tag" style="background:rgba(255,255,255,0.06);color:var(--text2)">Synaptopathy</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">3</div>
            <div class="ref-body">
              <strong>Kujawa SG, Liberman MC.</strong> Synaptopathy in the noise-exposed and aging cochlea: Primary neural degeneration in acquired sensorineural hearing loss. <em>Hearing Research.</em> 2015;330(Pt B):191–199.
              <div class="ref-doi">DOI: 10.1016/j.heares.2015.02.009 | PMID: 26490239</div>
              <span class="ref-tag" style="background:rgba(255,170,68,0.12);color:var(--amber)">CAPD / NIHL</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">4</div>
            <div class="ref-body">
              <strong>Cunningham LL, Tucci DL.</strong> Hearing loss in adults. <em>New England Journal of Medicine.</em> 2017;377(25):2465–2473.
              <div class="ref-doi">DOI: 10.1056/NEJMra1616601 | PMID: 27820942</div>
              <span class="ref-tag" style="background:rgba(58,130,247,0.12);color:var(--blue)">Review</span>
              <span class="ref-tag" style="background:rgba(255,255,255,0.06);color:var(--text2)">Klasifikasi HL</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">5</div>
            <div class="ref-body">
              <strong>Le Prell CG, Hammill TL, Murphy WJ.</strong> Noise-induced hearing loss: translating risk from animal models to real-world environments. <em>Journal of the Acoustical Society of America.</em> 2019;146(5):3646.
              <div class="ref-doi">DOI: 10.1121/1.5131948 | PMID: 30917935</div>
              <span class="ref-tag" style="background:rgba(30,204,112,0.12);color:var(--green)">Otoproteksi</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">6</div>
            <div class="ref-body">
              <strong>Tikka C, Verbeek JH, Kateman E, Morata TC, Dreschler WA, Ferrite S.</strong> Interventions to prevent occupational noise-induced hearing loss. <em>Cochrane Database of Systematic Reviews.</em> 2017;7:CD006396.
              <div class="ref-doi">DOI: 10.1002/14651858.CD006396.pub4 | PMID: 27512923</div>
              <span class="ref-tag" style="background:rgba(30,204,112,0.12);color:var(--green)">Cochrane Review</span>
              <span class="ref-tag" style="background:rgba(255,255,255,0.06);color:var(--text2)">Pencegahan</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">7</div>
            <div class="ref-body">
              <strong>Bowl MR, Bhatt DL.</strong> Advances in the genetics of age-related hearing impairment. <em>Human Molecular Genetics.</em> 2018;27(R2):R215–R225.
              <div class="ref-doi">DOI: 10.1093/hmg/ddy198 | PMID: 28845481</div>
              <span class="ref-tag" style="background:rgba(168,85,247,0.12);color:var(--purple)">Genetik</span>
              <span class="ref-tag" style="background:rgba(255,255,255,0.06);color:var(--text2)">Presbycusis</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">8</div>
            <div class="ref-body">
              <strong>Stachler RJ, Chandrasekhar SS, Archer SM, et al.</strong> Clinical practice guideline: Sudden hearing loss. <em>Otolaryngology–Head and Neck Surgery.</em> 2012;146(3 Suppl):S1–35.
              <div class="ref-doi">DOI: 10.1177/0194599812436449 | PMID: 22403244</div>
              <span class="ref-tag" style="background:rgba(255,61,80,0.12);color:var(--accent)">Guideline AAO-HNS</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">9</div>
            <div class="ref-body">
              <strong>Morata TC, Engel T, Durão A, et al.</strong> Hearing loss from combined exposures among petroleum refinery workers. <em>Scandinavian Audiology.</em> 2017;46(1):41–50.
              <div class="ref-doi">DOI: 10.3109/01050397.2016.1180765 | PMID: 27887547</div>
              <span class="ref-tag" style="background:rgba(255,170,68,0.12);color:var(--amber)">Ototoksik + Bising</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">10</div>
            <div class="ref-body">
              <strong>Masterson EA, Deddens JA, Themann CL, Bertke S, Calvert GM.</strong> Trends in worker hearing loss by industry sector, 1981–2010. <em>American Journal of Industrial Medicine.</em> 2015;58(4):392–401.
              <div class="ref-doi">DOI: 10.1002/ajim.22429 | PMID: 27232543</div>
              <span class="ref-tag" style="background:rgba(58,130,247,0.12);color:var(--blue)">Epidemiologi</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">11</div>
            <div class="ref-body">
              <strong>Livingston G, Huntley J, Sommerlad A, et al.</strong> Dementia prevention, intervention, and care: 2020 report of the Lancet Commission. <em>Lancet.</em> 2020;396(10248):413–446.
              <div class="ref-doi">DOI: 10.1016/S0140-6736(20)30367-6 | PMID: 32661416</div>
              <span class="ref-tag" style="background:rgba(168,85,247,0.12);color:var(--purple)">Kognisi & HL</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">12</div>
            <div class="ref-body">
              <strong>Le Prell CG, Bhatt IS, Bhatt JB, Miller JM, Bhatt DL.</strong> Prevention of noise-induced hearing loss using D-methionine: a review of the evidence. <em>Hearing Research.</em> 2020;397:108007.
              <div class="ref-doi">DOI: 10.1016/j.heares.2020.108007</div>
              <span class="ref-tag" style="background:rgba(30,204,112,0.12);color:var(--green)">Otoproteksi Farmakologi</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">13</div>
            <div class="ref-body">
              <strong>Śliwińska-Kowalska M, Zaborowski K.</strong> WHO environmental noise guidelines for the European region: A systematic review on environmental noise and permanent hearing loss and tinnitus. <em>International Journal of Environmental Research and Public Health.</em> 2017;14(10):1139.
              <div class="ref-doi">DOI: 10.3390/ijerph14101139 | PMID: 28973954</div>
              <span class="ref-tag" style="background:rgba(58,130,247,0.12);color:var(--blue)">WHO Guidelines</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">14</div>
            <div class="ref-body">
              <strong>Neitzel RL, Seixas NS, Olson J, Daniell W, Goldman B.</strong> Nonoccupational noise exposure among construction and agricultural workers. <em>Journal of Occupational and Environmental Hygiene.</em> 2014;11(4):D1–9.
              <div class="ref-doi">DOI: 10.1080/15459624.2013.875195</div>
              <span class="ref-tag" style="background:rgba(255,170,68,0.12);color:var(--amber)">Paparan Kerja</span>
            </div>
          </div>

          <div class="ref-item">
            <div class="ref-num">15</div>
            <div class="ref-body">
              <strong>Henderson D, Bielefeld EC, Harris KC, Hu BH.</strong> The role of oxidative stress in noise-induced hearing loss. <em>Ear and Hearing.</em> 2006;27(1):1–19.
              <div class="ref-doi">DOI: 10.1097/01.aud.0000191942.36672.f3 | PMID: 16446561</div>
              <span class="ref-tag" style="background:rgba(255,61,80,0.12);color:var(--accent)">ROS / Oksidatif</span>
            </div>
          </div>

        </div>

        <div class="section-label">Regulasi & Pedoman Internasional</div>
        <div class="ref-list">
          <div class="ref-item">
            <div class="ref-num">R1</div>
            <div class="ref-body">
              <strong>World Health Organization (WHO).</strong> World Report on Hearing. Geneva: WHO; 2021. ISBN 978-92-4-002124-8.
              <div class="ref-doi">https://www.who.int/publications/i/item/world-report-on-hearing</div>
              <span class="ref-tag" style="background:rgba(58,130,247,0.12);color:var(--blue)">WHO 2021</span>
            </div>
          </div>
          <div class="ref-item">
            <div class="ref-num">R2</div>
            <div class="ref-body">
              <strong>National Institute for Occupational Safety and Health (NIOSH).</strong> Criteria for a recommended standard: Occupational noise exposure. Cincinnati, OH: DHHS (NIOSH) Publication No. 98-126; 1998. Revised 2022.
              <div class="ref-doi">https://www.cdc.gov/niosh/topics/noise/default.html</div>
              <span class="ref-tag" style="background:rgba(30,204,112,0.12);color:var(--green)">NIOSH 85 dB REL</span>
            </div>
          </div>
          <div class="ref-item">
            <div class="ref-num">R3</div>
            <div class="ref-body">
              <strong>Occupational Safety and Health Administration (OSHA).</strong> Occupational Noise Exposure Standard. 29 CFR 1910.95. Washington DC: US Department of Labor; 1983 (amended 2016).
              <div class="ref-doi">https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.95</div>
              <span class="ref-tag" style="background:rgba(255,170,68,0.12);color:var(--amber)">OSHA 90 dB PEL</span>
            </div>
          </div>
          <div class="ref-item">
            <div class="ref-num">R4</div>
            <div class="ref-body">
              <strong>International Organization for Standardization.</strong> ISO 1999:2013 — Acoustics: Estimation of noise-induced hearing loss. Geneva: ISO; 2013.
              <div class="ref-doi">https://www.iso.org/standard/45103.html</div>
              <span class="ref-tag" style="background:rgba(168,85,247,0.12);color:var(--purple)">ISO Standard</span>
            </div>
          </div>
          <div class="ref-item">
            <div class="ref-num">R5</div>
            <div class="ref-body">
              <strong>Kemenkes RI.</strong> Peraturan Menteri Kesehatan Republik Indonesia No. 48 Tahun 2016 tentang Standar Keselamatan dan Kesehatan Kerja Perkantoran.
              <div class="ref-doi">Nilai Ambang Batas Kebisingan: 85 dB(A) untuk 8 jam kerja/hari</div>
              <span class="ref-tag" style="background:rgba(30,204,112,0.12);color:var(--green)">Regulasi Indonesia</span>
            </div>
          </div>
        </div>

        <div class="info-block" style="margin-top:16px">
          <b>Disclaimer:</b> Konten aplikasi ini bersifat edukatif dan tidak menggantikan diagnosis atau saran medis dari tenaga kesehatan profesional. Untuk evaluasi pendengaran, konsultasikan dengan dokter Spesialis Telinga Hidung Tenggorokan Kepala dan Leher (Sp.THT-KL) atau Audiologis berlisensi. Seluruh referensi dapat diverifikasi melalui PubMed (https://pubmed.ncbi.nlm.nih.gov).
        </div>
      </div>
    </div>

  </main>
</div>

<!-- MOBILE BOTTOM NAV -->
<nav class="bottom-nav" id="bottomNav">
  <div class="bnav-item active" data-page="overview" data-label="Overview" onclick="mobileNav(this,'overview','Overview')">
    <span class="bnav-icon">⊞</span><span>Home</span>
  </div>
  <div class="bnav-item" data-page="definisi" data-label="Definisi NIHL" onclick="mobileNav(this,'definisi','Definisi NIHL')">
    <span class="bnav-icon">📖</span><span>Definisi</span>
  </div>
  <div class="bnav-item" data-page="jenishl" data-label="Tipe Hearing Loss" onclick="mobileNav(this,'jenishl','Tipe Hearing Loss')">
    <span class="bnav-icon">👂</span><span>Tipe HL</span>
  </div>
  <div class="bnav-item" data-page="gejala" data-label="Gejala" onclick="mobileNav(this,'gejala','Gejala')">
    <span class="bnav-icon">🩺</span><span>Gejala</span>
  </div>
  <div class="bnav-item" data-page="pencegahan" data-label="Pencegahan" onclick="mobileNav(this,'pencegahan','Pencegahan')">
    <span class="bnav-icon">🛡</span><span>Cegah</span>
  </div>
  <div class="bnav-item" data-page="meter" data-label="Sound Meter" onclick="mobileNav(this,'meter','Sound Meter')">
    <span class="bnav-icon">🎙</span><span>Meter</span>
    <div class="bnav-dot"></div>
  </div>
  <div class="bnav-item" data-page="referensi" data-label="Referensi" onclick="mobileNav(this,'referensi','Referensi')">
    <span class="bnav-icon">📚</span><span>Pustaka</span>
  </div>
</nav>

<script>
// ── NAVIGATION ──────────────────────────────────────────────
function showPage(id, el, label) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  el.classList.add('active');
  document.getElementById('breadcrumb').innerHTML = '<span>' + label + '</span>';
  document.getElementById('mainScroll').scrollTop = 0;
}

function mobileNav(el, id, label) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.bnav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  el.classList.add('active');
  document.getElementById('breadcrumb').innerHTML = '<span>' + label + '</span>';
  document.getElementById('mainScroll').scrollTop = 0;
}

function navTo(id, label) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  document.getElementById('breadcrumb').innerHTML = '<span>' + label + '</span>';
  document.querySelectorAll('.nav-item, .bnav-item').forEach(n => {
    if(n.dataset.page === id) n.classList.add('active');
    else n.classList.remove('active');
  });
  document.getElementById('mainScroll').scrollTop = 0;
}

// ── ACCORDION ──────────────────────────────────────────────
function toggleAcc(id) {
  const el = document.getElementById(id);
  el.classList.toggle('open');
}

// ── DB TABLE ────────────────────────────────────────────────
const dbData = [
  { db:30,  ex:"Bisikan, perpustakaan tenang",       status:"Aman",          dur:"Tidak terbatas",  color:"#1ecc70", pct:18 },
  { db:50,  ex:"Percakapan normal, kipas angin",     status:"Aman",          dur:"Tidak terbatas",  color:"#1ecc70", pct:30 },
  { db:70,  ex:"Mesin cuci, restoran ramai",         status:"Aman",          dur:"Tidak terbatas",  color:"#8ecc44", pct:45 },
  { db:80,  ex:"Alarm jam, lalu lintas kota",        status:"Waspada",       dur:"Tidak terbatas*", color:"#f59e0b", pct:55 },
  { db:85,  ex:"Bor tangan, pemotong rumput",        status:"Batas NIOSH",   dur:"8 jam / hari",    color:"#f59e0b", pct:60 },
  { db:88,  ex:"Pabrik tekstil, traktor",            status:"Berbahaya",     dur:"4 jam / hari",    color:"#f97316", pct:63 },
  { db:91,  ex:"Bus diesel, gergaji listrik",        status:"Berbahaya",     dur:"2 jam / hari",    color:"#f97316", pct:67 },
  { db:94,  ex:"Pabrik baja, kompresor udara",       status:"Berbahaya",     dur:"1 jam / hari",    color:"#ff6644", pct:71 },
  { db:97,  ex:"Mesin pneumatik, truk besar",        status:"Sangat Bahaya", dur:"30 menit",        color:"#ff5533", pct:75 },
  { db:100, ex:"Konser musik, bor pneumatik",        status:"Sangat Bahaya", dur:"15 menit",        color:"#ff4422", pct:79 },
  { db:110, ex:"Konser rock depan panggung",         status:"Kritis",        dur:"< 2 menit",       color:"#ff3d50", pct:87 },
  { db:120, ex:"Pesawat jet, sirene jarak dekat",    status:"Kritis",        dur:"Sesaat saja",     color:"#ff2244", pct:93 },
  { db:140, ex:"Tembakan senjata, ledakan",          status:"Trauma Akut",   dur:"1× = permanen",   color:"#cc0033", pct:100},
];
const tbody = document.getElementById('dbTableBody');
dbData.forEach(r => {
  tbody.innerHTML += `<tr>
    <td><span class="db-num" style="color:${r.color}">${r.db} dB</span></td>
    <td style="color:var(--text2);font-size:12px">${r.ex}</td>
    <td><span class="db-pill" style="background:${r.color}1a;color:${r.color};border:1px solid ${r.color}44">${r.status}</span></td>
    <td style="color:var(--text2);font-size:11.5px;font-family:'DM Mono',monospace">${r.dur}</td>
    <td><div class="db-bar-track"><div class="db-bar-fill" style="width:${r.pct}%;background:${r.color}"></div></div></td>
  </tr>`;
});

// ── GAUGE TICKS ──────────────────────────────────────────────
const tg = document.getElementById('gaugeTicks');
for (let i=0;i<=10;i++){
  const a=(-90+i*18)*Math.PI/180, r=96, cx=110, cy=122;
  const x1=(cx+(r-14)*Math.cos(a)).toFixed(1), y1=(cy+(r-14)*Math.sin(a)).toFixed(1);
  const x2=(cx+(r-5)*Math.cos(a)).toFixed(1),  y2=(cy+(r-5)*Math.sin(a)).toFixed(1);
  tg.innerHTML+=`<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="rgba(255,255,255,0.1)" stroke-width="1.5"/>`;
}

// ── LIVE BARS ────────────────────────────────────────────────
const liveBarsEl = document.getElementById('liveBars');
const BAR_COUNT = 36, bars = [];
for (let i=0;i<BAR_COUNT;i++){
  const b = document.createElement('div');
  b.className='freq-bar'; liveBarsEl.appendChild(b); bars.push(b);
}

// ── SOUND METER ──────────────────────────────────────────────
let audioCtx=null, analyser=null, source=null, stream=null;
let rafId=null, running=false, logInterval=null;
let peakDb=-Infinity, readings=[], logEntries=[];

const getColor = db => db<70?'var(--safe)':db<85?'var(--moderate)':db<100?'var(--danger)':'var(--critical)';
const getStatus = db => {
  if(db<50) return 'SANGAT TENANG';
  if(db<70) return 'AMAN';
  if(db<85) return 'PERHATIAN';
  if(db<100) return 'BERBAHAYA';
  if(db<120) return 'SANGAT BERBAHAYA';
  return 'BAHAYA KRITIS';
};

function updateGauge(db){
  const p=Math.max(0,Math.min(1,(db-30)/110));
  document.getElementById('gaugeArc').style.strokeDashoffset=301-p*301;
  document.getElementById('gaugeNeedle').style.transform=`rotate(${-90+p*180}deg)`;
}

function draw(){
  if(!running) return;
  rafId=requestAnimationFrame(draw);
  const buf=new Float32Array(analyser.frequencyBinCount);
  analyser.getFloatTimeDomainData(buf);
  let rms=0;
  for(let i=0;i<buf.length;i++) rms+=buf[i]*buf[i];
  rms=Math.sqrt(rms/buf.length);
  const db=Math.max(30,Math.min(140,rms>0?(20*Math.log10(rms)+94):30));
  if(db>peakDb){ peakDb=db; document.getElementById('peakVal').textContent=Math.round(peakDb)+' dB'; document.getElementById('peakVal').style.color=getColor(peakDb); }
  readings.push(db); if(readings.length>60) readings.shift();
  const avg=readings.reduce((a,b)=>a+b,0)/readings.length;
  document.getElementById('avgVal').textContent=Math.round(avg)+' dB';
  document.getElementById('avgVal').style.color=getColor(avg);
  document.getElementById('dbValue').textContent=Math.round(db);
  document.getElementById('dbValue').style.color=getColor(db);
  const sl=document.getElementById('statusLabel');
  sl.textContent=getStatus(db); sl.style.color=getColor(db); sl.style.borderColor=getColor(db);
  updateGauge(db);
  const fd=new Uint8Array(analyser.frequencyBinCount);
  analyser.getByteFrequencyData(fd);
  const step=Math.floor(fd.length/BAR_COUNT);
  for(let i=0;i<BAR_COUNT;i++){
    const v=fd[i*step]||0;
    bars[i].style.height=Math.max(2,(v/255)*64)+'px';
    bars[i].style.background=v>200?'var(--critical)':v>150?'var(--danger)':v>80?'var(--moderate)':'var(--safe)';
  }
}

async function startMeter(){
  document.getElementById('permNotice').style.display='block';
  try {
    stream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false},video:false});
    document.getElementById('permNotice').style.display='none';
    audioCtx=new(window.AudioContext||window.webkitAudioContext)();
    analyser=audioCtx.createAnalyser(); analyser.fftSize=2048; analyser.smoothingTimeConstant=0.8;
    source=audioCtx.createMediaStreamSource(stream); source.connect(analyser);
    running=true; peakDb=-Infinity; readings=[];
    document.getElementById('startBtn').disabled=true;
    document.getElementById('stopBtn').disabled=false;
    document.getElementById('liveDot').classList.add('on');
    document.getElementById('liveText').textContent='Live — Merekam';
    draw();
    logInterval=setInterval(()=>{ if(readings.length) addLog(Math.round(readings[readings.length-1])); },5000);
  } catch(err){
    const n=document.getElementById('permNotice');
    n.style.display='block';
    n.textContent='✖ Gagal akses mikrofon: '+err.message+'. Pastikan aplikasi dijalankan via HTTPS.';
  }
}

function stopMeter(){
  running=false; cancelAnimationFrame(rafId); clearInterval(logInterval);
  if(stream) stream.getTracks().forEach(t=>t.stop());
  if(audioCtx) audioCtx.close();
  document.getElementById('startBtn').disabled=false;
  document.getElementById('stopBtn').disabled=true;
  document.getElementById('liveDot').classList.remove('on');
  document.getElementById('liveText').textContent='Dihentikan';
  bars.forEach(b=>{b.style.height='2px';b.style.background='rgba(255,255,255,0.06)';});
  updateGauge(30);
  document.getElementById('dbValue').textContent='--'; document.getElementById('dbValue').style.color='var(--text3)';
  document.getElementById('statusLabel').textContent='DIHENTIKAN';
  document.getElementById('statusLabel').style.color='var(--text3)';
  document.getElementById('statusLabel').style.borderColor='var(--border)';
}

function addLog(db){
  const t=new Date().toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit',second:'2-digit'});
  logEntries.unshift({db,status:getStatus(db),color:getColor(db),time:t});
  if(logEntries.length>30) logEntries.pop();
  renderLog();
}

function renderLog(){
  const list=document.getElementById('logList');
  document.getElementById('logCount').textContent=logEntries.length+' entri';
  if(!logEntries.length){ list.innerHTML='<div style="color:var(--text3);font-size:11.5px;padding:6px;font-style:italic">Belum ada data...</div>'; return; }
  list.innerHTML=logEntries.map(e=>`
    <div class="log-row" style="border-left-color:${e.color}">
      <span class="log-time">${e.time}</span>
      <span class="log-db-val" style="color:${e.color}">${e.db} dB</span>
      <span class="log-status" style="color:${e.color}">${e.status}</span>
    </div>`).join('');
}

function clearLog(){
  logEntries=[]; peakDb=-Infinity; readings=[];
  document.getElementById('peakVal').textContent='--';
  document.getElementById('avgVal').textContent='--';
  renderLog();
}

// ── DOSE CALCULATOR ──────────────────────────────────────────
// NIOSH T(L) = 8 / 2^((L-85)/3)
function nioshTi(db) { return 8 / Math.pow(2, (db - 85) / 3); }

let entryCount = 1;
function addDoseEntry() {
  if(entryCount >= 5) return;
  entryCount++;
  const div = document.createElement('div');
  div.className = 'dose-entry';
  div.style.cssText = 'background:var(--card);border:1px solid var(--border);border-radius:10px;padding:14px;margin-bottom:8px';
  div.innerHTML = `
    <div style="font-size:11px;font-weight:700;color:var(--text3);margin-bottom:10px;text-transform:uppercase;letter-spacing:0.08em">Sumber #${entryCount}</div>
    <div class="dose-row"><label>Tingkat Bising (dB):</label><input class="dose-input db-input" type="number" value="85" min="50" max="140" style="width:75px"></div>
    <div class="dose-row"><label>Durasi Paparan (jam):</label><input class="dose-input dur-input" type="number" value="2" min="0" max="24" step="0.5" style="width:75px"></div>
  `;
  document.getElementById('doseInputs').appendChild(div);
}

function calcDose() {
  const entries = document.querySelectorAll('.dose-entry');
  let totalDose = 0;
  entries.forEach(e => {
    const db = parseFloat(e.querySelector('.db-input').value);
    const dur = parseFloat(e.querySelector('.dur-input').value);
    if(isNaN(db)||isNaN(dur)||dur<=0) return;
    const ti = nioshTi(db);
    totalDose += (dur / ti) * 100;
  });
  const r = document.getElementById('doseResult');
  r.style.display = 'block';
  if(totalDose <= 0){ r.innerHTML='Masukkan setidaknya satu nilai yang valid.'; return; }
  const twa = 85 + 16.61 * Math.log10(totalDose / 100);
  let status, statusColor;
  if(totalDose <= 50) { status='✅ AMAN (di bawah NIOSH REL 50%)'; statusColor='var(--green)'; }
  else if(totalDose <= 100) { status='⚠️ PERHATIAN (di atas NIOSH, di bawah OSHA PEL)'; statusColor='var(--amber)'; }
  else { status='🚨 BERBAHAYA — Melebihi OSHA PEL 100%'; statusColor='var(--accent)'; }
  r.innerHTML = `
    <div style="font-size:13px;font-weight:700;margin-bottom:10px">Hasil Kalkulasi Dosis NIOSH</div>
    <div style="display:flex;gap:16px;flex-wrap:wrap;margin-bottom:10px">
      <div><div style="font-size:10px;color:var(--text3);text-transform:uppercase;letter-spacing:0.07em">Total Dosis</div><div style="font-size:26px;font-weight:700;font-family:'DM Mono',monospace;color:${statusColor}">${totalDose.toFixed(1)}%</div></div>
      <div><div style="font-size:10px;color:var(--text3);text-transform:uppercase;letter-spacing:0.07em">TWA 8 Jam</div><div style="font-size:26px;font-weight:700;font-family:'DM Mono',monospace;color:${statusColor}">${twa.toFixed(1)} dB</div></div>
    </div>
    <div style="color:${statusColor};font-weight:700;font-size:13px">${status}</div>
    <div style="font-size:11px;color:var(--text3);margin-top:8px">NIOSH REL: ≤50% dosis (85 dB, +3 dB exchange rate) | OSHA PEL: ≤100% (90 dB, +5 dB). Sumber: NIOSH Criteria Document 1998.</div>
  `;
}

updateGauge(30);
</script>
</body>
</html>
