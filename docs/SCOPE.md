# ShareX-Lite Scope & Goals

## Product Goal

Provide a lightweight, single-executable screen capture and recording application written in Blood (`0.0.25`) that preserves clean git ancestry from `ShareX/ShareX-Canary` while removing everything outside the core capture, annotate, record, save, clipboard, history, and Amazon S3 workflow.

## Kept Features

1. **Region capture with in-region annotations**
   - Interactive frozen-screen region selection across Linux (Wayland/X11), Windows, and macOS.
   - Lightweight in-region annotation tools (shapes, arrows, text, blur/pixelate, highlight, step numbers, undo/redo) applied before save/copy/upload.
2. **Scrolling capture**
   - Automated scrolling and vertical frame stitching for tall windows and pages.
3. **Video recording (GIF and MP4)**
   - Region and screen recording exported as MP4 or palette-optimized GIF.
4. **Save to folder and copy to clipboard**
   - Configurable destination folder, filename pattern expansion, collision-safe atomic writes, and clipboard copy for captured images, paths, and URLs.
5. **Amazon S3 upload**
   - Direct S3 upload with configurable bucket, region, endpoint, prefix, custom domain, and path-style addressing. Credentials stay out of tracked config files.
6. **Unified main window**
   - Single English-only window hosting primary capture triggers, searchable/filterable capture history, and compact settings.
7. **Minimal default hotkeys**
   - Only three default hotkeys:
     - Region capture: `PrintScreen`
     - Scrolling capture: `Ctrl+Shift+PrintScreen`
     - Video recording: `Shift+PrintScreen`

## Explicitly Stripped From ShareX-Canary

Fork base: `ShareX/ShareX-Canary` `develop` (`be526be5e`).

- Entire Rust/NSH workspace (`Cargo.toml`, `Cargo.lock`, `nsh.json`, 36 `crates/*` packages, Rust scripts, and Rust CI workflows).
- Standalone editors: photo editor, video editor, video trimmer, audio editor.
- AI and heavy utilities: OCR, ONNX runtime, background remover, native messaging host, extension host (`extensions/`), folder indexer, hash checker, QR/color/ruler side tools.
- Uploader sprawl: all 80+ non-S3 destinations.
- Multi-language localization catalogs (ShareX-Lite is English-only).
