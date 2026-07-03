# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single cross-platform **Electron 22 + Vue 3 + Vite** desktop app
("短视频工厂 / AI Short Video Factory"). There is no separate backend server —
all native logic (SQLite, FFmpeg, EdgeTTS, IPC) runs in the Electron **main
process** and is called from the Vue renderer. Standard scripts live in
`package.json` (`dev`, `build`, `format`). CI/packaging steps are in
`.github/workflows/build.yml`.

### Node version (important)
- `engines` requires Node `>=22.17.0` with `engine-strict=true` (`.npmrc`), but
  the default `node` on the VM is older (`v22.14.0`) and will make `pnpm install`
  fail. Use the nvm-installed **Node 22.22.2** by prepending it to `PATH`:
  `export PATH="$HOME/.nvm/versions/node/v22.22.2/bin:$PATH"`
  The update script already installs deps with this Node; run the export above in
  any shell before `pnpm dev` / `pnpm exec ...`.

### Running the app (`pnpm dev`)
- `pnpm dev` starts Vite and auto-launches Electron via `vite-plugin-electron`.
  When Electron exits, the whole `pnpm dev` process exits too (the plugin hooks
  the child `exit` to `process.exit`).
- The Electron GUI renders on `DISPLAY=:1`.
- **Headless GPU caveat:** on this VM Electron's GPU process fails to launch and
  the app quits on startup unless GPU is disabled. `vite-plugin-electron`
  hard-codes the Electron argv (`[".", "--no-sandbox"]`) with no config hook, so
  the reliable no-code-change fix is to wrap the installed `electron` binary to
  always append the needed flags. This wrapper lives inside `node_modules` and is
  **wiped by every `pnpm install`**, so re-apply it after install and before
  running. Idempotent one-liner:
  ```sh
  D="$(dirname "$(node -e "console.log(require('electron'))")")"; \
  [ -f "$D/electron.real" ] || mv "$D/electron" "$D/electron.real"; \
  printf '#!/bin/sh\nexec "$(dirname "$0")/electron.real" "$@" --disable-gpu --disable-gpu-compositing --disable-software-rasterizer --disable-dev-shm-usage\n' > "$D/electron"; \
  chmod +x "$D/electron"
  ```
  (`--disable-dev-shm-usage` is essential — the container's small `/dev/shm`
  otherwise crashes the renderer even with `--disable-gpu`.)
- Start it detached (Vite dev server survives on `http://localhost:5173/`), e.g.
  inside a tmux session running `pnpm dev`.

### Audio / screen recording caveat
- The VM has no sound card. TTS "try listen" synthesis (renderer → IPC →
  EdgeTTS over the network → base64 MP3) succeeds and shows a "Playing
  try-listen audio" toast, but audio *playback* logs harmless `ALSA ... No such
  file or directory` errors. During audio playback the screen recorder cannot
  capture the Electron window (shows a black frame / spinning cube); use
  screenshots to verify UI state in that window.
- The `[bus.cc] Failed to connect to the bus`, `libva`, and `dri3` errors in the
  Electron log are benign container warnings.

### SQLite native binding
- In dev the main process loads a prebuilt binding from
  `native/better-sqlite3/better-sqlite3-v9.6.0-electron-v110-<platform>-<arch>.node`
  (checked into the repo; `linux-x64` is present). No rebuild is needed for dev.

### Lint / typecheck / format
- There is no dedicated lint script. Typecheck with `pnpm exec vue-tsc --noEmit`.
- Format check: `pnpm exec prettier --check .` (a couple of files are
  pre-existing prettier warnings); auto-fix with `pnpm format`.

### Build / packaging
- `pnpm build` runs `vue-tsc` + `vite build` + `electron-builder`. Packaging is
  heavy and needs extra Linux system libs (see `.github/workflows/build.yml`);
  it is not required for development.
