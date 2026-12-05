# Knox Isometric Survival — DEADWATER

**A single-player isometric zombie survival game** set in Knox County, 1993.

## Downloads

Published builds will be attached to the [GitHub Releases page](https://github.com/siddop422/RBRRBRB/releases):

- `Knox-Isometric-Survival.html` — self-contained offline browser build
- `Knox-Isometric-Survival-Setup.exe` — Windows installer
- `Knox-Isometric-Survival-Portable.exe` — portable desktop executable
- `Knox-Isometric-Survival-Source.tar.xz` — complete project source
- `SHA256SUMS.txt` — build checksums

The HTML build embeds its JavaScript and CSS and does not require a server or internet connection. The Windows application uses the Windows WebView2 runtime.

## Controls

WASD move · Shift sprint · C sneak · Right mouse + left mouse attack · Space shove/horn · E interact · V enter/exit vehicle · Q shout/siren · F flashlight · N map · I inventory · H health · Mouse wheel zoom.

## Building from source

The source archive is split into binary Git objects under `source/parts/` to keep each Git blob small. GitHub Actions reassembles the archive, extracts it, installs Node and Rust dependencies, runs the game rules tests and TypeScript check, builds the single-file HTML and Windows Tauri app, then publishes the assets as release `v1.0.0`.

To run the web version locally after extracting the source: install Node.js 22, run `npm install`, then `npm run dev`. To build the standalone HTML, run `npm run build`. Windows desktop packaging requires the Tauri Windows prerequisites and WebView2.
