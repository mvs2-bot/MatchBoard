# CLAUDE.md – MatchBoard

PWA „Stefan vs. Ines“: gemeinsames Log aller Mini-Competitions (Sieger, Spiel, Ort, Datum), Statistiken, Karte.
GitHub Pages unter `/MatchBoard/`. Kein Build, kein npm: reines HTML/CSS/JS, Bibliotheken per CDN.
Sprache in UI, Kommentaren und Commits: Deutsch.

## Arbeitsweise (Token-Effizienz)
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push. Hängt Code von einer noch nicht eingespielten Migration ab: erst nach Stefans „eingespielt“ pushen.
- Nicht das ganze Repo einlesen. `index.html` (~820 Zeilen, Markup + App-Logik) per `grep -n` anspringen.
- Vor dem Push selbst prüfen: JS-Syntax, IDs (`$('…')` ↔ Markup), DB-Spalten ↔ `MATCH` in `matchboard.js`, Hell + Dunkel.
- Bei geänderten gecachten Dateien Service-Worker-Version hochzählen (siehe unten).
- Bei Änderung an Architektur, Dateistruktur oder Schema diese Datei im selben Commit anpassen (max. 200 Zeilen).
- Keine Secrets. Nur URL + Publishable Key in `shared/config.js`; niemals `service_role`/secret Key.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | Markup aller Ansichten, SVG-Symbol-Sprite (`#i-…`), Dialog `#matchDlg`, gesamte UI-Logik im Inline-`<script>` |
| `shared/matchboard.js` | Datenschicht `window.MB`: Login, `loadAll`, `saveMatch`, `deleteMatch`, `addLocation`, Passwort, Avatare, Offline-Cache |
| `shared/config.js` | `window.MB_CONFIG = { url, key }` (Core-Projekt, Publishable Key) |
| `shared/style.css` | Design-Tokens (`:root` + `[data-theme="dark"]`) und alle Styles |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `sw.js` | Service Worker (Cache `matchboard-vNN`) |
| `manifest.json`, `icon.svg`, `icon.png`, `apple-touch-icon.png`, `icons/` | PWA |

Skript-Reihenfolge in `<head>`: supabase-js → `config.js` → `matchboard.js` (synchron), Leaflet + `ios-nav.js` mit `defer`.

## Ansichten & Navigation
- `<section id="view…">`: `viewLoad`, `viewLoggedOut`, `viewRecovery`, `viewDashboard`, `viewLog`, `viewNew`, `viewKarte`, `viewProfil`.
  Liste `VIEWS` in `index.html`; Umschalten über `onlyView(id)`.
- Routing per Hash: `#log`, `#neu`, `#karte`, `#profil`, sonst Dashboard (`curTab()`, `hashchange` → `renderAll()`).
- Layout je Anzeigeart (Block „Anzeigearten“ am Ende von `style.css`): Dashboard-Boxen tragen `db-score`, `db-stats`, `db-split`, `db-recent`
  (Raster per `grid-template-areas`: Tablet hoch 2 Spalten, ab 1024 px Karte + „Zuletzt“ nebeneinander, ab 1600 px 3 Spalten);
  Log ab 1024 px mit klebender Filter-Spalte `.log-filter`. Karte misst sich per `ResizeObserver` neu. Hover nur bei Maus, Touch ≥ 44 px.
- Handy (`max-width: 767.98px`, `isMobile()`): schwebende Tab-Leiste mit 5 Feldern, „+“ in der Mitte = `#neu`
  (Formular wird in die Seite verschoben). Desktop: `#neu`/`#karte`/`#profil` fallen auf Dashboard zurück, „＋ Match“ öffnet `#matchDlg`.
- Render-Funktionen: `renderDashboard`, `renderLog` (+ `fillFilters`), `renderMap`, `renderProfil`, `entryHtml(m)`.
- Start: `boot()` zeigt zuerst den Cache (`MB.loadCached()`, `D.stale`), dann frisch per `MB.loadAll()` → `applyData()`.
  Ohne Cache Ladeanzeige mit Start-Wächter (`bootTimer`, `stuck()`); offline bleibt der Cache stehen (`D.offline`, kein `#neu`).
- Rückmeldung & Bewegung: `busy(btn, on)` (Lade-Kreis, `.lbl` im Knopf), `pulse(el)` (`.did`), nach Speichern `flash` → `runFlash()`
  (Eintrag `.flash` + Siegerzahl). Dialog blendet ein (Handy: Blatt, Speichern-Leiste sticky), `--scrim` + Blur.
- `#matchDlg` mit Cutout-Ecke: Dialog ist nur Rahmen (`overflow: visible`), darin `.dlg-badge` (Plus/Stift je `data-mode`) und
  `.dlg-sheet` (Fläche, Schatten, Scrollen). Chromium: `border-shape: polygon(round …)` in `@supports`; sonst normale Ecke, Badge versetzt.
  Häufige Aktionen ≤ 250 ms, nie blockierend; `prefers-reduced-motion` schaltet alles ab (Ende von `style.css`).
  Scrollposition je Bereich in `scrollPos` (hashchange).
- Globaler Zustand `D` = Ergebnis von `MB.loadAll()`.

## Supabase-Anbindung
- Gemeinsames Core-Projekt (wie Dashboard, QuestLog, TravelBase), supabase-js `2.45.4` von jsDelivr.
- **Schema liegt ausschließlich im Repo `supabase-core`** (Migrationen `*_matchboard_*.sql`). Schemaänderung = dort neue Migration + Test, eigener Commit dort.
- App-Schlüssel `matchboard`; Zugang über `overall_app_access`. `loadAll` prüft `overall_app_role('matchboard')`, `guest`/kein Eintrag = kein Zugang.
- Tabellen: `matchboard_categories` (id text, `sort`), `matchboard_locations` (name, region, lat, lng),
  `matchboard_matches` (title, game, category_id, played_on, location_id, outcome `win|draw`, winner_id, score, guests[], notes, created_by, …).
  Regel: `outcome = 'win'` ⇔ `winner_id` gesetzt.
- RPC `matchboard_players()` = Konten mit Zugang (Spieler). Profil aus `overall_profiles` (`display_name`, `avatar_path`).
- Avatare: Storage-Bucket `avatars`, signierte URLs (`MB.avatarUrls`), Sichtbarkeit per `matchboard_avatar_visible`.
- Dashboard-Kachel (Repo `mvs2-bot.github.io`, `shared/projects.js`) mit `kpi: true` → RPC `overall_tile_kpis` liest MatchBoard-Daten.
  Änderungen an Tabellen also auch dort mitdenken.
- Fehlertexte für Nutzer über `MB.errorText(e)`; Netzfehler-Erkennung `MB.isNetErr`.

## Offline & Service Worker (`sw.js`)
- `CORE` = Liste eigener Dateien (Precache), `EXTRA` = CDN-Bibliotheken (supabase-js, Leaflet).
- Eigene Dateien network-first (4 s Zeitlimit), CDN cache-first, Supabase-Anfragen werden nie gecacht.
- **Bei jeder Änderung an gecachten Dateien `V` (`matchboard-vNN`) hochzählen.** Neue Datei → in `CORE` aufnehmen.
- Daten-Cache im `localStorage`: Präfix `mb_cache_v1_` (pro Nutzer `all_<uid>`), wird beim Abmelden gelöscht.

## Externe Dienste
- Karte: Leaflet `1.9.4` (unpkg), Kacheln `tile.openstreetmap.de`.
- Ortssuche: Nominatim (`nominatim.openstreetmap.org`) in `searchPlace()`.
- Passwort-Check: `pwnedCount` (Have I Been Pwned, k-Anonymität).

## Design-Tokens (`shared/style.css` `:root`)
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, weiße Karten auf Grau, iOS-Segmente, Linien-Symbole statt Emojis
  (`<svg class="ic"><use href="#i-name"/></svg>`, Sprite in `index.html`).
- Flächen: `--bg #f2f2f7`, `--card #fff`, `--well`, `--hover`, `--line`, `--sep`. Text: `--ink`, `--text`, `--mute`.
- Akzent Dunkelblau: `--p1 #1e3a8a`, `--p1-soft`, `--p1-line`, `--on-p1`.
- Spieler: `--stefan #0066cc` / `--ines #1e6b45` / `--draw` (Unentschieden), je mit `-soft`.
- Status: `--ok`, `--ok-soft`, `--danger`, `--danger-soft`. `--radius 18px`, `--radius-s 12px`, `--shadow`, `--font`.
- Dark Mode: `[data-theme="dark"]` an `<html>`, Theme in `localStorage['overall-theme']` (app-übergreifend, Fallback `mb_theme_v1`),
  `applyTheme(dark)` setzt auch `meta[name=theme-color]`.
- Typo 12–22 px (Basis 14). Tippflächen am Handy ≥ 40 px. `prefers-reduced-motion` beachten.

## Konventionen
- Neue Farben als Variable in `style.css` (`:root` **und** Dark-Theme), nicht hart im Markup.
- Datenzugriff nur über `window.MB` (`matchboard.js`), nicht direkt im UI-Skript.
- Neue Spalte in `matchboard_matches` → Migration in `supabase-core`, dann `MATCH`-Spaltenliste + `saveMatch` + Formular/Anzeige anpassen.
- Geteilte Dateien (`ios-nav.js`) kommen zentral aus `/shared/` (Dashboard-Repo), nie hier ändern oder kopieren.
- Reihenfolge bei repo-übergreifenden Änderungen: Migration (`supabase-core`) → MatchBoard → Dashboard.

## Anzeigearten (Handy · Tablet · Desktop)
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
