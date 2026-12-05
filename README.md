# Knox Isometric Survival — DEADWATER

**A single-player isometric zombie survival game** set in Knox County, 1993.

## Downloads

The [GitHub Releases page](https://github.com/siddop422/RBRRBRB/releases) will contain:

- `Knox-Isometric-Survival.html` — self-contained offline browser build
- `Knox-Isometric-Survival-Setup.exe` — Windows installer
- `Knox-Isometric-Survival-Portable.exe` — portable desktop executable
- `Knox-Isometric-Survival-Source.tar.gz` — complete project source
- `SHA256SUMS.txt` — checksums for the packaged builds

The offline HTML has its JavaScript and CSS embedded and does not require a server or internet connection. The Windows app uses the Windows WebView2 runtime.

## Controls

WASD move · Shift sprint · C sneak · Right mouse + left mouse attack · Space shove/horn · E interact · V enter/exit vehicle · Q shout/siren · F flashlight · N map · I inventory · H health · Mouse wheel zoom.

## Source and builds

The complete editable app source is in `source/knox-isometric-survival-source.tar.gz`. The Windows GitHub Actions workflow extracts it, installs Node/Rust build dependencies, runs the game rules tests and TypeScript check, builds the single-file HTML and Tauri Windows app, then publishes the assets to release `v1.0.0`.
