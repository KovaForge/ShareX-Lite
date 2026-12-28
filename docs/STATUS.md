# Implementation Status

This document tracks what is **implemented and verified today** versus what is **planned** or **not yet verified**.

## Stage 1: Blood Scaffold, Core Libraries, CLI & Main Window Skeleton (Implemented & Verified on Linux)

| Component | Status | Verification |
|---|---|---|
| Strip Canary Rust/NSH tree & preserve git ancestry | Implemented | Verified on `develop` ancestry (`be526be5e`) |
| Blood `0.0.25` workspace (`workspace.blood`, `package.lock`) | Implemented | `blood pkg lock`, `blood pkg fetch`, `blood check` (0 errors) |
| `pkg/settings` (JSON config, 3 hotkeys, S3 config) | Implemented | 6/6 unit tests passing |
| `pkg/storage` (filename patterns, sanitization, atomic write) | Implemented | 5/5 unit tests passing |
| `pkg/clipboard` (cross-platform planner & copy helpers) | Implemented | 5/5 unit tests passing |
| `pkg/history` (SQLite via `bsqlite`) | Implemented | 2/2 unit tests passing |
| `pkg/capture` (PNG encode/parse, demo PNG, native grabber) | Implemented | 5/5 Stage 1 tests passing (expanded to 7 in Stage 2) |
| `pkg/ui_shell` (unified main window skeleton via `ui.app`) | Implemented | 4/4 Stage 1 tests passing (expanded to 6 in Stage 2) |
| `app` (`sharex-lite` CLI + window entry) | Implemented | 3/3 Stage 1 tests + Linux CLI smoke test passing |
| `.github/workflows/ci.yml` & `docs/DEVELOPMENT.md` | Implemented | Runs `blood pkg fetch`, `check`, `lint`, `test`, `build` with Linux `wgpu-native` `v29.0.1.1`, and CLI smoke test |

Stage 1 baseline workspace gate: `blood check` clean, `blood lint` 0 findings, `blood test` 30/30 passed.

## Stage 2: Region Capture, In-Region Annotations & Interactive History (In Progress)

### Implemented & Unit-Tested

- `pkg/annotations` (12 tests): rectangle, ellipse, arrow, line, highlight, blur, pixelate, step numbers, undo/redo, opaque blend fast path, single-blend hollow rect corners, and in-place `render_into`.
- `pkg/region_select` (9 tests): multi-monitor virtual desktop bounds, pixel magnifier, drag/move/resize, and keyboard nudges.
- `pkg/overlay` (10 tests): frozen desktop backdrop, magnifier, monitor-clamped wrapping toolbar, grouped undo/redo, in-place `composite()` rendering without redundant crop cloning, and cropped RGBA outcome.
- `pkg/hotkeys` (7 tests): canonical hotkey parser, conflict validator, and X11/Wayland/Windows/macOS registration planner.
- `pkg/capture` (7 tests): RGBA PNG decode, overflow-safe crop, and PNG encode bridge alongside Stage 1 capture helpers.
- `pkg/ui_shell` (6 tests): interactive case-insensitive history search, selected-item details inspector, empty-state copy fix, and live settings editing with `pkg/hotkeys` validation (headless `ui.View` tests passing).
- `app/`: Stage 2 CLI region crop and repeatable `--annotate` compositing, `history delete`, XDG data directory path resolution and readable timestamps, and desktop UI `Action` dispatch wiring.

### Not Yet Verified / Pending

- Live on-screen Linux visual QA via `hypr-computer` (blocked locally until system `wgpu-native` `v29.0.1.1` is installed; configured in CI and documented in `docs/DEVELOPMENT.md`).
- Interactive fullscreen desktop overlay event-loop integration (Wayland, X11, Windows, macOS).
- Windows and macOS builds and runtime verification.

## Stage 3: Scrolling Capture, GIF/MP4 Recording, S3 Upload & Packaging (In Progress / Planned)

### Pure Packages Landed & Unit-Tested

- `pkg/scrolling` (7 tests): vertical image stitching with wrapping FNV-1a row hashing, sparse-SAD early rejection for tolerant matching, and single-allocation output buffer.
- `pkg/recording` (6 tests): cross-platform ffmpeg command planner with MP4 `-movflags +faststart` and macOS video-only `screen:none` audio selection.
- `pkg/s3` (11 tests): SigV4 PUT signer with sorted canonical headers, typed `Content-Type` signing, and strict key/path segment validation. Blood `std.crypto` is pre-alpha and unaudited; production upload transport must use OS TLS rather than Blood `pkg/tls`.
- `pkg/tray` (7 tests): tray menu and status state machine.

### Remaining for Stage 3

- Live OS transport and upload wiring for S3 (using OS TLS) with remote URL history and clipboard integration.
- Live ffmpeg execution and Aoife Performance Gate benchmarking (including Windows `ddagrab` / `Nvenc` download path and Wayland `ffv1` temp file overhead).
- Live OS global hotkey and system tray bridges across Linux, Windows, and macOS.
- Scrolling capture wheel injection and cross-platform release packaging.
