Welcome to the Experiment wiki!
`<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Parcours IA Développeurs — Recherche de Beta-Testeurs | Nicolas Vigner</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@700;800;900&family=Space+Grotesk:wght@500;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --ink-black:#001219; --dark-teal:#005f73; --dark-cyan:#0a9396;
  --pearl-aqua:#94d2bd; --wheat:#e9d8a6; --golden-orange:#ee9b00;
  --burnt-caramel:#ca6702; --rusty-spice:#bb3e03; --oxidized-iron:#ae2012; --brown-red:#9b2226;
  --font-display:'Unbounded',sans-serif; --font-title:'Space Grotesk',sans-serif;
  --font-body:'Inter',sans-serif; --font-mono:'JetBrains Mono',monospace;
  --ctx-color:#ae2012; --ctx-text:#fff;
}
*{box-sizing:border-box;}
body{font-family:var(--font-body);margin:0;background:#fff;color:var(--ink-black);line-height:1.75;}
main{max-width:1100px;margin:auto;padding:0 2rem 4rem;}
p{margin:0 0 .9rem;}
h2{font-family:var(--font-title);font-weight:700;margin:0;}
h3{font-family:var(--font-title);font-weight:700;margin-top:0;}
h4{font-family:var(--font-title);font-weight:700;}
table{width:100%;border-collapse:collapse;margin:1rem 0;font-size:.87rem;}
td,th{border:1px solid #ddd;padding:.65rem .85rem;text-align:left;}
th{background:#f4f4f4;font-family:var(--font-title);}

/* LOGO */
.diamond{position:relative;flex-shrink:0;}
.diamond .ring{position:absolute;inset:0;background:var(--dark-cyan);clip-path:polygon(50% 0,100% 50%,50% 100%,0 50%);}
.diamond .core{position:absolute;background:var(--ink-black);clip-path:polygon(50% 0,100% 50%,50% 100%,0 50%);display:flex;align-items:center;justify-content:center;}
.diamond .core span{font-family:var(--font-display);font-weight:900;color:var(--dark-cyan);}
.diamond.size-md{width:42px;height:42px;} .diamond.size-md .core{inset:4px;} .diamond.size-md .core span{font-size:1rem;}
.lockup-h{display:flex;align-items:center;gap:1rem;}
.wordmark{font-family:var(--font-display);font-weight:900;color:#fff;letter-spacing:-.01em;}
.wordmark .accent{color:var(--dark-cyan);}
.wordmark.md{font-size:1.35rem;}

/* NAV */
.toc{position:sticky;top:0;background:#fff;z-index:50;padding:.8rem 2rem;border-bottom:1px solid #eee;display:flex;gap:1.1rem;flex-wrap:wrap;align-items:center;font-family:var(--font-title);font-size:.8rem;font-weight:700;}
.toc a{color:var(--dark-teal);text-decoration:none;white-space:nowrap;}
.toc a:hover{color:var(--ctx-color);}
.toc .sep{color:#ccc;}

/* HERO */
.hero{position:relative;background:var(--ink-black);padding:2.4rem 2rem 2.8rem;overflow:hidden;}
.hero-blob{position:absolute;top:-70px;right:-70px;width:280px;height:280px;border-radius:50%;background:var(--ctx-color);overflow:hidden;z-index:0;}
.blob-texture{position:absolute;inset:0;opacity:.6;background-image:linear-gradient(#e9d8a6 1.5px,transparent 1.5px),linear-gradient(90deg,#e9d8a6 1.5px,transparent 1.5px);background-size:14px 14px;}
.hero-content{position:relative;z-index:2;}
.hero-title{position:relative;z-index:2;margin-top:1.3rem;}
.hero-title h1{font-family:var(--font-display);font-weight:900;font-size:2.1rem;color:#fff;line-height:1.25;max-width:78%;margin:0;}
.hero-psych{position:relative;z-index:2;font-family:var(--font-title);font-style:italic;color:#fff;opacity:.8;font-size:.88rem;margin-top:.7rem;max-width:75%;}
.context-stamp{position:absolute;top:20px;right:26px;z-index:3;background:var(--ctx-color);color:#fff;padding:.5rem 1rem;border-radius:8px;font-family:var(--font-title);font-weight:800;font-size:.72rem;text-transform:uppercase;transform:rotate(5deg);box-shadow:0 8px 18px rgba(0,0,0,.35);white-space:nowrap;}

.doc-meta{display:flex;gap:1.5rem;font-family:var(--font-mono);font-size:.75rem;color:#666;margin:1.5rem 0;flex-wrap:wrap;}
.doc-footer{padding:.9rem 2rem;background:#fafafa;border-top:1px solid #eee;font-size:.78rem;font-family:var(--font-mono);color:#666;text-align:center;}

/* ACCORDÉON */
.cq-accordion{border:1px solid #e2e2e2;border-radius:14px;overflow:hidden;margin:1.4rem 0;box-shadow:0 8px 22px rgba(0,0,0,.07);scroll-margin-top:80px;}
.cq-summary{cursor:pointer;list-style:none;padding:1.1rem 1.5rem;display:flex;align-items:center;justify-content:space-between;background:#fafafa;font-family:var(--font-title);font-weight:700;font-size:1.05rem;border-left:8px solid var(--ctx-color);}
.cq-summary::-webkit-details-marker{display:none;}
.cq-summary .cq-title{display:flex;align-items:center;gap:.7rem;}
.cq-badge{font-family:var(--font-mono);font-size:.68rem;background:var(--ctx-color);color:#fff;padding:.2rem .6rem;border-radius:6px;}
.cq-arrow{font-size:.8rem;color:#999;transition:transform .2s;}
details[open]>.cq-summary .cq-arrow{transform:rotate(90deg);}
.cq-body{padding:1.6rem 1.8rem;}

.cq-accordion.sub{margin:1.1rem 0;box-shadow:0 5px 14px rgba(0,0,0,.06);}
.cq-accordion.sub>.cq-summary{padding:.9rem 1.3rem;font-size:.95rem;border-left-width:6px;}
.cq-accordion.sub>.cq-body{padding:1.3rem 1.5rem;}

/* STEPPER */
.stepper{display:flex;flex-direction:column;gap:0;max-width:440px;margin:1.2rem auto;}
.stepper-v-item{display:flex;align-items:center;gap:1rem;padding:.7rem 0;}
.stepper-v-item .dot{width:42px;height:42px;border-radius:50%;color:#fff;display:flex;align-items:center;justify-content:center;font-family:var(--font-display);font-weight:800;font-size:1rem;flex-shrink:0;box-shadow:0 4px 10px rgba(0,0,0,.18);}
.stepper-v-item .label{font-weight:700;font-size:.92rem;}
.stepper-v-item .sub{font-size:.75rem;color:#777;}

/* CARDS */
.card-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-top:1.2rem;}
.card-grid.two{grid-template-columns:repeat(2,1fr);}
.sticky-card{background:linear-gradient(160deg,#fdfdf5 35%, color-mix(in srgb, var(--accent-color,#ccc) 20%, white) 100%);border-radius:10px;padding:1.1rem;border-top:6px solid var(--accent-color,#ccc);box-shadow:0 10px 20px color-mix(in srgb, var(--accent-color,#ccc) 30%, transparent);}
.sticky-card h4{font-size:.9rem;margin:0 0 .4rem;}
.sticky-card p{font-size:.8rem;margin:0 0 .5rem;color:#444;}
.sticky-card .mission{font-size:.78rem;color:#333;padding-top:.5rem;border-top:1px dashed #ccc;}

.level-badge{display:inline-flex;align-items:center;gap:.4rem;font-family:var(--font-mono);font-size:.72rem;font-weight:700;padding:.25rem .7rem;border-radius:20px;color:#fff;}

.risk-card{border-radius:10px;padding:1rem 1.2rem;margin:.7rem 0;display:flex;gap:1rem;align-items:flex-start;border-left:6px solid var(--accent-color,#999);background:linear-gradient(135deg,#ffffff 0%, color-mix(in srgb, var(--accent-color,#999) 14%, white) 100%);box-shadow:0 6px 16px color-mix(in srgb, var(--accent-color,#999) 32%, transparent);}
.risk-level{font-family:var(--font-mono);font-size:.65rem;font-weight:700;padding:.2rem .55rem;border-radius:6px;color:#fff;white-space:nowrap;}

.alert{border-radius:8px;padding:1rem 1.2rem;margin:1rem 0;font-size:.92rem;border-left:6px solid;}
.alert-cta{background:#fff6e8;border-color:var(--golden-orange);}
.alert-pearl{background:#eef8f4;border-color:var(--pearl-aqua);}
.alert-warning{background:#fdf1ea;border-color:var(--rusty-spice);}

.competence-list{list-style:none;padding:0;margin:1rem 0;}
.competence-list li{display:flex;align-items:flex-start;gap:.8rem;padding:.6rem 0;border-bottom:1px dashed #eee;font-size:.92rem;}
.competence-list li:last-child{border-bottom:none;}
.competence-list .pin{font-size:1.2rem;flex-shrink:0;margin-top:.1rem;}
.competence-list strong{font-family:var(--font-title);}

/* TIMELINE */
.timeline{position:relative;padding-left:2rem;margin-top:1.2rem;}
.timeline::before{content:"";position:absolute;left:8px;top:6px;bottom:6px;width:3px;background:#eee;}
.timeline-item{position:relative;margin-bottom:1.4rem;}
.timeline-item .tdot{position:absolute;left:-2rem;top:2px;width:18px;height:18px;border-radius:50%;background:var(--ctx-color);border:3px solid #fff;box-shadow:0 0 0 2px var(--ctx-color);}
.timeline-item .tdate{font-family:var(--font-mono);font-size:.75rem;color:#888;}
.timeline-item .tlabel{font-weight:700;font-size:.9rem;margin-top:.2rem;}
.timeline-item .tdesc{font-size:.82rem;color:#555;margin-top:.2rem;}

.resource-card{display:flex;align-items:center;gap:.8rem;border:1px solid #eee;border-radius:10px;padding:.9rem 1.1rem;margin:.7rem 0;}
.resource-card .ricon{font-size:1.4rem;}
.resource-card .rlabel{font-weight:700;font-size:.87rem;}
.resource-card .rurl{font-family:var(--font-mono);font-size:.72rem;color:#888;}
.resource-card a{color:var(--dark-teal);text-decoration:none;}

.checklist{list-style:none;padding:0;}
.checklist li{padding:.5rem 0;padding-left:1.8rem;position:relative;font-size:.92rem;}
.checklist li::before{content:"✓";position:absolute;left:0;font-weight:800;color:var(--ctx-color);}

/* FORM */
.form-group{margin-bottom:1.2rem;max-width:480px;border-left:4px solid var(--field-color,#ccc);padding-left:1rem;border-radius:2px;}
.form-group label{display:block;font-family:var(--font-title);font-weight:700;font-size:.8rem;margin-bottom:.35rem;color:var(--field-color,var(--ink-black));}
.form-group input,.form-group select,.form-group textarea{width:100%;padding:.6rem .8rem;border:2px solid #e2e2e2;border-radius:8px;font-family:var(--font-body);font-size:.9rem;}
.form-checkbox{display:flex;align-items:center;gap:.5rem;font-size:.88rem;margin-bottom:1.2rem;}
.btn-submit-gradient{background:linear-gradient(90deg,var(--golden-orange),var(--burnt-caramel));color:var(--ink-black);font-weight:800;border:none;padding:.75rem 1.6rem;border-radius:8px;cursor:pointer;font-size:.9rem;}
.form-note{font-size:.78rem;color:#777;font-family:var(--font-mono);margin-top:.5rem;}

.version-badge{position:fixed;bottom:14px;right:16px;background:var(--ink-black);color:#fff;font-family:var(--font-mono);font-size:.72rem;padding:.4rem .8rem;border-radius:20px;opacity:.88;z-index:200;}

@media print{ .hero-blob,.hero-psych,.toc,.version-badge{display:none;} .hero-title h1{color:var(--ink-black)!important;} }
</style>
</head>
<body>

<nav class="toc">
  <a href="#sec1">01 Contexte</a><span class="sep">/</span>
  <a href="#sec2">02 Problème</a><span class="sep">/</span>
  <a href="#sec3">03 Mes 2 axes</a><span class="sep">/</span>
  <a href="#sec4">04 Beta-tests</a><span class="sep">/</span>
  <a href="#sec5">05 Modalités</a><span class="sep">/</span>
  <a href="#sec6">06 Planning</a><span class="sep">/</span>
  <a href="#sec7">07 S'inscrire</a>
</nav>

<div class="hero">
  <div class="hero-blob"><div class="blob-texture"></div></div>
  <div class="context-stamp">🤖 Lead IA</div>
  <div class="hero-content lockup-h">
    <div class="diamond size-md"><div class="ring"></div><div class="core"><span>N</span></div></div>
    <div class="wordmark md"><span class="accent">N</span>icolas Vigner</div>
  </div>
  <div class="hero-title"><h1>Parcours IA pour Développeurs<br>— Recherche de Beta-Testeurs</h1></div>
  <p class="hero-psych">Café STEC spécial IA — construisons ensemble les parcours de montée en compétence IA des développeurs</p>
</div>

<main>
<div class="doc-meta">
  <span>Intervenant : <strong>Nicolas Vigner</strong></span>
  <span>Date : <strong>Vendredi 18 septembre</strong></span>
  <span>Durée : <strong>15-20 min</strong></span>
</div>

<!-- 01 CONTEXTE -->
<details class="cq-accordion" id="sec1" open>
<summary class="cq-summary">
  <span class="cq-title">📍 Contexte — une de mes missions</span>
  <span><span class="cq-badge">01</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<p>Je travaille au sein du département <strong>PACTE</strong> (ex-Centre d'Excellence Agile).</p>

<p>J'y anime depuis plus de deux ans le collectif <strong>IA4PACTE</strong>.</p>

<p>Depuis six mois, nous contribuons aux travaux du département transverse <strong>DATSI</strong> d'Orange France.</p>

<p><em>DATSI est un domaine de la DSI France qui traite les sujets transverses de la DSI.</em></p>

<p>Une de mes missions actuelles : je pilote, au sein de la <strong>Squad IA DATSI</strong>, le stream <strong>« Sensibiliser et former »</strong>.</p>

<div class="alert alert-cta">
  🎯 Objectif de la Squad IA DATSI :<br>
  démocratiser l'IA et encourager son adoption quotidienne par tous les collaborateurs de la DATSI.
</div>

</div>
</details>

<!-- 02 PROBLEME -->
<details class="cq-accordion" id="sec2">
<summary class="cq-summary">
  <span class="cq-title">🧭 Problème identifié par la Squad IA DATSI</span>
  <span><span class="cq-badge">02</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<p>Orange Learning propose une multitude de formations en IA.</p>

<p>Résultat : une véritable <strong>jungle informationnelle</strong>, où il est difficile de s'orienter et de trouver son chemin vers la montée en compétence.</p>

<div class="risk-card" style="--accent-color:#bb3e03;">
  <span class="risk-level" style="background:#bb3e03;">CONSTAT</span>
  <div><strong>Trop de choix, pas de fil conducteur</strong><br>Les collaborateurs ne savent pas par où commencer, ni quel parcours correspond à leur métier.</div>
</div>

<div class="alert alert-pearl">
  🧩 Mission confiée :<br>
  rationaliser la montée en compétence et les parcours de formation adaptés aux différents métiers de la DATSI.<br>
  En commençant par les métiers du développement.
</div>

</div>
</details>

<!-- 03 MES 2 AXES -->
<details class="cq-accordion" id="sec3">
<summary class="cq-summary">
  <span class="cq-title">🧱 Mes 2 axes de travail</span>
  <span><span class="cq-badge">03</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<p>Deux chantiers complémentaires structurent notre démarche.</p>

<!-- AXE 1 -->
<details class="cq-accordion sub" open>
<summary class="cq-summary">
  <span class="cq-title">🚀 Axe 1 — Une démarche de montée en compétence IA basée sur un modèle des compétences IA</span>
  <span class="cq-arrow">▶</span>
</summary>
<div class="cq-body">

<h3>Le modèle des compétences IA</h3>

<p>Un modèle simple pour se situer et progresser,构成 autour de deux briques fondamentales et de quatre compétences complémentaires.</p>

<ul class="competence-list">
  <li>
    <span class="pin">🧭</span>
    <div><strong>Un socle</strong> : Comprendre et utiliser l'IA de façon éclairée.</div>
  </li>
  <li>
    <span class="pin">💬</span>
    <div><strong>Une compétence</strong> : Maîtriser le dialogue avec l'IA.</div>
  </li>
</ul>

<p>Ce socle et cette compétence permettent, ensemble, d'<strong>appliquer l'IA dans son métier</strong>.</p>

<p>À cela s'ajoutent <strong>4 compétences complémentaires</strong>, qui permettent d'étendre le périmètre et les compétences de chacun sur son métier :</p>

<ul class="competence-list">
  <li><span class="pin">⚡</span><div><strong>Développer et prototyper</strong> avec l'IA.</div></li>
  <li><span class="pin">🎨</span><div><strong>Produire des médias IA Gen</strong> : image, son, vidéo.</div></li>
  <li><span class="pin">⚙️</span><div><strong>Orchestrer et automatiser</strong> avec l'IA.</div></li>
  <li><span class="pin">📊</span><div><strong>Analyser et exploiter les données</strong> avec l'IA.</div></li>
</ul>

<div style="text-align:center;">
  <div class="stepper">
    <div class="stepper-v-item"><div class="dot" style="background:#ae2012;">1</div><div><div class="label">🧭 Comprendre et utiliser l'IA de façon éclairée</div><div class="sub">Socle</div></div></div>
    <div class="stepper-v-item"><div class="dot" style="background:#9b2226;">2</div><div><div class="label">💬 Maîtriser le dialogue avec l'IA</div><div class="sub">Compétence</div></div></div>
    <div class="stepper-v-item"><div class="dot" style="background:#001219;">🎯</div><div><div class="label">🛠️ Appliquer l'IA dans mon métier</div><div class="sub">Résultat des 2 briques ci-dessus</div></div></div>
  </div>
</div>

<p style="text-align:center;font-family:var(--font-title);font-weight:700;color:#888;font-size:.85rem;margin-top:1rem;">↓ Les 4 compétences complémentaires — indépendantes, sans ordre imposé ↓</p>
<div class="card-grid">
  <div class="sticky-card" style="--accent-color:#0a9396;"><h4>⚡ Développer et prototyper avec l'IA</h4><p>Cœur du sujet développeurs</p></div>
  <div class="sticky-card" style="--accent-color:#ee9b00;"><h4>🎨 Produire des médias IA Gen</h4><p>Image, son, vidéo</p></div>
  <div class="sticky-card" style="--accent-color:#ca6702;"><h4>⚙️ Orchestrer et automatiser avec l'IA</h4><p>Agents, workflows</p></div>
  <div class="sticky-card" style="--accent-color:#005f73;"><h4>📊 Analyser et exploiter les données</h4><p>Data-driven avec l'IA</p></div>
</div>

<h3 style="margin-top:1.8rem;">Le modèle de maîtrise en 4 niveaux</h3>
<p>Chaque compétence (socle, compétence ou complémentaires) s'auto-évalue sur 4 niveaux.</p>
<p>Objectif : se situer et définir des objectifs de progression réalistes.</p>

<table>
<tr><th>Niveau</th><th>Intitulé</th><th>Description</th></tr>
<tr><td><span class="level-badge" style="background:#0a9396;">🔵 Niveau 1</span></td><td>J'explore</td><td>Utilisation intuitive et ponctuelle sur des tâches simples.<br>Besoin de guidance.</td></tr>
<tr><td><span class="level-badge" style="background:#ee9b00;">🟡 Niveau 2</span></td><td>Je pratique</td><td>Application régulière et structurée.<br>Compréhension des mécanismes de base.</td></tr>
<tr><td><span class="level-badge" style="background:#ca6702;">🟠 Niveau 3</span></td><td>Je maîtrise et j'adapte</td><td>Autonomie sur des cas complexes.<br>Évaluation systématique des outputs.</td></tr>
<tr><td><span class="level-badge" style="background:#ae2012;">🔴 Niveau 4</span></td><td>Je valide et je transmets</td><td>Expertise approfondie.<br>Transmission aux pairs, anticipation des évolutions.</td></tr>
</table>

<div class="alert alert-warning">⚠️ Ce référentiel est un travail en cours, non figé.<br>Vos retours de praticiens contribueront à l'affiner.</div>

</div>
</details>

<!-- AXE 2 -->
<details class="cq-accordion sub">
<summary class="cq-summary">
  <span class="cq-title">🧭 Axe 2 — Des parcours guidant la montée en compétence par « Famille Métier »</span>
  <span class="cq-arrow">▶</span>
</summary>
<div class="cq-body">

<p>Un <strong>tronc commun IA</strong> pour tous les métiers de la DATSI.</p>
<p>Complété par des <strong>parcours métier</strong> spécialisés (architectes, sécurité, développeurs…).</p>
<p>Nous avons commencé par les développeurs.</p>

<!-- SOUS AXE : TRONC COMMUN -->
<details class="cq-accordion sub" open>
<summary class="cq-summary">
  <span class="cq-title">🌐 Tronc commun IA</span>
  <span class="cq-arrow">▶</span>
</summary>
<div class="cq-body">

<p>3 familles de modules essentiels, pour tous les métiers de la DATSI.</p>

<table>
<tr><th>Famille</th><th>Module</th><th>Durée</th></tr>
<tr><td rowspan="3">Culture et fondamentaux IA</td><td>Construire la confiance avec la Data et l'IA <em>(obligatoire)</em></td><td>20 min</td></tr>
<tr><td>IA Gen BASIC</td><td>45 min</td></tr>
<tr><td>Découvrir le pouvoir de l'IA agentique</td><td>60 min</td></tr>
<tr><td rowspan="3">Data, éthique et confiance</td><td>Comprendre la Data et l'IA Éthique et Responsable</td><td>45 min</td></tr>
<tr><td>L'IA frugale pour tous</td><td>40 min</td></tr>
<tr><td>Se sensibiliser et comprendre l'IA frugale</td><td>1 jour</td></tr>
<tr><td rowspan="2">Cadre juridique et réglementaire</td><td>AI Act – Explications de la législation européenne</td><td>15 min</td></tr>
<tr><td>IA Générative et Règlement européen sur l'IA</td><td>20 min</td></tr>
</table>

</div>
</details>

<!-- SOUS AXE : PARCOURS DEV -->
<details class="cq-accordion sub">
<summary class="cq-summary">
  <span class="cq-title">💻 Parcours métier développement</span>
  <span class="cq-arrow">▶</span>
</summary>
<div class="cq-body">

<p>Modules spécifiques identifiés pour les métiers du développement.</p>

<table>
<tr><th>Module</th><th>Durée</th><th>Lien</th></tr>
<tr><td>Learn to code with IA</td><td>8h00</td><td><a href="https://orange.csod.com/ui/lms-learning-details/app/onlineContent/40b842a8-1a83-5079-835c-8a9b76bb314c" target="_blank">Orange Learning</a></td></tr>
<tr><td>GenAI for Code Generation: Tools and Applications</td><td>1h20</td><td><a href="https://orange.csod.com/ui/lms-learning-details/app/onlineContent/12ce2212-3c09-53af-9b4d-bf34c6191fcf" target="_blank">Orange Learning</a></td></tr>
<tr><td>Generative AI – Your Personal Code Reviewer</td><td>14h00</td><td><a href="https://orange.csod.com/ui/lms-learning-details/app/onlineContent/fe070c53-c9b8-5d86-9816-76fee4acbd36" target="_blank">Orange Learning</a></td></tr>
</table>

<div class="resource-card">
  <span class="ricon">🔗</span>
  <div>
    <div class="rlabel">Ressource complémentaire — OCTO Talks !</div>
    <div class="rurl"><a href="https://blog.octo.com/le-developpement-logiciel-a-l%27ere-des-agents-ia?&utm_campaign=42089557-NL%20Ateliers%20OCTO%202026&utm_medium=email&_hsenc=p2ANqtz-_toperBYJAXwzAT2CjdRWnvDOsaDHpsBVuupNaVrZOBxMcN_k8juPE8HnrGsESfmM1o6sX5or92yThdlxr_GarHOWs6g&_hsmi=425509155&utm_content=425509155&utm_source=hs_email" target="_blank">« Le développement logiciel à l'ère des agents IA »</a> — article sur 9 pratiques de harnessing</div>
  </div>
</div>

</div>
</details>

</div>
</details>

</div>
</details>

<!-- 04 BETA -->
<details class="cq-accordion" id="sec4">
<summary class="cq-summary">
  <span class="cq-title">🧪 Nous cherchons des beta-testeurs</span>
  <span><span class="cq-badge">04</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<p>Vos retours permettront de finaliser une <strong>version 1.0</strong> du parcours développeur.</p>
<p>Destiné notamment aux développeurs en reconversion ou en reprise d'activité souhaitant s'appuyer sur l'IA.</p>

<div class="card-grid two">
  <div class="sticky-card" style="--accent-color:#0a9396;">
    <h4>🧠 Profil A — Expert métier</h4>
    <p>On sait déjà avancer dans l'usage de l'IA pour les pratiques du développement.</p>
    <div class="mission">
      <strong>Votre mission :</strong><br>
      challenger la pertinence des parcours, identifier les manques, et proposer des formations pour compléter le parcours.
    </div>
  </div>
  <div class="sticky-card" style="--accent-color:#ae2012;">
    <h4>💻 Profil B — Développeur débutant</h4>
    <p>Débutant dans l'usage de l'IA pour le développement, sans réticence particulière, motivé pour progresser.</p>
    <div class="mission">
      <strong>Votre mission :</strong><br>
      tester l'accessibilité et l'utilité des contenus du parcours.
    </div>
  </div>
</div>

</div>
</details>

<!-- 05 MODALITES -->
<details class="cq-accordion" id="sec5">
<summary class="cq-summary">
  <span class="cq-title">📋 Ce que ça implique</span>
  <span><span class="cq-badge">05</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<ul class="checklist">
  <li>Suivre tout ou partie du parcours proposé, à votre rythme.</li>
  <li>Répondre à un questionnaire qui vous sera envoyé, pour recueillir votre retour structuré.</li>
  <li>Participer à une rétrospective collective de 2 heures, avec l'ensemble des beta-testeurs, pour confronter les points de vue.</li>
  <li>Aucun engagement de temps disproportionné — l'objectif est un retour terrain, pas une évaluation.</li>
</ul>

</div>
</details>

<!-- 06 PLANNING -->
<details class="cq-accordion" id="sec6">
<summary class="cq-summary">
  <span class="cq-title">🗓️ Prochaines étapes</span>
  <span><span class="cq-badge">06</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<div class="timeline">
  <div class="timeline-item">
    <div class="tdot"></div>
    <div class="tdate">18/09</div>
    <div class="tlabel">Présentation &amp; appel à volontaires</div>
    <div class="tdesc">Café STEC</div>
  </div>
  <div class="timeline-item">
    <div class="tdot"></div>
    <div class="tdate">Fin septembre → 3 premières semaines d'octobre</div>
    <div class="tlabel">Phase de test</div>
    <div class="tdesc">Délai à respecter : jusqu'au vendredi 17 octobre</div>
  </div>
  <div class="timeline-item">
    <div class="tdot"></div>
    <div class="tdate">Fin octobre</div>
    <div class="tlabel">Phase de recueil des retours</div>
    <div class="tdesc">Questionnaire + rétrospective collective de 2h</div>
  </div>
  <div class="timeline-item">
    <div class="tdot"></div>
    <div class="tdate">Début novembre</div>
    <div class="tlabel">Consolidation &amp; publication de la V1.0</div>
  </div>
</div>

</div>
</details>

<!-- 07 INSCRIPTION -->
<details class="cq-accordion" id="sec7">
<summary class="cq-summary">
  <span class="cq-title">✋ Je me porte volontaire</span>
  <span><span class="cq-badge">07</span> <span class="cq-arrow">▶</span></span>
</summary>
<div class="cq-body">

<div class="form-group" style="--field-color:#ae2012;">
  <label>Nom / Prénom</label>
  <input type="text" id="insc-nom" placeholder="Ex : Julie Martin">
</div>
<div class="form-group" style="--field-color:#0a9396;">
  <label>Email</label>
  <input type="email" id="insc-email" placeholder="prenom.nom@orange.com">
</div>
<div class="form-group" style="--field-color:#ee9b00;">
  <label>Votre profil</label>
  <select id="insc-profil">
    <option>🧠 Expert métier — j'avance déjà dans l'usage de l'IA pour le développement</option>
    <option>💻 Développeur débutant dans l'usage de l'IA pour le développement, sans réticence particulière</option>
  </select>
</div>
<div class="form-checkbox">
  <input type="checkbox" id="insc-engage">
  <label for="insc-engage">Je suis disponible pour tester et donner un retour dans les prochaines semaines</label>
</div>

<button class="btn-submit-gradient" onclick="envoyerCandidature()">🚀 Je m'inscris comme beta-testeur</button>
<div class="form-note">En cliquant, votre messagerie (Outlook) s'ouvrira avec un mail pré-rempli à destination de Nicolas.Vigner@orange.com. Il ne vous restera qu'à cliquer sur « Envoyer ».</div>

</div>
</details>

</main>

<div class="doc-footer">Nicolas Vigner — PACTE / IA4PACTE — Stream « Sensibiliser et former », Squad IA DATSI — Café STEC, 18 septembre</div>
<div class="version-badge">v3</div>

<script>
function openTargetDetails(){
  if(location.hash){
    var el = document.querySelector(location.hash);
    if(el && el.tagName === 'DETAILS'){ el.open = true; }
    setTimeout(function(){ if(el) el.scrollIntoView({behavior:'smooth', block:'start'}); }, 50);
  }
}
window.addEventListener('hashchange', openTargetDetails);
window.addEventListener('DOMContentLoaded', openTargetDetails);

function envoyerCandidature(){
  var nom = (document.getElementById('insc-nom').value || '').trim() || 'Non renseigné';
  var email = (document.getElementById('insc-email').value || '').trim() || 'Non renseigné';
  var profil = document.getElementById('insc-profil').value;
  var dispo = document.getElementById('insc-engage').checked ? 'Oui' : 'Non';

  var subject = "Candidature Beta-Test — Parcours IA Développeurs — " + nom;
  var bodyLines = [
    "Bonjour Nicolas,",
    "",
    "Je souhaite me porter volontaire comme beta-testeur du parcours IA pour développeurs.",
    "",
    "Nom / Prénom : " + nom,
    "Email : " + email,
    "Profil : " + profil,
    "Disponible pour tester et donner un retour : " + dispo,
    "",
    "Cordialement."
  ];
  var body = bodyLines.join("\n");

  var mailto = "mailto:Nicolas.Vigner@orange.com?subject=" + encodeURIComponent(subject) + "&body=" + encodeURIComponent(body);
  window.location.href = mailto;
}
</script>

</body>
</html>
`