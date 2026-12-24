# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

The repo holds two separate single-file browser apps for GPX tracks recorded in Austria. Each one is a self-contained HTML file with inline CSS and JS. The UI of `Rundgang.html` is in German; `index.html` is German and English (see Language). There is no build step, no package.json, no tests and no linter. Libraries load from CDNs via `<script>` tags. The code is written in a dense, minified-looking style: short names, many statements per line, a `$` helper for `getElementById`. Keep edits in that style rather than reformatting whole files.

- **`index.html` – "GPX-Flug → Video (9:16)"**: turns a GPX file into an animated 3D camera flight and exports it as an MP4 at 540×960 (`W`,`H`).
- **`Rundgang.html` – "Rundgang aus Laserscan und OSM"**: builds a walkable 3D world along the track from Austrian airborne laser scan (ALS) elevation data plus OSM features, rendered with Three.js.

To run either app, open the file in Chrome or Edge, or serve the folder with any static server (e.g. `python3 -m http.server`). You need internet access for the CDNs and data sources. MP4 export requires WebCodecs (`VideoEncoder`), so it only works in Chromium-based browsers.

## index.html architecture

- **Language**: German is the source text in the code, `EN` maps each German string to English. `LANG` comes from the saved choice (`#lang` switch), then the browser languages, then English. New texts: wrap in `T('…')` (placeholders `{0}`), add the English to `EN`, and use `dec()`/`LOC()` for decimals and dates. Static markup is swapped by `langPage()`; composed texts must be redrawn in `$('lang').onclick`. A missing entry silently shows German. English values must be unique, because switching back uses the reverse map. The diagnostics output stays German.
- **Map**: MapLibre GL 5.24.2 (v6 is ESM-only and drops `map.transform`). Always move the camera with `camTo(map, cam)`, never with a bare `jumpTo`: v5 looks up the terrain height with a fractional zoom there, gets 0 and then leaves out tiles, up to an empty map without any error. It is created with `interactive:false` and `preserveDrawingBuffer:true` so frames can be captured. Sources are the basemap.at orthophoto (`ORTHO`, restricted to Austria's bounds), AWS Terrarium DEM tiles for terrain, and GeoJSON sources `full`/`prog`/`head` for the full track, the progress line and the current position.
- **Track pipeline**: `parseGPX` → optional `collapsePauses` (the "merge" checkbox) → a `track` object with per-point arrays (`clon`,`clat`,`bear`, …). The camera interpolates over a fractional index using `at()`; `camPath()` smooths it over video time and `flight()` plans the speed (soft start/stop per leg). `pitchPath()` lowers the pitch below the slider value where terrain would hide the point or the camera would get too close to a slope. It uses its own height grid (`demLoad`, terrarium tiles, `track.dem`); wait for `demReady()` before preloading or exporting.
- **Timeline**: `phases()` splits the duration into intro (overview) → follow flight → outro. `stateAt(t)` mixes `overviewCam()` and `followCam(f)`. During the follow flight the camera moves at an even speed along the track, except for short stops at avatar events and photos (`dwell`, `evList`).
- **Overlay**: a separate `#hud` canvas holds the HUD via `drawHUD`, an optional procedural avatar (`drawAvatar`, activity guessed by `detectKind`, with a photo face crop; `feast()` swaps the headgear on holidays by the date of the tour; groups of up to 4 people: `PP` holds each person's photo and control values, the controls always show person `cur`, and drawing code must read them with `pv(id)` and colours with `PC()`; children (`avSex` = `b`/`g`, check with `isKid`) are scaled by `KS`, use `SF` for anything that must keep its size; at a rest people alternate between `drawDrink` and `drawEat`; dog models are entries in `DOGS`, `drawDog` holds the shared legs and poses, an optional second dog (`avDog2M`) takes every other pee/poop event and is led by person 2 in a group), optional photos along the track (`PH`, `photoPlace` by EXIF time then GPS, `drawPhoto` as card or full screen), and a snow effect (`drawSnow`, `applyWinter`).
- **Page layout**: `#top` holds the preview (`#stageWrap`), the controls (`#ctl`), `#msg` and the tabs; `#panel` holds the pages `pg0`–`pg3` (tour, figures, photos, camera & effects; `tab(i)`) and `#adv` for rarely used settings. From 760 px on, `#top` is `display:contents` and the preview stays on the left; below that, `#top` is a sticky header with a small preview. `body.empty` hides everything but the start until a tour is loaded, `body.big` is the full-screen preview (`big(on)`). `fit()` scales the preview, but the map's pixel ratio `PR` must not depend on the shown size, otherwise preloaded tiles no longer match. Every new setting goes into exactly one tab and needs an entry in `TIPS`. The loop over `TIPS` also sets the accessible name (`aria-label`) and links the label. `msg(t,true)` is a hint that disappears by itself, `msg(t)` an error that stays until closed.
- **Playback vs. export**: `tick()` drives live playback with requestAnimationFrame. `exportVideo()` steps frame by frame instead: `renderAt(t)` → `settle()` waits for map idle and tile loading → composites map + HUD → `VideoEncoder` → `Mp4Muxer`. `pickEnc` finds a supported codec config. Global flags `playing` and `exporting` gate most UI handlers.

## Rundgang.html architecture

- **Coordinates**: EPSG:3035 (LAEA Europe). Conversion uses the hand-written `laea` and `laeaInv`.
- **Elevation**: DTM and DSM GeoTIFFs are read straight from `data.bev.gv.at` with geotiff.js. Tiles are 50 km and chosen by date (`tiffFor`, `readBlockNet`). Vegetation height is DSM minus DTM, and it drives tree and building detection (`detectTrees`, `detectLidarBuildings`).
- **OSM**: Overpass queries rotate through several mirrors (`overpassNet`). Results are cached in `localStorage` under keys `osm:*` for 7 days. `classify(tags)` maps tags to world features.
- **World build**: `buildWorld()` creates a grid strip along the track. The slider settings are strip width and cell size. Ground color can come from orthophoto tiles. Geometry for trees, cars, rocks and so on is procedural, merged via `mergeNI`, and textured with canvas textures (`mkTex`).
- **Data pack**: all data access goes through cached wrappers (`readBlock`, `overpass`, `getTile`) that check `PK` (the loaded pack) before the network and record every fetch in `PK.rec`. `packSave` and `packLoad` write and read one gzip-compressed (CompressionStream) file containing the DEM blocks, OSM JSON, tiles and the GPX. That makes it possible to rebuild a scene offline. New data sources should use the same wrapper pattern so they end up in the pack.

## Notes

- index.html also uses `start.webp` (start screen) and, only after a face photo is chosen, `lib/pico.js` + `lib/facefinder` for local face detection (MIT, sources in `lib/LICENSE-pico.txt`). No external service is involved.
- Both files duplicate some helpers (`msg`, `parseGPX`, `collapsePauses`, `loadFile`, `ORTHO`). There is no shared module, so a fix in one file may be needed in the other too.
- In this dev environment the Playwright MCP browser's WebGL runs on a virtual VMware GPU (ANGLE on SVGA3D), so rendering in automated tests is slow. That is not a real-device performance signal.
- Commits so far are GitHub web uploads ("Add files via upload").

## Working rules

- Only publicly available data sources. Coverage is Austria only.
- Targets are desktop Chrome and Chrome on a Pixel 9 Pro. Hosting is via GitHub Pages, and HTTPS is required on mobile.
- Testing: serve the repo with `python3 -m http.server 8000`. Open both apps through the Playwright MCP server, once at desktop size and once in Pixel 9 Pro emulation. Take screenshots, check the console for errors, and report findings before changing code.
- Git: never push without the user's explicit OK. Work on a separate branch for each change, with small commits.
- Scratch and test scripts never go into the repo. Use `/tmp`.
- No API keys, tokens or other secrets in code or commits.
- Never commit personal GPX files or photos (`.gitignore` covers `*.gpx` and the photo folders).
- Both apps have a Content-Security-Policy meta tag and `integrity` hashes on CDN files. A new server, library or library version must be entered there, otherwise the browser blocks it.
