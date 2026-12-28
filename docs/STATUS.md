# Implementation Status

This document tracks what is **implemented and verified today** versus what is **planned** for upcoming stages.

## Stage 1: Blood Scaffold, Core Libraries, CLI & Main Window Skeleton (Implemented & Verified on Linux)

| Component | Status | Verification |
|---|---|---|
| Strip Canary Rust/NSH tree & preserve git ancestry | Implemented | Verified on `develop` ancestry (`be526be5e`) |
| Blood `0.0.25` workspace (`workspace.blood`, `package.lock`) | Implemented | `blood pkg lock`, `blood pkg fetch`, `blood check` (0 errors) |
| `pkg/settings` (JSON config, 3 hotkeys, S3 config) | Implemented | 6/6 unit tests passing |
| `pkg/storage` (filename patterns, sanitization, atomic write) | Implemented | 5/5 unit tests passing |
| `pkg/clipboard` (cross-platform planner & copy helpers) | Implemented | 5/5 unit tests passing |
| `pkg/history` (SQLite via `bsqlite`) | Implemented | 2/2 unit tests passing |
| `pkg/capture` (PNG encode/parse, demo PNG, native grabber) | Implemented | 5/5 unit tests passing |
| `pkg/ui_shell` (unified main window skeleton via `ui.app`) | Implemented | 4/4 unit tests passing (headless draw); live visual QA pending |
| `app` (`sharex-lite` CLI + window entry) | Implemented | 3/3 unit tests + native Linux binary (`build/sharex-lite`) smoke tests passing |
| `.github/workflows/ci.yml` | Implemented | Runs `blood pkg fetch`, `check`, `lint`, `test`, `build`, and CLI smoke test |

Workspace gate summary: `blood check` clean, `blood lint` 0 findings, `blood test` 30/30 passed.

## Stage 2: Region Capture, In-Region Annotations & Interactive History (Next)

- Full-screen frozen region capture overlay (Linux Wayland/X11, Windows, macOS).
- In-region annotation toolbar and pixel compositing (rectangle, ellipse, arrow, line, freehand, highlight, text, blur/pixelate, step numbers, undo/redo).
- History thumbnails, quick actions (copy image/path, delete), and live settings editing in the unified window.
- Visual QA pass on Linux via `hypr-computer`.

## Stage 3: Scrolling Capture, GIF/MP4 Recording, S3 Upload & Packaging (Planned)

- Scrolling capture (wheel injection and vertical image stitching).
- FFmpeg-backed MP4 and palette-optimized GIF screen recording.
- Amazon S3 SigV4 uploader (`pkg/s3`) with custom endpoints and remote URL history/clipboard integration.
- Global hotkey registration, system tray integration, and cross-platform release packaging.
