# Platform Support Matrix

ShareX-Lite targets Linux (Wayland and X11), Windows, and macOS from one Blood codebase. The table below distinguishes what is implemented and verified today from what is planned in Stages 2 and 3.

| Capability | Linux (Wayland / X11) | Windows | macOS |
|---|---|---|---|
| Core settings, storage, SQLite history | Implemented & tested (Stage 1) | Pure Blood (Stage 1, CI pending) | Pure Blood (Stage 1, CI pending) |
| Unified main window (`ui` / `ui.app`) | Implemented skeleton (Stage 1, visual QA pending) | Blood `ui` D3D12/Win32 (untested on host) | Blood `ui` Metal/AppKit (untested on host) |
| Screen capture (Stage 1 backend) | `grim` (Wayland) / `import` (X11) + `--demo` PNG | `--demo` PNG (native grabber Stage 2) | `screencapture -x` + `--demo` PNG (untested on host) |
| Clipboard copy | `wl-copy` (Wayland) / `xclip` (X11) | `clip` / PowerShell plan (untested on host) | `pbcopy` / `osascript` plan (untested on host) |
| Frozen region overlay + annotations | Planned (Stage 2) | Planned (Stage 2) | Planned (Stage 2) |
| Scrolling capture | Planned (Stage 3) | Planned (Stage 3) | Planned (Stage 3) |
| Video recording (GIF / MP4) | Planned (Stage 3, FFmpeg) | Planned (Stage 3, FFmpeg) | Planned (Stage 3, FFmpeg) |
| Amazon S3 upload | Planned (Stage 3) | Planned (Stage 3) | Planned (Stage 3) |
| Global hotkeys & system tray | Planned (Stage 3) | Planned (Stage 3) | Planned (Stage 3) |

## Notes

- Linux Wayland is the primary development and verification environment during Stage 1.
- Windows and macOS native capture overlays, global hotkeys, and release packaging will be verified on real target hosts in Stages 2 and 3.
