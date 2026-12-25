# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

**"GPX-Flug → Video (9:16)"** is a single-file browser app (`index.html`, inline CSS and JS) that turns a GPX file recorded in Austria into an animated 3D camera flight and exports it as an MP4 at 540×960 (`W`,`H`). The UI is German and English (see Language). There is no build step, no package.json, no tests and no linter. Libraries load from CDNs via `<script>` tags. The code is written in a dense, minified-looking style: short names, many statements per line, a `$` helper for `getElementById`. Keep edits in that style rather than reformatting whole files.

The second app, "Rundgang aus Laserscan und OSM", moved to its own repo `gpx-rundgang` in December 2026. `Rundgang.html` here is only a redirect to https://n3lo-droid.github.io/gpx-rundgang/ so that old links keep working.

To run it, open the file in Chrome or Edge, or serve the folder with any static server (e.g. `python3 -m http.server`). You need internet access for the CDNs and data sources. MP4 export requires WebCodecs (`VideoEncoder`), so it only works in Chromium-based browsers.

## index.html architecture

- **Language**: German is the source text in the code, `EN` maps each German string to English. `LANG` comes from the saved choice (`#lang` switch), then the browser languages, then English. New texts: wrap in `T('…')` (placeholders `{0}`), add the English to `EN`, and use `dec()`/`LOC()` for decimals and dates. Static markup is swapped by `langPage()`; composed texts must be redrawn in `$('lang').onclick`. A missing entry silently shows German. English values must be unique, because switching back uses the reverse map. The diagnostics output stays German.
- **Map**: MapLibre GL 5.24.2 (v6 is ESM-only and drops `map.transform`). Always move the camera with `camTo(map, cam)`, never with a bare `jumpTo`: v5 looks up the terrain height with a fractional zoom there, gets 0 and then leaves out tiles, up to an empty map without any error. It is created with `interactive:false` and `preserveDrawingBuffer:true` so frames can be captured. Sources are the basemap.at orthophoto (`ORTHO`, restricted to Austria's bounds), AWS Terrarium DEM tiles for terrain, and GeoJSON sources `full`/`prog`/`head` for the full track, the progress line and the current position.
- **Export imagery**: only the export uses the layer `orthox` (`ortho://` protocol, `orthoTile`, up to zoom 19); the preview stays at zoom 16 (`ortho`/`orthohi`). basemap.at prints the year of the photo into zoom 17 and 18 at a fixed spot of a 320 px grid (`YEAR`); these spots are filled from zoom 19, which has no numbers. Test Q2 fails if basemap.at moves them. Missing fine tiles near the border fall back to the coarser zoom. A smaller `tileSize` would be sharper still, but needs about four times as many requests.
- **Track pipeline**: `parseGPX` → optional `collapsePauses` (the "merge" checkbox) → a `track` object with per-point arrays (`clon`,`clat`,`bear`, …). The camera interpolates over a fractional index using `at()`; `camPath()` smooths it over video time and `flight()` plans the speed (soft start/stop per leg). `pitchPath()` lowers the pitch below the slider value where terrain would hide the point or the camera would get too close to a slope. It uses its own height grid (`demLoad`, terrarium tiles, `track.dem`); wait for `demReady()` before preloading or exporting.
- **Timeline**: `phases()` splits the duration into intro (overview) → follow flight → outro. `stateAt(t)` mixes `overviewCam()` and `followCam(f)`. During the follow flight the camera moves at an even speed along the track, except for short stops at avatar events and photos (`dwell`, `evList`).
- **Overlay**: a separate `#hud` canvas holds the HUD via `drawHUD`, an optional procedural avatar (`drawAvatar`, activity guessed by `detectKind`, with a photo face crop; `feast()` swaps the headgear on holidays by the date of the tour; groups of up to 4 people: `PP` holds each person's photo and control values, the controls always show person `cur`, and drawing code must read them with `pv(id)` and colours with `PC()`; children (`avSex` = `b`/`g`, check with `isKid`) are scaled by `KS`, use `SF` for anything that must keep its size; at a rest people alternate between `drawDrink` and `drawEat`; dog models are entries in `DOGS`, `drawDog` holds the shared legs and poses, an optional second dog (`avDog2M`) takes every other pee/poop event and is led by person 2 in a group), optional photos along the track (`PH`, `photoPlace` by EXIF time then GPS, `drawPhoto` as card or full screen), and a snow effect (`drawSnow`, `applyWinter`).
- **Page layout**: `#top` holds the preview (`#stageWrap`), the controls (`#ctl`), `#msg` and the tabs; `#panel` holds the pages `pg0`–`pg3` (tour, figures, photos, camera & effects; `tab(i)`) and `#adv` for rarely used settings. From 760 px on, `#top` is `display:contents` and the preview stays on the left; below that, `#top` is a sticky header with a small preview. `body.empty` hides everything but the start until a tour is loaded, `body.big` is the full-screen preview (`big(on)`). `fit()` scales the preview, but the map's pixel ratio `PR` must not depend on the shown size, otherwise preloaded tiles no longer match. Every new setting goes into exactly one tab and needs an entry in `TIPS`. The loop over `TIPS` also sets the accessible name (`aria-label`) and links the label. `msg(t,true)` is a hint that disappears by itself, `msg(t)` an error that stays until closed.
- **Playback vs. export**: `tick()` drives live playback with requestAnimationFrame. `exportVideo()` steps frame by frame instead: `renderAt(t)` → `settle()` waits for map idle and tile loading → composites map + HUD → `VideoEncoder` → `Mp4Muxer`. `pickEnc` finds a supported codec config. Global flags `playing` and `exporting` gate most UI handlers.

## Notes

- index.html also uses `start.webp` (start screen) and, only after a face photo is chosen, `lib/pico.js` + `lib/facefinder` for local face detection (MIT, sources in `lib/LICENSE-pico.txt`). No external service is involved.
- Some helpers (`msg`, `parseGPX`, `collapsePauses`, `loadFile`, `ORTHO`) also exist in `index.html` of the `gpx-rundgang` repo. There is no shared module, so a fix here may be needed there too.
- In this dev environment the Playwright MCP browser's WebGL runs on a virtual VMware GPU (ANGLE on SVGA3D), so rendering in automated tests is slow. That is not a real-device performance signal.
- Commits so far are GitHub web uploads ("Add files via upload").

## Working rules

- Only publicly available data sources. Coverage is Austria only.
- Targets are desktop Chrome and Chrome on a Pixel 9 Pro. Hosting is via GitHub Pages, and HTTPS is required on mobile.
- Testing: serve the repo with `python3 -m http.server 8000`. Open the app through the Playwright MCP server, once at desktop size and once in Pixel 9 Pro emulation. Take screenshots, check the console for errors, and report findings before changing code.
- Git: never push without the user's explicit OK. Work on a separate branch for each change, with small commits.
- Scratch and test scripts never go into the repo. Use `/tmp`.
- No API keys, tokens or other secrets in code or commits.
- Never commit personal GPX files or photos (`.gitignore` covers `*.gpx` and the photo folders).
- The app has a Content-Security-Policy meta tag and `integrity` hashes on CDN files. A new server, library or library version must be entered there, otherwise the browser blocks it.
