# Implementation Status

This document tracks what is **implemented and verified today** versus what is **planned** or **not yet verified**.

## Stage 1: Blood Scaffold, Core Libraries, CLI & Main Window Skeleton (Verified)

| Component | Status | Verification |
|---|---|---|
| Strip legacy Rust/NSH tree & preserve git ancestry | Implemented | Verified on `develop` ancestry (`be526be5e`) |
| Blood `0.0.25` workspace (`workspace.blood`, `package.lock`) | Implemented | `blood pkg lock`, `blood pkg fetch`, `blood check` (0 errors) |
| `pkg/settings` (JSON config, 3 hotkeys, S3 config) | Implemented | Unit tests passing |
| `pkg/storage` (filename patterns, sanitization, atomic write) | Implemented | Unit tests passing |
| `pkg/clipboard` (cross-platform planner & copy helpers) | Implemented | Unit tests passing |
| `pkg/history` (SQLite via `bsqlite`) | Implemented | Unit tests passing |
| `pkg/capture` (PNG encode/parse, demo PNG, native grabber) | Implemented | Unit tests passing |
| `.github/workflows/ci.yml` & `docs/DEVELOPMENT.md` | Implemented | Runs `blood pkg fetch`, `check`, `lint`, `test`, `build` with Linux `wgpu-native` `v29.0.1.1`, and CLI smoke test |

## Stage 2: Region Capture, In-Region Annotations & Interactive History (Verified)

- `pkg/annotations`: rectangle, ellipse, arrow, line, highlight, blur, pixelate, step numbers, undo/redo, opaque blend fast path, single-blend hollow rect corners, and in-place `render_into`. 1080p radius-8 blur benchmarked at 11.1 to 13.5 ms (roughly 8x faster than the 103.16 ms baseline).
- `pkg/region_select`: multi-monitor virtual desktop bounds, pixel magnifier, drag/move/resize, and keyboard nudges.
- `pkg/overlay`: frozen desktop backdrop, magnifier, monitor-clamped wrapping toolbar, all in-scope tools (shapes, arrows, text entry with Backspace editing, highlight, blur/pixelate, step numbers), grouped undo/redo, in-place `composite()` rendering without redundant crop cloning, and cropped RGBA outcome. Full-screen CPU capture buffers are released immediately after GPU upload.
- `pkg/hotkeys`: canonical hotkey parser, conflict validator, and X11/Wayland/Windows/macOS registration planner.
- `pkg/ui_shell` (15 tests): interactive history filters and case-insensitive search, visible-only details inspector with wrapped file paths and separated history removal, dark and light themes with themed switches and visible focus/hover feedback, balanced capture/recording action bar, status error/warning tinting, and settings layout fitting cleanly at `1280x800` with compact scroll cues.

## Stage 3: Live Desktop App, Scrolling Capture, Recording & S3 Upload (Verified on Linux and Windows, Except as Listed Below)

- **Live desktop event loop (`app/`):** Multi-window `ui.app.Runner` integrating main window, fullscreen frozen region cover overlays, scrolling capture wheel injection + stitcher (`pkg/scrolling`), global hotkeys (X11/Win32/macOS native plus Wayland Portal shortcuts), and system tray menu/status (`pkg/tray`). Region saves run without compositor sleep; `SaveSettings` preserves runtime state and dirty/error indicators on write failures.
- **Async OS-TLS S3 upload (`pkg/s3` + `app/`):** Live uploads run off the UI thread on `std.tasks.PoolTasks` worker channels polled in `poll_desktop`, using system `curl --disable --config -` (OS TLS, never unaudited Blood `pkg/tls`), sanitized child environments stripping `SHAREX_S3_*` credentials, and redacted HTTP/process error diagnostics. Remote URLs persist to SQLite history and optionally copy to the clipboard.
- **Async GIF/MP4 recording (`pkg/recording` + `app/`):** Wayland DMA-BUF VAAPI and x264 (`wf-recorder`), X11/Windows/macOS `ffmpeg`, session-owned staging directories with no-clobber sibling publish, pipe-safe stderr file redirection, bounded graceful stop (120 s timeout with abort/reap, so a long MP4 can finish its `+faststart` rewrite), off-thread `recording.stop` finalization with double-stop guards, and a history row for a recording still finalising when the app quits.

## Stage 4: Scope Gap Fixes (Verified on Linux and Windows)

- **Filename pattern setting:** the Settings panel now edits the capture file name pattern end to end, through draft validation, saved JSON settings, shell config sync, and new capture naming.
- **Text annotation editing:** Backspace erases typed characters and spaces through the real cover input path and overlay history without removing earlier marks.
- **Recording across displays:** Windows recording uses physical desktop pixels on scaled displays (fixing wrong regions at 125%/150% scaling), and displays left of or above the primary one (negative desktop origins) can be recorded on Windows and Wayland while other targets reject negative coordinates. Full-display areas stay inside the desktop when high scaling rounds a display position. The recording error message now reflects the selected-area limit instead of blaming the primary display.
- **Typing on several displays:** on Windows a click on a capture cover now takes the keyboard. Before, one cover kept it, so text typed on another display was lost.
- **Capture size on mixed scaling:** a region inside one lower-scaled display is saved and copied at that display's own pixel size, with background pixels identical to the frozen screen. Marks are carried over pixel by pixel so 1 px lines are kept (a 1 px gap between marks can close). Covered by headless tests; not rechecked on a real Windows desktop.
- **Recording start:** with FFmpeg (Windows, X11, macOS) the app shows that recording is starting and begins the timer only once FFmpeg has its first frame. After 30 s without one, or if FFmpeg exits first, it says so and saves nothing. Wayland `wf-recorder` gives no such signal and starts the timer at once. The slow first start on Windows was inferred, not measured, and this change has not been rechecked on a real Windows desktop.
- **Known limit:** at 225% scaling or more, recording a whole display that sits 1 px out of line with the primary one can still fail, because Blood reports its position as 0. An exact fix needs a change in Blood.

### Platform Verification Summary

- **Linux (Wayland/Hyprland & GitHub Actions `ubuntu-24.04`):** Blood `0.0.25` + `wgpu-native` `v29.0.1.1` native GPU window verified (`build/sharex-lite` linked against `libwgpu_native.so`). Full workspace gate green (`blood check` ok, `blood lint` 0 errors with 1 pre-existing style advice, `blood test` 174/174 passed). Isolated desktop visual QA exercised Dark and Light modes, Wayland clipboard copy (`wl-copy`/`wl-paste`), file opening (`xdg-open`), settings persistence and validation, S3 error handling, and capture recovery.
- **Windows (`x86_64` PE verified on an ARM64 Windows host):** Blood `0.0.25` native D3D12 + DirectComposition + DirectWrite build verified with the capture size and recording start fixes (`7.80 MiB`, zero external `wgpu-native` DLL required), with 169/169 tests across the app and package suites passing after the exit and stop cleanup. CLI smoke tests (`--version`, `capture --demo`, `status`, `history`) passed in an earlier run. Known toolchain blocker: Blood `0.0.25` passes `GIT_CONFIG_GLOBAL=NUL` (and `-c core.hooksPath=NUL`, `-c core.attributesFile=NUL`) during `blood pkg fetch`, which Git for Windows `2.51.1` rejects (`Invalid argument`); upstream/fork fix is tracked for `ShareX/blood`. Recording needs `ffmpeg` on `PATH`; it is not bundled. Checked in a real desktop session on 1 January 2027 with a 100% primary display and a 125% display at x = -380: main window, both themes, saving Settings, region capture, annotations, undo and redo, Text and Backspace on both displays, Save and Copy, an 80-line scrolling capture, MP4 of the whole scaled display (2302x1534, 8.2 s at 30 fps), GIF, custom global hotkeys, and the tray menu (Region Capture and Quit). A clean 500x500 px region on the 100% display was saved at 500x500 and matched the screen exactly, and an annotated one was saved and copied at the same size. A recording showed the starting state, then counted to 0:07 and saved 7.7 s. Not checked: a slow first FFmpeg start after a restart, the default Print Screen hotkeys, desktop notifications, and S3 upload.
- **macOS:** Blocked by two verified gaps: (a) Intel `x86_64` macOS hosts cannot run `blood 0.0.25` natively (only `macos-arm64` binaries are published, and Linux cannot cross-link Mach-O without a Mach-O linker and macOS SDK), requiring an Apple Silicon (`arm64`) macOS host or runner; (b) the pinned `ShareX/blood` revision (`25bc0c99d258`) still has macOS stubs for screen capture, wheel injection, and cover windows.
