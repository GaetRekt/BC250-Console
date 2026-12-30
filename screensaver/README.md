# Économiseur d'écran de la console

**Français** · [English](README.en.md)

<p align="center"><img src="../media/console-economiseur.jpg" alt="L'économiseur d'écran : en haut, les jaquettes assombries des derniers jeux joués ; dessous, l'emblème, l'heure en grand, un trait ambre et la date" width="720"></p>

Une page HTML que Steam affiche comme économiseur d'écran en mode Big Picture : une horloge sur fond d'encre graphite, l'emblème et un trait à l'ambre de la console et, au-dessus, les jaquettes des quatre derniers jeux joués, assombries. Elle accompagne le thème BC250 Nova mais fonctionne sans lui.

- **Sobre** : une seule animation courte, une fois par minute (l'heure change, l'horloge se déplace légèrement pour ne pas marquer l'écran, la rangée de jaquettes avance d'un jeu). Rien ne tourne entre deux minutes.
- **Réveil** : un bouton de la manette le ferme. Steam ne réagit pas à la croix directionnelle ; le plugin ConsoleDeck, s'il est installé, l'ajoute.
- **Hors ligne** : Steam ouvre l'économiseur dans une vue qui n'a accès qu'à son propre dossier. La page ne télécharge rien, ni police ni image.
- **Langue et heure** : la page suit la langue de Steam. En français, l'heure s'écrit sur 24 h ; dans une autre langue, la page est en anglais et l'heure suit l'usage de la région (12 h avec AM/PM aux États-Unis, 24 h au Royaume-Uni). Steam ne transmet pas son réglage « Format 24 heures » à l'économiseur : pour choisir soi-même, voir [Langue et heure](#langue-et-heure-facultatif).

## Installation

En tant qu'utilisateur de la console (pas en root) :

1. Créer le dossier `~/.steam/root/config/uioverrides/screensavers/bc250/`.
2. Y enregistrer le bloc HTML de [la page](#la-page), plus bas, sous le nom `index.html`. Depuis le dossier du dépôt, ces deux commandes le font :

   ```sh
   A=~/.steam/root/config/uioverrides/screensavers/bc250; mkdir -p "$A"
   sed -n '/^```html$/,/^```$/p' screensaver/README.md | sed '1d;$d' > "$A/index.html"
   ```

3. Dans les réglages de Steam, choisir « uioverride-bc250 » comme économiseur d'écran.

Si le dossier a été créé en root par erreur, Steam le lit mais vous ne pouvez plus remplacer la page : `sudo chown -R "$USER": ~/.steam/root/config/uioverrides/screensavers`.

## Jaquettes des derniers jeux (facultatif)

La page lit les derniers jeux joués dans un sous-dossier `games`, fait de quatre liens vers des fichiers de Steam : dates de dernière partie (`localconfig.vdf` pour les jeux Steam, `shortcuts.vdf` pour les jeux ajoutés hors Steam), jaquettes choisies dans Steam (`grid`) et jaquettes en cache (`librarycache`). Rien n'est copié. Les liens se créent une fois ; le compte pris est celui qui a joué en dernier (à refaire après un changement de compte) :

```sh
A=~/.steam/root/config/uioverrides/screensavers/bc250
U=$(ls -t ~/.steam/steam/userdata/*/config/localconfig.vdf | head -1); U=${U%/localconfig.vdf}
mkdir -p "$A/games"
ln -sfn ~/.steam/steam/appcache/librarycache "$A/games/librarycache"
ln -sfn "$U/grid" "$A/games/grid"
ln -sfn "$U/localconfig.vdf" "$A/games/localconfig.vdf"
ln -sfn "$U/shortcuts.vdf" "$A/games/shortcuts.vdf"
```

La page prend les huit derniers jeux qui ont une jaquette (celle choisie dans Steam d'abord, sinon celle de Steam ; les outils comme Proton sont écartés), au démarrage puis toutes les demi-heures, et en montre quatre. Une image dessinée par un plugin faute d'illustration (dégradé sombre, nom de la console en haut, titre en bas) n'est pas prise pour une jaquette. Un jeu masqué dans la bibliothèque de Steam (« Masquer ce jeu ») n'est jamais montré, comme sur l'accueil de NovaHome ; un même jeu ne l'est qu'une fois. Sans le dossier `games`, ou sans jaquette trouvée : l'horloge seule.

Pour retirer les jaquettes sans retirer l'horloge : supprimer `~/.steam/root/config/uioverrides/screensavers/bc250/games` (ce ne sont que des liens).

## Langue et heure (facultatif)

Sans réglage, la page lit la langue de la vue que Steam lui ouvre. Pour imposer une langue ou le format de l'heure, enregistrer un fichier `settings.json` à côté de `index.html` :

```sh
A=~/.steam/root/config/uioverrides/screensavers/bc250
printf '{"language": "fr", "h24": true}\n' > "$A/settings.json"
```

| Clé | Valeurs | Effet |
|---|---|---|
| `language` | `"fr"`, `"en"` ou un autre code de langue | `fr` : la page en français ; toute autre valeur : en anglais |
| `h24` | `true`, `false` | l'heure sur 24 h, ou sur 12 h avec AM/PM, quelle que soit la langue |
| `accent` | une couleur `"#rrggbb"` | l'emblème et le trait sous l'heure dans cette couleur (par défaut l'ambre `#edb067`) |
| `ink` | une couleur `"#rrggbb"` | le fond dans cette couleur (par défaut l'encre graphite `#0d0c0a`) |

Toutes les clés sont facultatives ; une couleur qui n'est pas de la forme `#rrggbb` est ignorée. Un plugin de la console peut y écrire l'accent et l'encre de l'apparence choisie. La page relit ce fichier au démarrage puis toutes les demi-heures ; un fichier absent ou illisible ne change rien. Pour revenir au réglage par défaut : supprimer `settings.json`.

## La page

```html
<!DOCTYPE html>
<!-- The console's screensaver for Steam's Big Picture mode: an ink clock (emblem, time, date) and, above it, the covers of the
     last games played. Steam shows a custom screensaver from ~/.steam/root/config/uioverrides/screensavers/<name>/
     (chosen as « uioverride-<name> » in Steam's settings) and opens it in a view of its own that reaches nothing but
     that folder: no network, no font download.
     The clock is written like the rest screen of the NovaHome home (Fira Sans 650, tabular digits, a line in the accent
     under the time, the date under it). With covers, they keep a band of their own at the top and the clock the band under it: a
     cover, which carries its own title, never passes under the time.
     Once a minute, on the minute, and never in between: the time is written, the clock moves to another spot of its band
     and the row shifts a little (against marking a TV panel), and the row of covers moves on by one game, with one short
     fade — the only movement. No canvas drawn on screen (a 16 × 16 one, never shown, tells a cover from a tile drawn by a
     plugin), no frame loop.
     Language and clock: French when Steam is in French, English for any other language; 24 or 12 hours as Steam's
     « 24-hour clock » setting says when a plugin writes it in settings.json next to this page, otherwise the custom of
     the language (24 h in French, the region's custom in English). See README.md.
     Colours: the console's amber on a graphite ink (the palette « Escales » at home); settings.json may give the console's own
     accent and ink ({"accent": "#rrggbb", "ink": "#rrggbb"}), as a plugin keeping the console's look writes them. -->
<html lang="fr" style="background:#0d0c0a">
<head>
<meta charset="UTF-8">
<meta name="color-scheme" content="dark">
<title>BC250 Console</title>
<style>
  :root { --ink: #0d0c0a; --text: #eeebe4; --accent: #edb067; }
  html, body { margin: 0; width: 100%; height: 100%; overflow: hidden; background: var(--ink); cursor: none; }
  /* The covers: a row of four in the top band (6 to 48 % of the height), never under the clock; two rows, one fading
     in as the other fades out, once a minute. */
  .row {
    position: absolute; left: 0; right: 0; top: 6vh;
    display: flex; justify-content: center; gap: 3vh;
    opacity: 0; transition: opacity 1200ms cubic-bezier(0.2, 0.8, 0.2, 1);
  }
  .row.on { opacity: .55; }
  .row img { height: 42vh; aspect-ratio: 2 / 3; object-fit: cover; border-radius: 1.4vh; background: color-mix(in srgb, var(--text) 6%, var(--ink)); }
  /* The edges sink into the ink (a gradient drawn once, no blur). */
  #veil {
    position: absolute; inset: 0;
    background: linear-gradient(to bottom, color-mix(in srgb, var(--ink) 40%, transparent) 0%, transparent 10%, transparent 44%, var(--ink) 54%);
  }
  /* The clock, written like the rest screen of the NovaHome home. */
  #box {
    position: absolute; left: 0; top: 0;
    display: flex; flex-direction: column; align-items: flex-start;
    color: var(--text); font-family: 'Fira Sans', 'Noto Sans', 'Cantarell', sans-serif;
    text-shadow: 0 0.25vh 2.2vh color-mix(in srgb, var(--ink) 55%, transparent);
    opacity: 0; transition: opacity 600ms cubic-bezier(0.2, 0.8, 0.2, 1);
  }
  #box.on { opacity: .9; }
  #mark { width: 6vh; height: 6vh; margin-bottom: 1.6vh; }
  #time { font-size: 19vh; font-weight: 650; line-height: 1; letter-spacing: -0.02em; font-variant-numeric: tabular-nums; white-space: nowrap; }
  #period { font-size: .28em; font-weight: 400; letter-spacing: 0; margin-left: .3em; }
  #line { display: block; width: 8vh; height: .36vh; border-radius: .24vh; background: var(--accent); margin: 2.7vh 0 1.9vh; }
  #date { font-size: 2.85vh; line-height: 1.2; color: color-mix(in srgb, var(--text) 82%, transparent); }
  @media (prefers-reduced-motion: reduce) { #box, .row { transition: none; } }
</style>
</head>
<body>
<div class="row" id="r0"></div>
<div class="row" id="r1"></div>
<div id="veil"></div>
<div id="box">
  <svg id="mark" viewBox="0 0 64 64" aria-hidden="true">
    <path d="M32.5 11.5C41.5 15.5 50.5 24.5 50.5 37.5H32.5ZM25 18.5V37.5H13.5C19 32.5 23 26.5 25 18.5Z" style="fill: var(--text); stroke: var(--text)" stroke-width="3" stroke-linejoin="round"/>
    <rect x="9" y="45" width="46" height="7" rx="3.5" style="fill: var(--accent)"/>
  </svg>
  <div id="time"></div>
  <span id="line" aria-hidden="true"></span>
  <div id="date"></div>
</div>
<script>
(() => {
  const box = document.getElementById('box');
  const time = document.getElementById('time');
  const date = document.getElementById('date');
  const rows = [document.getElementById('r0'), document.getElementById('r1')];
  // Language: Steam gives this view its own language (navigator.language). French for French, English for any other
  // language; settings.json, when a plugin writes it, can say it too.
  // Clock: Steam's « 24-hour clock » setting lives in Steam's own interface, out of this view's reach; a companion plugin
  // may copy it into settings.json ({"language": "fr" | "en", "h24": true | false}). Without that file the clock follows
  // the language: 24 h in French, the region's custom in English (12 h in en-US, 24 h in en-GB).
  let locale = 'fr-FR', h12 = false, tf, df;
  function setFormats(language, h24) {
    const nav = String(navigator.language || '');
    const lang = String(language || nav).toLowerCase();
    locale = lang.startsWith('fr') ? 'fr-FR' : (/^en(-|$)/i.test(nav) ? nav : 'en-US');
    if (typeof h24 === 'boolean') h12 = !h24;
    else {
      try { h12 = locale !== 'fr-FR' && new Intl.DateTimeFormat(locale, { hour: 'numeric' }).resolvedOptions().hour12 === true; }
      catch (e) { h12 = locale !== 'fr-FR'; }
    }
    tf = new Intl.DateTimeFormat(locale, { hour: h12 ? 'numeric' : '2-digit', minute: '2-digit', hourCycle: h12 ? 'h12' : 'h23' });
    df = new Intl.DateTimeFormat(locale, { weekday: 'long', day: 'numeric', month: 'long' });
    document.documentElement.lang = locale.slice(0, 2);
  }
  setFormats();
  // settings.json, read when the screensaver starts and every half hour with the covers; absent or unreadable: kept as is.
  async function readSettings() {
    try {
      const r = await fetch('settings.json', { cache: 'no-store' });
      if (!r.ok) return;
      const o = await r.json();
      if (o && typeof o === 'object') {
        setFormats(typeof o.language === 'string' ? o.language : undefined, o.h24);
        // The console's accent and ink, when a plugin writes them: a colour #rrggbb only, anything else leaves the default.
        for (const k of ['accent', 'ink']) if (/^#[0-9a-f]{6}$/i.test(String(o[k] || ''))) document.documentElement.style.setProperty('--' + k, o[k]);
      }
    } catch (e) { /* no file: the language's custom */ }
  }
  const cap = (s) => s.charAt(0).toUpperCase() + s.slice(1);

  function write() {
    const d = new Date();
    const parts = tf.formatToParts(d);
    time.textContent = parts.filter((p) => p.type !== 'dayPeriod').map((p) => p.value).join('').trim();
    const period = parts.find((p) => p.type === 'dayPeriod');
    if (period) { const s = document.createElement('span'); s.id = 'period'; s.textContent = period.value; time.append(s); }
    date.textContent = cap(df.format(d));
  }
  // A spot away from the edges and from the last one: anywhere for the clock alone; with covers, in the band under
  // them only, so that no cover (which carries its own title) is ever under the time.
  let lastX = -1, lastY = -1, inBand = false;
  function place() {
    const m = Math.min(innerWidth, innerHeight) * 0.06;
    const withRow = rows.some((r) => r.childElementCount > 0);
    inBand = withRow;
    const top = withRow ? Math.max(m, innerHeight * 0.52) : m;
    const fw = Math.max(0, innerWidth - box.offsetWidth - 2 * m);
    const fh = Math.max(0, innerHeight - box.offsetHeight - m - top);
    let x, y, n = 0;
    do {
      x = m + Math.random() * fw;
      y = top + Math.random() * fh;
    } while (++n < 8 && lastX >= 0 && Math.hypot(x - lastX, y - lastY) < Math.max(fw, fh) / 3);
    lastX = x; lastY = y;
    box.style.transform = `translate(${x.toFixed(0)}px, ${y.toFixed(0)}px)`;
  }

  // ---- The last games played, read once when the screensaver starts (and every half hour while it lasts).
  const DIR = 'games/';
  const MAX = 8, SHOW = 4;
  // Steam's tools: they have a « last played » date but are not games.
  const TOOLS = new Set([228980, 1070560, 1391110, 1628350, 1493710, 1580130, 1887720, 2180100, 2348590, 2805730, 3658110, 1826330, 1161040]);

  // Text VDF (localconfig.vdf): quoted strings, braces, // comments. Returns nested objects.
  function parseText(s) {
    const root = {}, stack = [root];
    let key = null, i = 0;
    const n = s.length;
    while (i < n) {
      const c = s[i];
      if (c === '"') {
        let j = i + 1, out = '';
        while (j < n && s[j] !== '"') { if (s[j] === '\\' && j + 1 < n) j++; out += s[j]; j++; }
        i = j + 1;
        if (key === null) key = out; else { stack[stack.length - 1][key] = out; key = null; }
      } else if (c === '{') {
        const o = {}; if (key !== null) stack[stack.length - 1][key] = o; stack.push(o); key = null; i++;
      } else if (c === '}') {
        if (stack.length > 1) stack.pop(); key = null; i++;
      } else if (c === '/' && s[i + 1] === '/') {
        while (i < n && s[i] !== '\n') i++;
      } else i++;
    }
    return root;
  }
  const pick = (o, name) => { if (!o || typeof o !== 'object') return undefined; for (const k in o) if (k.toLowerCase() === name) return o[k]; return undefined; };

  // Binary VDF (shortcuts.vdf, the non-Steam games): 0 map, 1 string, 2 int32, 7 uint64, 8 end.
  function parseBinary(buf) {
    const v = new DataView(buf), dec = new TextDecoder();
    let i = 0;
    const str = () => { let j = i; while (j < v.byteLength && v.getUint8(j)) j++; const s = dec.decode(new Uint8Array(buf, i, j - i)); i = j + 1; return s; };
    const map = () => {
      const o = {};
      while (i < v.byteLength) {
        const t = v.getUint8(i++);
        if (t === 8) return o;
        const k = str();
        if (t === 0) o[k] = map();
        else if (t === 1) o[k] = str();
        else if (t === 2) { o[k] = v.getUint32(i, true); i += 4; }
        else if (t === 7) { i += 8; }
        else throw new Error('vdf');
      }
      return o;
    };
    if (v.getUint8(i++) !== 0) throw new Error('vdf');
    str();
    return map();
  }

  async function readFile(name, binary) {
    const r = await fetch(DIR + name, { cache: 'no-store' });
    if (!r.ok) throw new Error(name);
    return binary ? r.arrayBuffer() : r.text();
  }

  // The games hidden in Steam's library (« Masquer ce jeu », the collection « hidden »): this console's copy of the
  // collection, kept in localconfig.vdf (WebStorage › user-collections, a JSON string), « added » less « removed ».
  // NovaHome's home only shows what Steam's library shows, so a hidden game is never a cover here either.
  function hiddenOf(config) {
    try {
      const h = JSON.parse(pick(pick(pick(config, 'userlocalconfigstore'), 'webstorage'), 'user-collections') || '{}').hidden || {};
      const removed = new Set((h.removed || []).map((n) => Number(n) >>> 0));
      return new Set((h.added || []).map((n) => Number(n) >>> 0).filter((n) => !removed.has(n)));
    } catch (e) { return new Set(); }
  }

  async function recentGames() {
    const games = [];
    let hidden = new Set();
    try {
      const config = parseText(await readFile('localconfig.vdf'));
      hidden = hiddenOf(config);
      const apps = pick(pick(pick(pick(pick(config, 'userlocalconfigstore'), 'software'), 'valve'), 'steam'), 'apps');
      for (const id in apps || {}) {
        const t = Number(pick(apps[id], 'lastplayed')) || 0, appid = Number(id);
        if (t > 0 && appid > 0 && !TOOLS.has(appid) && !hidden.has(appid)) games.push({ appid, t, steam: true });
      }
    } catch (e) { /* no Steam game */ }
    try {
      const list = parseBinary(await readFile('shortcuts.vdf', true));
      for (const k in list) {
        const s = list[k], appid = Number(pick(s, 'appid')) >>> 0, t = Number(pick(s, 'lastplaytime')) || 0;
        if (t > 0 && appid > 0 && !hidden.has(appid) && !Number(pick(s, 'ishidden'))) games.push({ appid, t, steam: false, title: titleOf(pick(s, 'appname')) });
      }
    } catch (e) { /* no non-Steam game */ }
    games.sort((a, b) => b.t - a.t);
    // One game once: a shortcut and its launcher's shortcut (« Call of Duty 4 » and « Call of Duty 4 · CB Launcher »)
    // are the same game, the last one played kept, as on NovaHome's home
    const seen = new Set();
    return games.filter((g) => !g.title || (seen.has(g.title) ? false : (seen.add(g.title), true)));
  }
  // A shortcut's name without the short edition GameDeck writes after « · » (NovaHome's titleOf): 28 characters and
  // 3 words at most, never the whole name; compared without case
  function titleOf(name) {
    const full = String(name ?? '').replace(/\s+/g, ' ').trim(), at = full.lastIndexOf(' · ');
    const title = at > 0 ? full.slice(0, at).trim() : '', edition = at > 0 ? full.slice(at + 3).trim() : '';
    return (title && edition && edition.length <= 28 && edition.split(' ').length <= 3 ? title : full).toLowerCase();
  }

  // A picture DRAWN by a plugin for want of art (a dark gradient, a console's or a tool's name at the top in the accent
  // colour, the title at the foot) is no cover; NovaHome's home uses the same rule. Sampled once on a 16 × 16 grid: the
  // middle band (rows 3 to 9, above where such a tile writes its title) changes by at most 12 levels from one sample
  // to the next and stays under 120.
  const GRID = 16, BAND = [3, 10], MAX_STEP = 12, MAX_LEVEL = 120;
  async function looksDrawn(img) {
    try {
      const bmp = await createImageBitmap(img, { resizeWidth: GRID, resizeHeight: GRID, resizeQuality: 'high' });
      const c = document.createElement('canvas');
      c.width = c.height = GRID;
      const x2d = c.getContext('2d');
      x2d.drawImage(bmp, 0, 0);
      bmp.close();
      const d = x2d.getImageData(0, 0, GRID, GRID).data, at = (x, y) => 4 * (y * GRID + x);
      for (let y = BAND[0]; y < BAND[1]; y++) {
        for (let x = 0; x < GRID; x++) {
          const i = at(x, y);
          if (Math.max(d[i], d[i + 1], d[i + 2]) > MAX_LEVEL) return false;
          for (const j of [x + 1 < GRID ? at(x + 1, y) : -1, y + 1 < BAND[1] ? at(x, y + 1) : -1]) {
            if (j >= 0 && [0, 1, 2].some((k) => Math.abs(d[i + k] - d[j + k]) > MAX_STEP)) return false;
          }
        }
      }
      return true;
    } catch (e) { return false; }   // a picture that cannot be read is the game's, as on the home
  }
  // The first cover that loads: the one chosen in Steam (grid) unless it is a drawn tile, then Steam's own.
  function load(url, judge) {
    return new Promise((ok) => {
      const img = new Image();
      img.onload = async () => ok(img.naturalHeight >= 300 && !(judge && await looksDrawn(img)) ? url : null);
      img.onerror = () => ok(null);
      img.src = url;
    });
  }
  async function coverOf(g) {
    for (const u of [`${DIR}grid/${g.appid}p.png`, `${DIR}grid/${g.appid}p.jpg`]) { const ok = await load(u, true); if (ok) return ok; }
    // Steam's own pictures of a Steam game are always the game's: never judged
    if (g.steam) return load(`${DIR}librarycache/${g.appid}/library_600x900.jpg`, false);
    return null;
  }

  let covers = [], turn = 0, shown = 0, pass = 0;
  async function refresh() {
    await readSettings();
    try {
      const found = [];
      for (const g of await recentGames()) {
        if (found.length >= MAX) break;
        const c = await coverOf(g);
        if (c) found.push(c);
      }
      covers = found;
      document.documentElement.dataset.games = String(found.length);   // exposed for inspection, nothing else
    } catch (e) { covers = []; }
  }
  // The next row: SHOW covers from « turn », the list going round; it fades in when its pictures are decoded. Asked for
  // again meanwhile (the screensaver starts just before a minute), only the last call shows its row.
  function nextRow() {
    const mine = ++pass;
    if (!covers.length) { rows.forEach((r) => { r.classList.remove('on'); r.replaceChildren(); }); return; }
    const n = Math.min(SHOW, covers.length);
    const pick = Array.from({ length: n }, (_, k) => covers[(turn + k) % covers.length]);
    const following = covers.length > n ? turn + 1 : 0;   // taken once this row is shown
    const next = rows[1 - shown], cur = rows[shown];
    if (cur.classList.contains('on') && cur.dataset.set === pick.join('|')) { turn = following; return; }   // nothing new to show
    next.replaceChildren(...pick.map((u) => { const i = new Image(); i.alt = ''; i.src = u; return i; }));
    next.dataset.set = pick.join('|');
    // the row that comes in sits a little to the side of the last one (against marking a TV panel); it never moves shown
    next.style.transform = `translateX(${((Math.random() * 2 - 1) * innerWidth * 0.02).toFixed(0)}px)`;
    // decoded before it shows (no half-drawn cover); 1.5 s at most, in case a decode never answers
    const ready = (i) => Promise.race([i.decode().catch(() => {}), new Promise((r) => setTimeout(r, 1500))]);
    Promise.all([...next.querySelectorAll('img')].map(ready)).then(() => {
      if (mine !== pass) return;
      const show = () => { next.classList.add('on'); cur.classList.remove('on'); shown = 1 - shown; turn = following; };
      if (inBand) { show(); return; }
      // the first row: the clock fades out, goes to its band under the covers, and both come in together
      box.classList.remove('on');
      setTimeout(() => { if (mine === pass) { place(); show(); } box.classList.add('on'); }, 650);
    });
  }

  // Once a minute, on the minute: fade out, write, move, move the row of covers on, fade in. Nothing runs in between.
  let minutes = 0;
  function minute() {
    box.classList.remove('on');
    if (++minutes % 30 === 0) refresh();
    setTimeout(() => { write(); place(); box.classList.add('on'); nextRow(); }, 650);
    schedule();
  }
  function schedule() {
    const now = new Date();
    setTimeout(minute, 60000 - (now.getSeconds() * 1000 + now.getMilliseconds()) + 50);
  }
  // Steam's view may start at 1 × 1 px: the page then waits until it grows, and nothing runs until it does. The browser sends
  // no « resize » for a view that grew before its first picture: its size is observed too, which is said at that picture.
  let started = false;
  function start() {
    if (innerWidth < 16 || innerHeight < 16) return;
    started = true;
    write(); place();
    requestAnimationFrame(() => box.classList.add('on'));
    schedule();
    refresh().then(() => { write(); nextRow(); });
  }
  addEventListener('resize', () => { if (started) place(); else start(); });
  new ResizeObserver(() => { if (!started) start(); }).observe(document.documentElement);
  start();
})();
</script>
</body>
</html>
```
