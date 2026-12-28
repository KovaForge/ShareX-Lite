# ShareX-Lite (Blood) Design & Rewrite Plan

## Goal

Rebuild ShareX-Lite as a fast, lean, single-binary desktop application written in Blood (`0.0.25`), preserving clean git ancestry from `ShareX/ShareX-Canary` while removing everything outside the core capture, record, save, clipboard, history, and S3 workflow.

## Stripped From ShareX-Canary

Fork base: `ShareX/ShareX-Canary` `develop` (`be526be5e`).

Removed completely in Stage 1:
- **Rust / NSH workspace:** `Cargo.toml`, `Cargo.lock`, `nsh.json`, `crates/*` (36 crates), `benchmarking/`, `scripts/`, `packaging/`, `CANARY_DIFFERENCES.md`.
- **Out-of-scope tools & editors:** photo editor, video editor, video trimmer, audio editor, OCR, ONNX runtime, background remover, native messaging host, extension host (`extensions/`), folder/hash/QR/color/ruler side tools.
- **Uploaders & localization bloat:** 80+ non-S3 destinations and non-English localization catalogs (ShareX-Lite is English-only, S3-only for remote upload).
- **Canary CI & repo metadata:** Rust/NSH GitHub workflows and Canary-only skills.

Preserved:
- `LICENSE.txt` (GPLv3)
- `assets/icon.png` (ShareX branding icon)
- Clean git ancestry back to `ShareX/ShareX-Canary`

## Single-App Blood Workspace Layout

Unlike multi-binary tool suites, ShareX-Lite compiles to **one executable** (`sharex-lite`) backed by focused Blood library packages separated strictly by domain and capability boundaries:

```text
workspace.blood          # Root workspace manifest (app + pkg/*)
app/                     # Single executable `sharex-lite`: CLI router + main window wiring
pkg/
  settings/              # JSON config: save folder, filename pattern, clipboard, S3 config, 3 hotkeys
  storage/               # Folder resolution, pattern expansion, collision-safe atomic file saving
  clipboard/             # Cross-platform clipboard service (text, path, PNG) + injectable test double
  history/               # SQLite (`bsqlite`) capture history: insert, list, search, filter, delete
  capture/               # Capture pipeline, PNG encoding (`image`), platform grabbers, demo generator
  ui_shell/              # Unified main window UI state, view, and update loop (`ui` + `ui.app`)
```

### Package Boundaries & Capabilities

| Package | Purpose | Capabilities (`caps`) | External Blood Deps |
|---|---|---|---|
| `pkg/settings` | Settings schema, defaults, validation, JSON load/save | `.Env`, `.Fs` | None (`std.json`) |
| `pkg/storage` | Filename patterns, collision-safe paths, atomic file write | `.Clock`, `.Env`, `.Fs` | None |
| `pkg/clipboard` | Copy text, file paths, and PNG images across OSes | `.Env`, `.Fs`, `.Process` | None |
| `pkg/history` | Persistent capture history database | `.Clock`, `.Env`, `.Fs`, `.Stdio` | `bsqlite` (`.Blood`) |
| `pkg/capture` | Screen capture backends, PNG encode, Stage 1 demo image | `.Clock`, `.Env`, `.Fs`, `.Process` | `image` (`.Blood`) |
| `pkg/ui_shell` | Unified main window (actions, history list, settings panel) | `[]` (caller-driven) | `ui`, `ui.app` (`.Blood`) |
| `app` | Single binary `sharex-lite` CLI + desktop entry point | Full app host caps | All `pkg/*` + `ui`, `ui.app` |

### Minimal Default Hotkeys

Only three actions carry default hotkeys (all configurable in `settings`):
1. **Region capture:** `PrintScreen` (or `Ctrl+Shift+1` on systems reserving PrintScreen)
2. **Scrolling capture:** `Ctrl+Shift+PrintScreen` (or `Ctrl+Shift+2`)
3. **Screen recording (GIF/MP4):** `Shift+PrintScreen` (or `Ctrl+Shift+3`)

## Staged Delivery Milestones

### Stage 1: Strip, Blood Workspace Scaffold, CI, and Vertical Slice (Current)
- Strip Canary Rust/NSH tree cleanly from `develop`.
- Establish `workspace.blood` and 6 clean library packages plus `app` (`sharex-lite`).
- Implement settings load/save, folder + atomic file storage, cross-platform clipboard adapter with test double, SQLite history store, capture pipeline (`--demo` synthetic PNG plus Linux `grim` backend), CLI commands (`--version`, `--help`, `status`, `capture`, `history`, `settings`), and unified Blood `ui.app` main window skeleton.
- Wire GitHub Actions CI (`blood check`, `blood lint`, `blood test`, `blood build`).
- Verify end-to-end on Linux with `blood check`, `blood lint`, `blood test`, and real binary smoke tests.

### Stage 2: Region Capture, In-Region Annotations, and Interactive History
- Full-screen frozen region selection overlay across Linux (Wayland layer-shell / X11), Windows, and macOS.
- In-region annotation tools (rectangle, ellipse, arrow, line, freehand, highlight, text, blur/pixelate, step number, undo/redo) composited directly onto captured pixels.
- Interactive history thumbnails, quick actions (copy image, copy path, open folder, delete), and live settings editing in the unified window.
- Visual QA pass via `hypr-computer` on Linux.

### Stage 3: Scrolling Capture, GIF/MP4 Recording, S3 Upload, and Cross-Platform Packaging
- Scrolling capture (wheel injection, frame overlap detection, vertical stitch).
- Video recording (FFmpeg-backed MP4 and palette-optimized GIF with region selection and start/stop controls).
- Amazon S3 SigV4 uploader (`pkg/s3` over Blood `http` / native TLS) with custom endpoint, path-style/virtual-host URLs, and remote URL copy/history storage.
- Global hotkey registration and tray integration on Linux, Windows, and macOS plus release packaging.
