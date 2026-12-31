# Platform Support Matrix

ShareX-Lite targets Linux (Wayland and X11), Windows, and macOS from one Blood codebase. The table below distinguishes what is verified on real hosts today from what remains unverified or blocked.

| Capability | Linux (Wayland / X11) | Windows | macOS |
|---|---|---|---|
| Core settings, storage, SQLite history | Verified (`blood test` 162/162) | Verified (`157/157` + CLI smoke) | Blocked on Intel host (needs `macos-arm64` runner) |
| Unified main window (`ui` / `ui.app`) | Verified (`wgpu-native` `v29.0.1.1` + isolated visual QA) | Builds native D3D12/DirectComposition (`7.78 MiB`, no `wgpu-native` DLL); GUI unverified outside SSH Session 0 | Blood Metal/AppKit unverified (needs Apple Silicon runner) |
| Frozen region overlay + annotations | Implemented & tested (1080p r=8 blur 11.1 to 13.5 ms); live compositor capture unverified on isolated QA screen | Implemented; interactive GUI unverified | Blocked in pinned `ShareX/blood` (`25bc0c99d258` capture/cover stubs) |
| Scrolling capture | Implemented & unit-tested (`pkg/scrolling` + wheel injection) | Implemented; interactive GUI unverified | Blocked in pinned `ShareX/blood` (`25bc0c99d258` wheel stub) |
| Video recording (GIF / MP4) | Verified (`ffmpeg` live tests + Wayland DMA-BUF VAAPI/x264 `wf-recorder` plans, async stop, staged no-clobber publish) | Implemented (`ffmpeg` + `ddagrab`/Nvenc plans); live GUI recording unverified | Planned (`avfoundation` + VideoToolbox); unverified |
| Amazon S3 upload (OS TLS) | Implemented & tested (async `curl --disable --config -`, sanitized env, redacted errors); live bucket upload requires user creds | Implemented (`curl.exe` OS TLS); live bucket upload unverified | Implemented (`curl` OS TLS); unverified |
| Clipboard copy | Verified (`wl-copy` / `wl-paste` on Wayland, `xclip` on X11) | Implemented (`ui.desktop` + `clip` fallback); unverified in desktop session | Implemented (`pbcopy` / `osascript`); unverified |
| Global hotkeys & system tray | Implemented (Wayland Portal shortcuts + X11 native + tray menu) | Implemented (Win32 native hotkeys + tray); unverified in desktop session | Implemented (AppKit hotkeys + tray); unverified |

## Platform Notes & Known Blockers

- **Linux (Omarchy / Wayland and GitHub Actions `ubuntu-24.04`):** Primary verified target. Requires `wgpu-native` `v29.0.1.1` installed in `/usr/local` for native GPU window builds (see `docs/DEVELOPMENT.md`).
- **Windows:** Builds directly into a self-contained `x86_64` PE binary using native D3D12, DirectComposition, and DirectWrite with zero external GPU DLLs. Blood `0.0.25` currently hits a `GIT_CONFIG_GLOBAL=NUL` error under Git for Windows `2.51.1` during `blood pkg fetch` (tracked for `ShareX/blood`). Recording needs `ffmpeg` on `PATH`; it is not bundled. Interactive desktop UI testing requires a real interactive Windows session outside SSH Session 0.
- **macOS:** Native builds require an Apple Silicon (`arm64`) macOS host or CI runner because Blood `0.0.25` does not publish `macos-x86_64` binaries and Linux lacks a Mach-O linker and macOS SDK for cross-linking. Interactive capture, wheel injection, and cover overlays also depend on replacing the macOS stubs in `ShareX/blood`.
