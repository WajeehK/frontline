# Frontline

**Live conflict tracker.** Real news reports, mapped and animated on a 3D theatre map — no AI.

[![Live site](https://img.shields.io/badge/live-Frontline-111111?style=flat-square)](https://wajeehk.github.io/frontline/)
[![Refresh](https://github.com/WajeehK/frontline/actions/workflows/refresh.yml/badge.svg)](https://github.com/WajeehK/frontline/actions/workflows/refresh.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

**[Open the live app](https://wajeehk.github.io/frontline/)** · installable as a Progressive Web App

<p align="center">
  <img src="docs/screenshots/desktop.jpg" alt="Frontline desktop: US vs Iran theatre, 3D map and event feed" width="100%">
</p>

<p align="center">
  <img src="docs/screenshots/iran-mobile.jpg" alt="US vs Iran theatre on a phone" width="24%">
  <img src="docs/screenshots/conflicts-mobile.jpg" alt="Conflict picker on a phone" width="24%">
  <img src="docs/screenshots/ukraine-mobile.jpg" alt="Russia vs Ukraine theatre on a phone" width="24%">
  <img src="docs/screenshots/alert-mobile.jpg" alt="Illustrative cinematic alert overlay" width="24%">
</p>

## Features

- **Eight theatres plus a globe** — US vs Iran, Israel · Gaza · Lebanon, Russia vs Ukraine, Yemen · Red Sea, US vs Cuba, plus quieter “tension” theatres for Pakistan · India, China · Taiwan and North · South Korea. A globe view shows all conflicts together (drag to spin, pinch to zoom).
- **Events from real reports** — every feed item links to its source. Animations on the map are symbolic of reported events, not real-time positions of forces.
- **No AI** — fixed keyword rules classify type, severity and the acting side; a hand-built gazetteer geocodes locations. Reports of the same incident are grouped across outlets.
- **Live HUD** — 24-hour escalation, a 7-day “front line” pressure bar, and coverage sentiment (based on reported wording, with an in-app explanation). A markets strip shows delayed Yahoo Finance quotes (oil, gold, the dollar and selected defence names).
- **Event feed** — filter by All, Kinetic, Diplomacy or Other. A sides scoreboard counts reported events. Tap a story for the source and details.
- **Replay** — scrub or play the last 48 hours; events replay as time passes. A LIVE mode follows the current feed.
- **Illustrative alerts** — confirmed kinetic stories can open a cinematic overlay (optional FLIR-style view). Imagery is illustrative; the overlay says so and credits Esri / Maxar / Earthstar / EOX.
- **What-if scenarios** — hypothetical simulations (for example a Hormuz closure or a Taiwan blockade) are clearly labelled, kept out of the feed, alerts and sentiment, and are not forecasts.
- **Layers** — optional live military aircraft in theatre (public ADS-B via adsb.lol) and naval incidents extracted from reporting. Alerts & layers also controls Web Push (choose theatres, including escalation-only) and includes a **Send test notification** button.
- **Installable PWA** — fullscreen display and a service worker.

## How it works

`.github/workflows/refresh.yml` runs about every 15 minutes (cron at :07, :22, :37, :52, plus a self-chaining dispatch so a late GitHub cron cannot stall the cadence):

1. Restores rolling files from the live site (markets, aircraft, naval reports, encrypted push state).
2. `scripts/fetch.py` pulls public RSS (and the GDELT 2.0 DOC API when it is not rate-limited), applies the rule-based classifier and gazetteer, and writes `data/<theatre>.json`, `data/index.json` and `data/naval.json`.
3. `scripts/extras.py` refreshes markets (Yahoo Finance public chart API) and in-theatre military aircraft (adsb.lol `/v2/mil`). If a source fails, the previous file is kept. Numbers are copied as reported; nothing is estimated.
4. `scripts/push.py` sends Web Push alerts (VAPID) when configured.
5. Changed event history is committed and the repo is deployed to GitHub Pages.

The frontend (`index.html`, `app.js`, `style.css`) is a static three.js app. Theatre terrain and borders are baked by `scripts/bake_geo.py` from AWS Terrain Tiles (Terrarium / Mapzen) and Natural Earth (world-atlas). Cloudless imagery is Sentinel-2 by EOX (CC BY 4.0); the globe uses NASA night lights (public domain).

## Data sources

Public RSS and sitemaps, including (among others) Al Jazeera, BBC News, The Guardian, New York Times, France 24, NPR, CBS News, PBS NewsHour, DW, Sky News, Middle East Eye, Times of Israel, Jerusalem Post, Kyiv Independent, Ukrinform, Ukrainska Pravda, The National, Defense News, The War Zone, USNI News, SCMP, Taipei Times, Focus Taiwan (CNA), NK News, Korea Herald, Yonhap, Dawn, The Hindu, Hindustan Times, Times of India, official Iranian state outlets (Press TV, Mehr News) and Cuban state outlet Prensa Latina when they publish relevant items. GDELT DOC 2.0 is used when available. Each card links back to the outlet.

Aircraft positions come from adsb.lol’s public military ADS-B/MLAT feed, filtered to theatre bounding boxes. Market figures come from Yahoo Finance (delayed quotes).

## Tech stack

Vanilla JavaScript (ES modules), [three.js](https://threejs.org/), CSS, Python 3 (standard library for the fetch pipeline; pywebpush for alerts), GitHub Actions, GitHub Pages, Web Push and a service worker.

## Install as a PWA

1. Open [https://wajeehk.github.io/frontline/](https://wajeehk.github.io/frontline/) in Chrome, Edge or Safari.
2. On Android Chrome, use **Add to Home screen** (or the install icon in the address bar). On iPhone / iPad, share the page and choose **Add to Home Screen**.
3. Open **Alerts & layers** in the installed app to enable notifications and pick which theatres you want to hear about. Use **Send test notification** to confirm they arrive on that device.

The app needs JavaScript and WebGL.

## Local development

Event JSON for each theatre lives in `data/` and is committed when it changes. Rolling files (`data/markets.json`, `data/aircraft.json`, `data/naval.json`, `data/push.bin`) are gitignored and restored from the live site during the Actions run; for a local map you can copy them from the deployed site if you want those layers.

```bash
# from the repo root
python3 -m http.server 8000
# open http://localhost:8000
```

To rebuild events once:

```bash
python3 scripts/fetch.py
python3 scripts/extras.py   # optional markets + aircraft
```

No extra Python packages are required for the fetch pipeline. Hash routes include `#t=us-iran` (and the other theatre ids) and `#s=<event-id>` / `#e=<event-id>` for a story.

## Project structure

```
index.html, app.js, style.css, sw.js   the PWA
manifest-v14.webmanifest               install metadata
vendor/                                three.js and OrbitControls
geo/                                   baked terrain, borders, theatre definitions, scenarios
data/                                  generated event JSON (refreshed in Actions)
scripts/fetch.py                       RSS + GDELT ingest, rules, gazetteer, naval reports
scripts/gazetteer.py, event_class.py   geocoding and classification
scripts/extras.py                      markets and ADS-B aircraft
scripts/push.py                        Web Push
scripts/bake_geo.py                    terrain / border bake
.github/workflows/refresh.yml          15-minute refresh and Pages deploy
icons/                                 app icons
```

## Disclaimer

Frontline is a news map, not an intelligence product. Animations are symbolic. Sentiment and escalation scores are derived from public reporting, not from battlefield ground truth. What-if scenarios are hypothetical illustrations, not predictions. Source outlets can be wrong, late or partisan; open the original article. Some listed sources are state media and are labelled as such.

## Credits

Imagery: Sentinel-2 cloudless by [EOX](https://s2maps.eu/) (CC BY 4.0). Globe: NASA night lights (public domain). Terrain: AWS Terrain Tiles (Mapzen, open data). Borders: Natural Earth / world-atlas. Alert-overlay imagery credits Esri, Maxar, Earthstar and EOX. Built with three.js.

## License

[MIT](LICENSE) © 2026 Wajeeh Khurram
