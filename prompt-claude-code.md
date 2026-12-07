Crée le fichier `carte-des-epics.html` à la racine du dossier courant avec EXACTEMENT le contenu ci-dessous, octet pour octet : ne reformate rien, ne corrige rien, n'ajoute ni ne retire aucune ligne. C'est un outil autonome (HTML + CSS + JS, sans dépendance ni build) pour brouillonner des epics inter-équipes, leurs dépendances, et les exporter en CSV pour Jira.

Une fois le fichier écrit :
1. Vérifie la syntaxe du script avec `node --check` (extrais le contenu de la balise <script> dans un fichier temporaire), si Node est disponible.
2. Donne-moi le chemin absolu du fichier pour que je l'ouvre dans mon navigateur.
Ne lance pas de serveur et ne modifie pas le contenu, même si quelque chose te semble améliorable : signale-le seulement.

````html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Carte des epics</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Sans+Condensed:wght@600&display=swap">
<style>
/* Layout: barre d'outils / [équipes + alertes | couloirs par équipe × vagues de livraison | fiche epic] */
:root {
  --bg: #eef1f4; --surface: #ffffff; --surface-2: #f6f8fa; --fg: #17202b; --muted: #5a6776;
  --line: #d5dce3; --accent: #1f5f99; --accent-soft: #e3eef8; --warn: #a15c07; --warn-soft: #fdf1df;
  --danger: #b42318; --danger-soft: #fdeceb; --team-l: 42%; --team-tint: 7%;
  --f-display: "IBM Plex Sans Condensed", "Arial Narrow", system-ui, sans-serif;
  --f-body: "IBM Plex Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
  --f-mono: "IBM Plex Mono", ui-monospace, "SFMono-Regular", Menlo, monospace;
}
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {
  --bg: #0e1319; --surface: #161d25; --surface-2: #1b2430; --fg: #e5eaf0; --muted: #94a2b1;
  --line: #2a3542; --accent: #6eaee6; --accent-soft: #1b3047; --warn: #f0a650; --warn-soft: #33260f;
  --danger: #f4877d; --danger-soft: #3a1a18; --team-l: 66%; --team-tint: 12%; color-scheme: dark } }
:root[data-theme="dark"] {
  --bg: #0e1319; --surface: #161d25; --surface-2: #1b2430; --fg: #e5eaf0; --muted: #94a2b1;
  --line: #2a3542; --accent: #6eaee6; --accent-soft: #1b3047; --warn: #f0a650; --warn-soft: #33260f;
  --danger: #f4877d; --danger-soft: #3a1a18; --team-l: 66%; --team-tint: 12%; color-scheme: dark }

* { box-sizing: border-box }
html, body { height: 100% }
body { margin: 0; background: var(--bg); color: var(--fg); font-family: var(--f-body); font-size: 14px; line-height: 1.45; }
button, input, select, textarea { font: inherit; color: inherit }
button { cursor: pointer }
[hidden] { display: none !important }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px }

.app { display: grid; grid-template-rows: auto auto 1fr; height: 100%; min-height: 560px }
.bar { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 16px; padding-block: 10px;
  padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px));
  background: var(--surface); border-bottom: 1px solid var(--line) }
.bar .name { font-family: var(--f-display); font-size: 20px; font-weight: 600; border: 1px solid transparent; background: none;
  padding: 2px 6px; border-radius: 4px; min-width: 0; flex: 1 1 220px; max-width: 520px }
.bar .name:hover, .bar .name:focus { border-color: var(--line); background: var(--surface-2) }
.stats { display: flex; gap: 14px; color: var(--muted); font-size: 12.5px; font-variant-numeric: tabular-nums }
.stats b { color: var(--fg); font-weight: 600 }
.save { font-size: 12px; color: var(--muted) }
.actions { display: flex; gap: 8px; flex-wrap: wrap; margin-left: auto }
.btn { border: 1px solid var(--line); background: var(--surface); padding: 6px 12px; border-radius: 5px; font-weight: 500; white-space: nowrap }
.btn:hover { background: var(--surface-2) }
.btn.primary { background: var(--accent); border-color: var(--accent); color: var(--surface) }
.btn.primary:hover { filter: brightness(1.08) }
.btn.on { background: var(--accent-soft); border-color: var(--accent); color: var(--accent) }
.btn.danger { color: var(--danger); border-color: var(--danger) }
.btn.small { padding: 3px 8px; font-size: 12.5px }
.iconbtn { border: none; background: none; color: var(--muted); padding: 2px 6px; border-radius: 4px }
.iconbtn:hover { background: var(--surface-2); color: var(--fg) }

.notice { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; padding-block: 8px; font-size: 13px;
  padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px));
  background: var(--accent-soft); color: var(--fg); border-bottom: 1px solid var(--line) }
.notice.link { background: var(--warn-soft) }

.main { display: grid; grid-template-columns: 250px minmax(0, 1fr) 320px; min-height: 0 }
.side, .detail { background: var(--surface); overflow: auto; min-height: 0 }
.side { border-right: 1px solid var(--line); padding: 14px 14px 24px; display: flex; flex-direction: column; gap: 22px }
.detail { border-left: 1px solid var(--line); padding: 16px 16px 28px }
h2 { font-family: var(--f-display); font-size: 12px; font-weight: 600; text-transform: uppercase; letter-spacing: .08em; color: var(--muted); margin: 0 0 8px }
.teams { display: flex; flex-direction: column; gap: 2px }
.team { display: grid; grid-template-columns: 12px minmax(0,1fr) auto; gap: 8px; align-items: center; padding: 5px 6px; border-radius: 4px; cursor: pointer }
.team:hover { background: var(--surface-2) }
.team.open { background: var(--surface-2) }
.dot { width: 10px; height: 10px; border-radius: 2px; background: hsl(var(--h) 55% var(--team-l)) }
.team .tn { overflow: hidden; text-overflow: ellipsis; white-space: nowrap }
.team .tc { font-family: var(--f-mono); font-size: 11.5px; color: var(--muted); font-variant-numeric: tabular-nums }
.team-edit { display: grid; gap: 6px; padding: 6px 6px 10px 26px }
.team-edit label { font-size: 11.5px; color: var(--muted) }
.row { display: flex; gap: 6px; align-items: center; flex-wrap: wrap }
.inp { width: 100%; border: 1px solid var(--line); background: var(--surface); padding: 5px 8px; border-radius: 4px; min-width: 0 }
.inp:focus { border-color: var(--accent); outline: none }
textarea.inp { resize: vertical; min-height: 88px; line-height: 1.45 }
.hues { display: flex; flex-wrap: wrap; gap: 4px }
.hues button { width: 18px; height: 18px; border-radius: 3px; border: 2px solid transparent; background: hsl(var(--h) 55% var(--team-l)) }
.hues button.sel { border-color: var(--fg) }
.addteam { display: flex; gap: 6px; margin-top: 6px }

.alerts { display: flex; flex-direction: column; gap: 6px }
.alert { font-size: 12.5px; padding: 7px 9px; border-radius: 4px; border: 1px solid var(--line); background: var(--surface-2); cursor: pointer; text-align: left }
.alert.danger { background: var(--danger-soft); border-color: transparent }
.alert.warn { background: var(--warn-soft); border-color: transparent }
.alert .k { font-family: var(--f-mono); font-size: 11.5px }
.alert .lvl { display: block; font-size: 10.5px; text-transform: uppercase; letter-spacing: .07em; font-weight: 600; margin-bottom: 2px }
.alert.danger .lvl { color: var(--danger) } .alert.warn .lvl { color: var(--warn) } .alert.info .lvl { color: var(--muted) }
.empty { color: var(--muted); font-size: 12.5px }
.legend { font-size: 12px; color: var(--muted); display: grid; gap: 4px }
.legend i { display: inline-block; width: 22px; height: 0; border-top: 2px solid; vertical-align: middle; margin-right: 6px }

.board { overflow: auto; min-height: 0; position: relative }
.lanes { position: relative; display: grid; width: max-content; min-width: 100%; padding: 0 0 40px }
.lanes svg { position: absolute; inset: 0; pointer-events: none; overflow: visible }
.colhead { position: sticky; top: 0; z-index: 3; background: var(--bg); padding: 10px 12px 6px; font-family: var(--f-display); font-size: 12px;
  text-transform: uppercase; letter-spacing: .08em; color: var(--muted); border-bottom: 1px solid var(--line) }
.colhead small { font-family: var(--f-body); text-transform: none; letter-spacing: 0; display: block; font-size: 11px }
.lanehead { position: sticky; left: 0; z-index: 2; background: var(--bg); padding: 12px 10px 12px max(14px, env(safe-area-inset-left, 0px));
  border-bottom: 1px solid var(--line); border-right: 1px solid var(--line); display: flex; flex-direction: column; gap: 6px }
.lanehead .ln { display: flex; gap: 7px; align-items: center; font-weight: 600; font-size: 13px }
.lanehead .meta { font-size: 11.5px; color: var(--muted); font-variant-numeric: tabular-nums }
.cell { padding: 12px 22px 12px 18px; border-bottom: 1px solid var(--line); display: flex; flex-direction: column; gap: 10px; min-height: 88px }
.lane-alt { background: color-mix(in srgb, var(--surface) 35%, var(--bg)) }
.card { position: relative; z-index: 1; width: 200px; text-align: left; padding: 8px 10px; border-radius: 4px; border: 1px solid var(--line);
  background: color-mix(in srgb, hsl(var(--h) 55% var(--team-l)) var(--team-tint), var(--surface)); display: grid; gap: 4px;
  transition: opacity .15s, box-shadow .15s }
.card:hover { border-color: hsl(var(--h) 55% var(--team-l)) }
.card.sel { border-color: var(--accent); box-shadow: 0 0 0 2px var(--accent) }
.card.src { box-shadow: 0 0 0 2px var(--warn) }
.card.dim { opacity: .28 }
.card.flag::after { content: ""; position: absolute; top: 6px; right: 6px; width: 7px; height: 7px; border-radius: 50%; background: var(--warn) }
.card.cyc::after { background: var(--danger) }
.card .top { display: flex; justify-content: space-between; gap: 6px; font-family: var(--f-mono); font-size: 11px; color: var(--muted); padding-right: 10px }
.card .t { font-weight: 500; font-size: 13px; line-height: 1.3; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden }
.card .deps { font-family: var(--f-mono); font-size: 11px; color: var(--muted); font-variant-numeric: tabular-nums }
.addcard { width: 200px; border: 1px dashed var(--line); background: none; color: var(--muted); padding: 6px; border-radius: 4px; font-size: 12.5px }
.addcard:hover { color: var(--accent); border-color: var(--accent) }

.field { display: grid; gap: 4px; margin-bottom: 12px }
.field > span { font-size: 11.5px; color: var(--muted); font-weight: 500 }
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px }
.chips { display: flex; flex-direction: column; gap: 4px; margin-bottom: 6px }
.chip { display: grid; grid-template-columns: 10px auto minmax(0,1fr) auto; gap: 7px; align-items: center; padding: 4px 4px 4px 8px; border: 1px solid var(--line); border-radius: 4px; font-size: 12.5px; background: var(--surface-2) }
.chip .k { font-family: var(--f-mono); font-size: 11.5px; color: var(--muted) }
.chip .tt { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; cursor: pointer }
.chip.bad { border-color: var(--warn) }
.dhead { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; gap: 8px }
.dhead .key { font-family: var(--f-mono); font-size: 12px; color: var(--muted) }
.sep { border: 0; border-top: 1px solid var(--line); margin: 16px 0 }
.help { color: var(--muted); font-size: 13px; display: grid; gap: 10px; max-width: 34ch }
.help b { color: var(--fg); font-weight: 600 }

.overlay { position: fixed; inset: 0; z-index: 20; background: color-mix(in srgb, var(--fg) 35%, transparent); display: grid; place-items: center;
  padding: max(16px, env(safe-area-inset-top, 0px)) max(16px, env(safe-area-inset-right, 0px)) max(16px, env(safe-area-inset-bottom, 0px)) max(16px, env(safe-area-inset-left, 0px)) }
.modal { background: var(--surface); border: 1px solid var(--line); border-radius: 6px; width: min(860px, 100%); max-height: 100%; overflow: auto; padding: 18px 20px 20px }
.modal h3 { font-family: var(--f-display); font-size: 20px; margin: 0 }
.tabs { display: flex; gap: 4px; border-bottom: 1px solid var(--line); margin: 14px 0 12px; flex-wrap: wrap }
.tabs button { border: none; background: none; padding: 7px 10px; border-bottom: 2px solid transparent; color: var(--muted); font-weight: 500 }
.tabs button.on { color: var(--fg); border-bottom-color: var(--accent) }
.out { width: 100%; min-height: 260px; font-family: var(--f-mono); font-size: 12px; white-space: pre; overflow: auto; border: 1px solid var(--line); background: var(--surface-2); border-radius: 4px; padding: 10px; resize: vertical }
.modal p { color: var(--muted); font-size: 13px; margin: 0 0 10px; max-width: 75ch }
.modal code { font-family: var(--f-mono); font-size: 12px; background: var(--surface-2); padding: 1px 4px; border-radius: 3px; color: var(--fg) }
.toast { position: fixed; left: 50%; transform: translateX(-50%); bottom: calc(18px + env(safe-area-inset-bottom, 0px)); z-index: 30; background: var(--fg); color: var(--bg); padding: 8px 14px; border-radius: 5px; font-size: 13px; max-width: calc(100% - 32px) }

@media (max-width: 1100px) { .main { grid-template-columns: 220px minmax(0,1fr) 290px } }
@media (max-width: 860px) {
  .app { height: auto; display: block }
  .main { display: flex; flex-direction: column }
  .side { border-right: 0; border-bottom: 1px solid var(--line); order: 1 }
  .board { order: 2; max-height: 70vh; border-bottom: 1px solid var(--line) }
  .detail { order: 3; border-left: 0 }
  .actions { margin-left: 0 }
}
@media (prefers-reduced-motion: reduce) { .card { transition: none } }
</style>
</head>
<body>
<div class="app">
  <header class="bar">
    <input class="name" id="pname" aria-label="Nom du programme">
    <div class="stats" id="stats"></div>
    <span class="save" id="save"></span>
    <div class="actions">
      <button class="btn" id="b-link" title="Cliquer une epic qui bloque, puis l'epic bloquée (Échap pour sortir)">Relier</button>
      <button class="btn" id="b-export">Exporter pour Jira</button>
      <button class="btn primary" id="b-new">+ Epic</button>
    </div>
  </header>
  <div id="notice"></div>
  <div class="main">
    <aside class="side">
      <section>
        <h2>Équipes</h2>
        <div class="teams" id="teams"></div>
        <form class="addteam" id="f-team"><input class="inp" id="newteam" placeholder="Nouvelle équipe" aria-label="Nom de la nouvelle équipe"><button class="btn small">Ajouter</button></form>
      </section>
      <section>
        <h2>Points d'attention</h2>
        <div class="alerts" id="alerts"></div>
      </section>
      <section class="legend">
        <h2>Lecture</h2>
        <div>Colonnes = vagues : une epic tombe dans la première vague où tous ses prérequis sont livrés.</div>
        <div><i style="border-color:var(--muted)"></i>bloque</div>
        <div><i style="border-color:var(--warn)"></i>prérequis prévu plus tard</div>
        <div><i style="border-color:var(--danger)"></i>cycle</div>
      </section>
    </aside>
    <main class="board" id="board"><div class="lanes" id="lanes"></div></main>
    <aside class="detail" id="detail"></aside>
  </div>
</div>
<div class="overlay" id="ov" hidden></div>
<div class="toast" id="toast" hidden></div>

<script>
const QUARTERS = ['', '2026-T4', '2027-T1', '2027-T2', '2027-T3', '2027-T4', '2028-T1', '2028-T2'];
const HUES = [210, 25, 150, 330, 95, 265, 0, 45, 185, 120, 290, 60];
const LS = 'epic-map-v1';
const $ = s => document.querySelector(s);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid = p => p + Math.random().toString(36).slice(2, 8);

function sample() {
  const T = (id, name, h, project) => ({ id, name, hue: h, project });
  const teams = [
    T('t1','Référentiel instruments',210,'REF'), T('t2','Booking Engine',25,'BKG'), T('t3','Sub-ledger',150,'SL'),
    T('t4','Commissions',330,'COM'), T('t5','Paiements & Settlement',95,'PAY'), T('t6','Plateforme Data',265,'DATA'),
    T('t7','Reporting réglementaire',0,'REG'), T('t8','Front Trading',45,'FRT'), T('t9','IAM & Sécurité',185,'IAM'), T('t10','QA & Release',120,'QA')];
  const E = (id, key, team, target, title, desc='') => ({ id, key, team, target, title, desc, labels: '' });
  const epics = [
    E('e1','REF-1','t1','2026-T4','Modèle instrument multi-actifs unifié','Un seul modèle pour actions, dérivés, FX et crypto.'),
    E('e2','REF-2','t1','2027-T1','API de référence instruments v2'),
    E('e11','DATA-1','t6','2026-T4','Bus d\'événements mutualisé'),
    E('e3','BKG-1','t2','2027-T1','Booking générique cross-asset'),
    E('e4','BKG-2','t2','2027-T1','Événements de booking publiés sur le bus'),
    E('e5','SL-1','t3','2027-T1','Schéma sub-ledger cross-asset'),
    E('e6','SL-2','t3','2027-T2','Alimentation du sub-ledger par les events de booking'),
    E('e7','COM-1','t4','2027-T2','Calcul des commissions sur le nouveau booking'),
    E('e12','DATA-2','t6','2027-T2','Entrepôt analytique sub-ledger'),
    E('e8','COM-2','t4','2027-T3','Monitoring des commissions en temps réel'),
    E('e9','PAY-1','t5','2027-T2','Instructions de settlement depuis le sub-ledger'),
    E('e10','REG-1','t7','2027-T1','Reporting EMIR / FinfraG sur le nouveau modèle'),
    E('e14','IAM-1','t9','2026-T4','Habilitations fines par desk'),
    E('e13','FRT-1','t8','2027-T2','Écrans de saisie d\'ordres multi-actifs'),
    E('e15','QA-1','t10','2027-T3','Campagne de non-régression bout en bout')];
  const D = [['e1','e2'],['e2','e3'],['e3','e4'],['e11','e4'],['e1','e5'],['e4','e6'],['e5','e6'],['e4','e7'],['e7','e8'],['e12','e8'],
    ['e6','e12'],['e6','e9'],['e12','e10'],['e2','e13'],['e3','e13'],['e14','e13'],['e6','e15'],['e7','e15'],['e9','e15'],['e13','e15']];
  return { v: 1, example: true, name: 'Programme sub-ledger cross-asset', teams, epics, deps: D.map(([from, to]) => ({ from, to })) };
}

let S = null, sel = null, openTeam = null, linkMode = false, linkFrom = null, A = null;
let docRef = null, saveTimer = null, saveState = '';

try { const raw = localStorage.getItem(LS); if (raw) S = JSON.parse(raw); } catch (e) {}
if (!S || !Array.isArray(S.epics)) S = sample();

/* ---------- analyse du graphe ---------- */
function analyze() {
  const ids = S.epics.map(e => e.id), byId = Object.fromEntries(S.epics.map(e => [e.id, e]));
  const out = {}, inn = {}; ids.forEach(i => { out[i] = []; inn[i] = []; });
  S.deps = S.deps.filter(d => byId[d.from] && byId[d.to] && d.from !== d.to);
  S.deps.forEach(d => { out[d.from].push(d.to); inn[d.to].push(d.from); });
  // Tarjan SCC
  let idx = 0; const st = [], on = {}, num = {}, low = {}, comp = {}; const sccs = [];
  const strong = v => { num[v] = low[v] = idx++; st.push(v); on[v] = true;
    for (const w of out[v]) { if (num[w] === undefined) { strong(w); low[v] = Math.min(low[v], low[w]); } else if (on[w]) low[v] = Math.min(low[v], num[w]); }
    if (low[v] === num[v]) { const c = []; let w; do { w = st.pop(); on[w] = false; comp[w] = sccs.length; c.push(w); } while (w !== v); sccs.push(c); } };
  ids.forEach(v => { if (num[v] === undefined) strong(v); });
  const cyc = new Set(); sccs.forEach(c => { if (c.length > 1) c.forEach(v => cyc.add(v)); });
  // niveaux = plus long chemin sur le graphe condensé (Tarjan renvoie un ordre topologique inverse)
  const cl = new Array(sccs.length).fill(0);
  for (let c = sccs.length - 1; c >= 0; c--) for (const v of sccs[c]) for (const w of out[v]) if (comp[w] !== c) cl[comp[w]] = Math.max(cl[comp[w]], cl[c] + 1);
  const level = {}; ids.forEach(v => level[v] = cl[comp[v]]);
  const qi = q => QUARTERS.indexOf(q || '');
  const alerts = [], lateEdge = new Set(), flagged = new Set();
  sccs.filter(c => c.length > 1).forEach(c => alerts.push({ lvl: 'danger', label: 'Cycle', ids: c, text: c.map(i => `<span class="k">${esc(byId[i].key)}</span>`).join(' ↔ ') + ' se bloquent mutuellement' }));
  S.deps.forEach(d => { const a = byId[d.from], b = byId[d.to]; const qa = qi(a.target), qb = qi(b.target);
    if (qa > 0 && qb > 0 && qa > qb) { lateEdge.add(d.from + '>' + d.to); flagged.add(d.to);
      alerts.push({ lvl: 'warn', label: 'Planning incohérent', ids: [d.to, d.from], text: `<span class="k">${esc(b.key)}</span> (${b.target}) attend <span class="k">${esc(a.key)}</span> prévu en ${a.target}` }); }
    else if (qa > 0 && qa === qb && a.team !== b.team) alerts.push({ lvl: 'info', label: 'Même trimestre, autre équipe', ids: [d.to, d.from], text: `<span class="k">${esc(b.key)}</span> et son prérequis <span class="k">${esc(a.key)}</span> livrent en ${a.target}` }); });
  S.epics.forEach(e => { if (!e.target) alerts.push({ lvl: 'info', label: 'Sans trimestre', ids: [e.id], text: `<span class="k">${esc(e.key)}</span> ${esc(e.title || 'Sans titre')}` }); });
  const order = { danger: 0, warn: 1, info: 2 }; alerts.sort((a, b) => order[a.lvl] - order[b.lvl]);
  const levels = Math.max(1, ...Object.values(level).map(l => l + 1));
  return { byId, out, inn, level, levels, cyc, lateEdge, flagged, alerts };
}
function reach(start, adj) { const seen = new Set(), q = [start]; while (q.length) { const v = q.pop(); for (const w of adj[v] || []) if (!seen.has(w)) { seen.add(w); q.push(w); } } return seen; }

/* ---------- persistance ---------- */
function persist() {
  S.updatedAt = Date.now();
  try { localStorage.setItem(LS, JSON.stringify(S)); } catch (e) {}
  clearTimeout(saveTimer);
  if (docRef) { setSave('Enregistrement…'); saveTimer = setTimeout(async () => {
    try { await docRef.set({ plan: JSON.stringify(S), updatedAt: S.updatedAt }); setSave('Enregistré'); }
    catch (e) { setSave('Enregistré dans ce navigateur seulement'); } }, 700); }
  else setSave('Enregistré dans ce navigateur');
}
function setSave(t) { saveState = t; $('#save').textContent = t; }
setSave('Enregistré dans ce navigateur');

/* ---------- mutations ---------- */
function change(fn, opts = {}) { fn(); if (S.example && !opts.keepExample) S.example = false; persist(); render(); }
function team(id) { return S.teams.find(t => t.id === id); }
function nextKey(teamId) {
  const t = team(teamId); const pre = (t?.project || (t?.name || 'EP').normalize('NFD').replace(/[^A-Za-z]/g, '').slice(0, 3)).toUpperCase() || 'EP';
  let n = 1; const keys = new Set(S.epics.map(e => e.key)); while (keys.has(`${pre}-${n}`)) n++; return `${pre}-${n}`;
}
function addEpic(teamId) {
  teamId = teamId || (sel && A.byId[sel]?.team) || S.teams[0]?.id || '';
  const e = { id: uid('e'), key: nextKey(teamId), team: teamId, target: '', title: '', desc: '', labels: '' };
  change(() => S.epics.push(e)); select(e.id); setTimeout(() => $('#d-title')?.focus(), 30);
}
function addDep(from, to) {
  if (from === to) return;
  if (S.deps.some(d => d.from === from && d.to === to)) return toast('Ce lien existe déjà');
  if (from === to || reach(to, A.out).has(from)) return toast(`Lien refusé : ${A.byId[to].key} bloque déjà ${A.byId[from].key}, cela créerait un cycle`);
  change(() => S.deps.push({ from, to })); toast(`${A.byId[from].key} bloque maintenant ${A.byId[to].key}`);
}
function delDep(from, to) { change(() => S.deps = S.deps.filter(d => !(d.from === from && d.to === to))); }

/* ---------- rendu ---------- */
function render() {
  A = analyze();
  $('#pname').value = S.name || '';
  const cross = S.deps.filter(d => A.byId[d.from].team !== A.byId[d.to].team).length;
  $('#stats').innerHTML = `<span><b>${S.epics.length}</b> epics</span><span><b>${S.teams.length}</b> équipes</span><span><b>${S.deps.length}</b> dépendances dont <b>${cross}</b> inter-équipes</span><span><b>${A.levels}</b> vagues</span>`;
  $('#b-link').classList.toggle('on', linkMode);
  let n = '';
  if (linkMode) n = `<div class="notice link">${linkFrom ? `<span><b>${esc(A.byId[linkFrom]?.key)}</b> sélectionnée. Cliquez maintenant l'epic qu'elle bloque.</span>` : '<span>Mode liaison : cliquez d\'abord l\'epic qui <b>bloque</b>, puis celle qui <b>attend</b>.</span>'}<button class="btn small" data-act="endlink">Terminer</button></div>`;
  else if (S.example) n = `<div class="notice"><span>Ceci est un <b>programme d'exemple</b> pour montrer l'outil. Modifiez-le directement ou partez d'une page blanche.</span><button class="btn small" data-act="blank">Page blanche (garder les équipes)</button><button class="btn small" data-act="wipe">Tout vider</button></div>`;
  $('#notice').innerHTML = n;
  setSave(saveState || $('#save').textContent);
  renderTeams(); renderAlerts(); renderBoard(); renderDetail();
}

function renderTeams() {
  const cnt = {}; S.epics.forEach(e => cnt[e.team] = (cnt[e.team] || 0) + 1);
  $('#teams').innerHTML = S.teams.map(t => `
    <div class="team ${openTeam === t.id ? 'open' : ''}" data-team="${t.id}" style="--h:${t.hue}" role="button" tabindex="0">
      <span class="dot"></span><span class="tn">${esc(t.name)}</span><span class="tc">${cnt[t.id] || 0}</span></div>
    ${openTeam === t.id ? `<div class="team-edit" style="--h:${t.hue}">
      <label for="tn-${t.id}">Nom</label><input class="inp" id="tn-${t.id}" data-tf="name" data-id="${t.id}" value="${esc(t.name)}">
      <label for="tp-${t.id}">Clé projet Jira</label><input class="inp" id="tp-${t.id}" data-tf="project" data-id="${t.id}" value="${esc(t.project || '')}" placeholder="ex. BKG">
      <div class="hues">${HUES.map(h => `<button style="--h:${h}" class="${h === t.hue ? 'sel' : ''}" data-hue="${h}" data-id="${t.id}" aria-label="Couleur ${h}"></button>`).join('')}</div>
      <div class="row">${cnt[t.id] ? `<span class="empty">Déplacez ses ${cnt[t.id]} epics pour pouvoir la supprimer</span>` : `<button class="btn small danger" data-act="delteam" data-id="${t.id}">Supprimer l'équipe</button>`}</div>
    </div>` : ''}`).join('') || '<div class="empty">Ajoutez vos équipes pour créer des couloirs.</div>';
}

function renderAlerts() {
  $('#alerts').innerHTML = A.alerts.length ? A.alerts.slice(0, 30).map((a, i) =>
    `<button class="alert ${a.lvl}" data-alert="${i}"><span class="lvl">${a.label}</span>${a.text}</button>`).join('')
    + (A.alerts.length > 30 ? `<div class="empty">+ ${A.alerts.length - 30} autres</div>` : '')
    : '<div class="empty">Aucun cycle ni incohérence de planning.</div>';
}

function renderBoard() {
  const L = A.levels, lanes = $('#lanes');
  lanes.style.gridTemplateColumns = `190px repeat(${L}, 244px)`;
  let h = `<div class="colhead" style="left:0;z-index:4">Équipe</div>`;
  for (let l = 0; l < L; l++) { const c = S.epics.filter(e => A.level[e.id] === l).length; h += `<div class="colhead">Vague ${l + 1}<small>${c} epic${c > 1 ? 's' : ''}${l === 0 ? ' · sans prérequis' : ''}</small></div>`; }
  let related = null;
  if (sel && A.byId[sel]) related = new Set([sel, ...reach(sel, A.out), ...reach(sel, A.inn)]);
  const teamsShown = [...S.teams]; if (S.epics.some(e => !team(e.team))) teamsShown.push({ id: '', name: 'Sans équipe', hue: 220 });
  teamsShown.forEach((t, ti) => {
    const ep = S.epics.filter(e => (team(e.team) ? e.team : '') === t.id);
    const ext = S.deps.filter(d => A.byId[d.to].team === t.id && A.byId[d.from].team !== t.id).length;
    const alt = ti % 2 ? 'lane-alt' : '';
    h += `<div class="lanehead ${alt}" style="--h:${t.hue}"><span class="ln"><span class="dot"></span>${esc(t.name)}</span><span class="meta">${ep.length} epics · attend ${ext} livrable${ext > 1 ? 's' : ''} externe${ext > 1 ? 's' : ''}</span></div>`;
    for (let l = 0; l < L; l++) {
      const cards = ep.filter(e => A.level[e.id] === l).sort((a, b) => QUARTERS.indexOf(a.target) - QUARTERS.indexOf(b.target) || a.key.localeCompare(b.key));
      h += `<div class="cell ${alt}">${cards.map(e => cardHTML(e, t, related)).join('')}${l === 0 && t.id ? `<button class="addcard" data-add="${t.id}">+ Epic ${esc(t.name)}</button>` : ''}</div>`;
    }
  });
  lanes.innerHTML = h + '<svg id="edges"></svg>';
  requestAnimationFrame(drawEdges);
}
function cardHTML(e, t, related) {
  const cls = ['card']; if (sel === e.id) cls.push('sel'); if (linkFrom === e.id) cls.push('src'); if (related && !related.has(e.id)) cls.push('dim');
  if (A.cyc.has(e.id)) cls.push('flag', 'cyc'); else if (A.flagged.has(e.id)) cls.push('flag');
  return `<button class="${cls.join(' ')}" data-epic="${e.id}" style="--h:${t.hue}">
    <span class="top"><span>${esc(e.key)}</span><span>${esc(e.target || '—')}</span></span>
    <span class="t">${esc(e.title || 'Sans titre')}</span>
    <span class="deps" title="bloquée par / bloque">← ${A.inn[e.id].length} &nbsp; → ${A.out[e.id].length}</span></button>`;
}
function drawEdges() {
  const lanes = $('#lanes'), svg = $('#edges'); if (!svg) return;
  const w = lanes.getBoundingClientRect(); svg.setAttribute('width', lanes.scrollWidth); svg.setAttribute('height', lanes.scrollHeight);
  const pos = {}; lanes.querySelectorAll('[data-epic]').forEach(el => { const r = el.getBoundingClientRect(); pos[el.dataset.epic] = { l: r.left - w.left, r: r.right - w.left, y: r.top - w.top + r.height / 2 }; });
  let related = null; if (sel && A.byId[sel]) related = new Set([sel, ...reach(sel, A.out), ...reach(sel, A.inn)]);
  const css = getComputedStyle(document.documentElement);
  const col = { n: css.getPropertyValue('--muted'), w: css.getPropertyValue('--warn'), d: css.getPropertyValue('--danger'), a: css.getPropertyValue('--accent') };
  let defs = '<defs>' + Object.entries(col).map(([k, c]) => `<marker id="m-${k}" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L8 4L0 8z" fill="${c.trim()}"/></marker>`).join('') + '</defs>';
  let paths = '';
  S.deps.forEach(d => { const a = pos[d.from], b = pos[d.to]; if (!a || !b) return;
    const isCyc = A.cyc.has(d.from) && A.cyc.has(d.to), isLate = A.lateEdge.has(d.from + '>' + d.to);
    const hot = related && related.has(d.from) && related.has(d.to) && (d.from === sel || d.to === sel || (reach(sel, A.out).has(d.to) && (d.from === sel || reach(sel, A.out).has(d.from))) || (reach(sel, A.inn).has(d.from) && (d.to === sel || reach(sel, A.inn).has(d.to))));
    const k = isCyc ? 'd' : isLate ? 'w' : hot ? 'a' : 'n';
    const x1 = a.r, y1 = a.y, x2 = b.l - 2, y2 = b.y; const dx = Math.max(50, Math.abs(x2 - x1) / 2);
    const op = related && !hot && !isCyc ? .12 : (k === 'n' ? .55 : .95);
    paths += `<path d="M${x1} ${y1} C${x1 + dx} ${y1} ${x2 - dx} ${y2} ${x2} ${y2}" fill="none" stroke="${col[k].trim()}" stroke-width="${hot || k !== 'n' ? 2 : 1.4}" opacity="${op}" marker-end="url(#m-${k})"${isCyc ? ' stroke-dasharray="5 4"' : ''}/>`; });
  svg.innerHTML = defs + paths;
}

function optEpics(exclude) {
  return S.teams.map(t => { const ep = S.epics.filter(e => e.team === t.id && !exclude.has(e.id)); if (!ep.length) return '';
    return `<optgroup label="${esc(t.name)}">${ep.map(e => `<option value="${e.id}">${esc(e.key)} · ${esc(e.title || 'Sans titre')}</option>`).join('')}</optgroup>`; }).join('');
}
function chip(id, from, to, bad) {
  const e = A.byId[id], t = team(e.team) || { hue: 220, name: '' };
  return `<div class="chip ${bad ? 'bad' : ''}" style="--h:${t.hue}"><span class="dot"></span><span class="k">${esc(e.key)}</span><span class="tt" data-goto="${id}" title="${esc(t.name)} · ${esc(e.target || 'sans trimestre')}">${esc(e.title || 'Sans titre')}</span><button class="iconbtn" data-deldep="${from}>${to}" aria-label="Retirer le lien">✕</button></div>`;
}
function renderDetail() {
  const d = $('#detail'); const e = sel && A.byId[sel];
  if (!e) { d.innerHTML = `<h2>Fiche epic</h2><div class="help">
    <div><b>Créer</b> : « + Epic » en haut, ou « + Epic » au début de chaque couloir.</div>
    <div><b>Relier</b> : sélectionnez une epic et ajoutez ses prérequis ici, ou activez « Relier » et cliquez deux cartes (celle qui bloque, puis celle qui attend).</div>
    <div><b>Analyser</b> : cliquez une carte pour isoler sa chaîne amont et aval. Les cycles et les prérequis planifiés trop tard remontent dans les points d'attention.</div>
    <div><b>Reporter dans Jira</b> : « Exporter pour Jira » génère un CSV importable, avec les liens « Blocks ».</div></div>`; return; }
  const ex = new Set([e.id, ...A.inn[e.id], ...A.out[e.id]]);
  d.innerHTML = `
    <div class="dhead"><span class="key">${esc(e.key)} · vague ${A.level[e.id] + 1}</span><button class="iconbtn" data-act="close" aria-label="Fermer la fiche">✕</button></div>
    <label class="field"><span>Titre</span><input class="inp" id="d-title" data-f="title" value="${esc(e.title)}" placeholder="Ce que l'epic livre"></label>
    <div class="grid2">
      <label class="field"><span>Clé brouillon</span><input class="inp" id="d-key" data-f="key" value="${esc(e.key)}"></label>
      <label class="field"><span>Trimestre cible</span><select class="inp" id="d-target" data-f="target">${QUARTERS.map(q => `<option value="${q}" ${q === e.target ? 'selected' : ''}>${q || '—'}</option>`).join('')}</select></label>
    </div>
    <label class="field"><span>Équipe</span><select class="inp" id="d-team" data-f="team">${S.teams.map(t => `<option value="${t.id}" ${t.id === e.team ? 'selected' : ''}>${esc(t.name)}</option>`).join('')}</select></label>
    <label class="field"><span>Description</span><textarea class="inp" id="d-desc" data-f="desc" placeholder="Périmètre, critères de fin">${esc(e.desc)}</textarea></label>
    <label class="field"><span>Labels (séparés par des espaces)</span><input class="inp" id="d-labels" data-f="labels" value="${esc(e.labels)}" placeholder="ex. PI-27-1 migration"></label>
    <hr class="sep">
    <div class="field"><span>Bloquée par (${A.inn[e.id].length})</span>
      <div class="chips">${A.inn[e.id].map(f => chip(f, f, e.id, A.lateEdge.has(f + '>' + e.id))).join('') || '<span class="empty">Aucun prérequis</span>'}</div>
      <select class="inp" id="d-addin" aria-label="Ajouter un prérequis"><option value="">+ Ajouter un prérequis…</option>${optEpics(ex)}</select></div>
    <div class="field"><span>Bloque (${A.out[e.id].length})</span>
      <div class="chips">${A.out[e.id].map(t => chip(t, e.id, t, A.lateEdge.has(e.id + '>' + t))).join('') || '<span class="empty">Ne bloque rien</span>'}</div>
      <select class="inp" id="d-addout" aria-label="Ajouter une epic bloquée"><option value="">+ Ajouter une epic bloquée…</option>${optEpics(ex)}</select></div>
    <hr class="sep">
    <div class="row" id="delzone"><button class="btn small danger" data-act="askdel">Supprimer l'epic</button></div>`;
}

function select(id) { sel = id; render(); if (id) { const el = document.querySelector(`[data-epic="${id}"]`); el?.scrollIntoView({ block: 'nearest', inline: 'nearest' }); } }
let toastT; function toast(t) { const el = $('#toast'); el.textContent = t; el.hidden = false; clearTimeout(toastT); toastT = setTimeout(() => el.hidden = true, 3200); }

/* ---------- export ---------- */
function csvCell(v) { return '"' + String(v ?? '').replace(/"/g, '""') + '"'; }
function buildCSV(withText) {
  const maxOut = Math.max(1, ...S.epics.map(e => A.out[e.id].length));
  const head = ['Issue Id', 'Project Key', 'Issue Type', 'Summary', 'Epic Name', 'Description', 'Team', 'Labels', 'Target Quarter', ...Array(maxOut).fill('Blocks')];
  const num = Object.fromEntries(S.epics.map((e, i) => [e.id, i + 1]));
  const rows = S.epics.map(e => { const t = team(e.team);
    let desc = e.desc || '';
    if (withText) { const a = A.inn[e.id].map(i => `${A.byId[i].key} ${A.byId[i].title} (${team(A.byId[i].team)?.name || '?'})`), b = A.out[e.id].map(i => `${A.byId[i].key} ${A.byId[i].title} (${team(A.byId[i].team)?.name || '?'})`);
      desc += `\n\nRéf. brouillon : ${e.key}` + (a.length ? `\nBloquée par :\n- ${a.join('\n- ')}` : '') + (b.length ? `\nBloque :\n- ${b.join('\n- ')}` : ''); }
    const labels = [e.labels, e.target ? 'cible-' + e.target : ''].join(' ').trim().split(/\s+/).filter(Boolean).join(' ');
    const out = A.out[e.id].map(i => num[i]); while (out.length < maxOut) out.push('');
    return [num[e.id], t?.project || '', 'Epic', e.title || e.key, e.title || e.key, desc.trim(), t?.name || '', labels, e.target || '', ...out]; });
  return [head, ...rows].map(r => r.map(csvCell).join(',')).join('\r\n');
}
function buildText() {
  return `${S.name}\n${'='.repeat((S.name || '').length)}\n\n` + S.teams.map(t => { const ep = S.epics.filter(e => e.team === t.id); if (!ep.length) return '';
    return `## ${t.name}${t.project ? ' [' + t.project + ']' : ''}\n` + ep.map(e => `- ${e.key} · ${e.title || 'Sans titre'} (${e.target || 'sans trimestre'}, vague ${A.level[e.id] + 1})`
      + A.inn[e.id].map(i => `\n    bloquée par ${A.byId[i].key} · ${A.byId[i].title} (${team(A.byId[i].team)?.name || '?'})`).join('')).join('\n'); }).filter(Boolean).join('\n\n');
}
let exTab = 'csv', exText = true;
function openExport() {
  const ov = $('#ov'); const body = exTab === 'csv' ? buildCSV(exText) : exTab === 'json' ? JSON.stringify(S, null, 2) : exTab === 'txt' ? buildText() : '';
  const files = { csv: 'epics-jira.csv', json: 'epics-brouillon.json', txt: 'epics-dependances.txt' };
  ov.innerHTML = `<div class="modal" role="dialog" aria-modal="true" aria-labelledby="ex-t">
    <div class="row" style="justify-content:space-between"><h3 id="ex-t">Exporter</h3><button class="iconbtn" data-act="closeov" aria-label="Fermer">✕</button></div>
    <div class="tabs">${[['csv','CSV import Jira'],['txt','Liste lisible'],['json','Sauvegarde JSON'],['import','Importer un JSON']].map(([k,l]) => `<button class="${exTab === k ? 'on' : ''}" data-tab="${k}">${l}</button>`).join('')}</div>
    ${exTab === 'csv' ? `<p>Dans Jira : <code>Paramètres système → Importation externe → CSV</code>. Associez <code>Issue Id</code> à « Issue Id », chaque colonne <code>Blocks</code> au lien « Blocks » (sens sortant), <code>Project Key</code> à « Project key » pour répartir les epics dans les projets d'équipe. <code>Team</code> et <code>Target Quarter</code> peuvent aller vers un champ personnalisé ou être ignorées : le trimestre est aussi en label.</p>
      <label class="row" style="margin-bottom:10px;font-size:13px"><input type="checkbox" id="ex-txt" ${exText ? 'checked' : ''}> Recopier les dépendances dans la description (filet de sécurité si le mapping des liens échoue)</label>` : ''}
    ${exTab === 'json' ? '<p>Copie complète du brouillon, à garder de côté ou à réimporter ici.</p>' : ''}
    ${exTab === 'txt' ? '<p>Vue par équipe, pratique pour un message ou une réunion de synchronisation.</p>' : ''}
    ${exTab === 'import' ? `<p>Collez un JSON exporté depuis cet outil. Il remplace le brouillon actuel.</p><textarea class="out" id="imp" placeholder='{"name": …, "teams": [...], "epics": [...], "deps": [...]}'></textarea><div class="row" style="margin-top:10px"><button class="btn primary" data-act="doimport">Remplacer le brouillon</button></div>`
      : `<textarea class="out" id="exout" readonly>${esc(body)}</textarea>
      <div class="row" style="margin-top:10px"><button class="btn primary" data-act="copy">Copier</button><button class="btn" data-act="dl" data-file="${files[exTab]}" id="dlbtn">Télécharger ${files[exTab]}</button></div>`}
  </div>`;
  ov.hidden = false;
}

/* ---------- événements ---------- */
document.addEventListener('click', async ev => {
  const t = ev.target.closest('[data-epic],[data-add],[data-team],[data-hue],[data-act],[data-alert],[data-goto],[data-deldep],[data-tab]'); if (!t) return;
  if (t.dataset.epic) { const id = t.dataset.epic;
    if (linkMode) { if (!linkFrom) { linkFrom = id; render(); } else { const f = linkFrom; linkFrom = null; if (f !== id) addDep(f, id); else render(); } return; }
    select(sel === id ? null : id); return; }
  if (t.dataset.add !== undefined) return addEpic(t.dataset.add);
  if (t.dataset.hue) return change(() => team(t.dataset.id).hue = +t.dataset.hue);
  if (t.dataset.team !== undefined && !t.dataset.act) { openTeam = openTeam === t.dataset.team ? null : t.dataset.team; renderTeams(); return; }
  if (t.dataset.alert) { const a = A.alerts[+t.dataset.alert]; return select(a.ids[0]); }
  if (t.dataset.goto) return select(t.dataset.goto);
  if (t.dataset.deldep) { const [f, to] = t.dataset.deldep.split('>'); return delDep(f, to); }
  if (t.dataset.tab) { exTab = t.dataset.tab; return openExport(); }
  const act = t.dataset.act;
  if (act === 'close') select(null);
  else if (act === 'endlink') { linkMode = false; linkFrom = null; render(); }
  else if (act === 'blank') change(() => { S.epics = []; S.deps = []; S.name = 'Nouveau programme'; sel = null; });
  else if (act === 'wipe') change(() => { S.epics = []; S.deps = []; S.teams = []; S.name = 'Nouveau programme'; sel = null; });
  else if (act === 'delteam') { change(() => S.teams = S.teams.filter(x => x.id !== t.dataset.id)); openTeam = null; }
  else if (act === 'askdel') $('#delzone').innerHTML = `<span class="empty">Supprimer ${esc(A.byId[sel].key)} et ses ${A.inn[sel].length + A.out[sel].length} liens ?</span><button class="btn small danger" data-act="dodel">Supprimer</button><button class="btn small" data-act="nodel">Annuler</button>`;
  else if (act === 'nodel') renderDetail();
  else if (act === 'dodel') { const id = sel; sel = null; change(() => { S.epics = S.epics.filter(e => e.id !== id); S.deps = S.deps.filter(d => d.from !== id && d.to !== id); }); }
  else if (act === 'closeov') $('#ov').hidden = true;
  else if (act === 'copy') { const ta = $('#exout'); try { await navigator.clipboard.writeText(ta.value); toast('Copié dans le presse-papiers'); } catch (e) { ta.focus(); ta.select(); toast('Sélectionné : faites Ctrl/Cmd + C'); } }
  else if (act === 'dl') { const data = (t.dataset.file.endsWith('.csv') ? '\ufeff' : '') + $('#exout').value; const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([data], { type: 'text/plain;charset=utf-8' })); a.download = t.dataset.file; document.body.appendChild(a); a.click(); a.remove(); setTimeout(() => URL.revokeObjectURL(a.href), 1000); }
  else if (act === 'doimport') { try { const p = JSON.parse($('#imp').value); if (!Array.isArray(p.epics) || !Array.isArray(p.teams) || !Array.isArray(p.deps)) throw 0;
      S = p; S.example = false; sel = null; persist(); render(); $('#ov').hidden = true; toast(`${p.epics.length} epics importées`); } catch (e) { toast('JSON illisible : il doit contenir teams, epics et deps'); } }
});
$('#ov').addEventListener('click', e => { if (e.target.id === 'ov') $('#ov').hidden = true; });
$('#ov').addEventListener('change', e => { if (e.target.id === 'ex-txt') { exText = e.target.checked; openExport(); } });
$('#b-new').onclick = () => addEpic();
$('#b-link').onclick = () => { linkMode = !linkMode; linkFrom = null; render(); };
$('#b-export').onclick = () => { exTab = 'csv'; openExport(); };
$('#pname').addEventListener('change', e => change(() => S.name = e.target.value.trim() || 'Programme'));
$('#f-team').addEventListener('submit', ev => { ev.preventDefault(); const v = $('#newteam').value.trim(); if (!v) return;
  const used = new Set(S.teams.map(t => t.hue)); const hue = HUES.find(h => !used.has(h)) ?? HUES[S.teams.length % HUES.length];
  change(() => S.teams.push({ id: uid('t'), name: v, hue, project: '' })); $('#newteam').value = ''; $('#newteam').focus(); });
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') { if (!$('#ov').hidden) $('#ov').hidden = true; else if (linkMode) { linkMode = false; linkFrom = null; render(); } else if (sel) select(null); }
  if (e.key === 'Enter' && e.target.closest('.team') && !e.target.closest('.team-edit')) e.target.click();
});
// champs de la fiche et des équipes : enregistrement à la saisie, re-rendu sans perdre le focus
document.addEventListener('input', e => {
  const f = e.target.dataset.f, tf = e.target.dataset.tf;
  if (f && sel && ['title', 'key', 'desc', 'labels'].includes(f)) { A.byId[sel][f] = e.target.value; if (S.example) S.example = false; persist(); renderBoard(); }
  if (tf) { const t = team(e.target.dataset.id); t[tf] = tf === 'project' ? e.target.value.toUpperCase().replace(/[^A-Z0-9_]/g, '') : e.target.value; persist(); renderBoard(); }
});
document.addEventListener('change', e => {
  const f = e.target.dataset.f;
  if (f === 'target' || f === 'team') { if (f === 'team' && A.byId[sel].key.split('-')[0] !== (team(e.target.value)?.project || '').toUpperCase()) {} change(() => A.byId[sel][f] = e.target.value); }
  if (e.target.dataset.tf) render();
  if (e.target.id === 'd-addin' && e.target.value) addDep(e.target.value, sel);
  if (e.target.id === 'd-addout' && e.target.value) addDep(sel, e.target.value);
});
new ResizeObserver(() => drawEdges()).observe($('#lanes'));
window.addEventListener('resize', drawEdges);
if (document.fonts) document.fonts.ready.then(drawEdges);
render();
</script>
</body>
</html>

````
