# Changelog

All notable changes to ShareX-Lite are documented in this file.

## Unreleased

### Added
- Change the file name pattern for new captures in Settings.
- Select and annotate a region on a frozen desktop preview, or select a scrollable area and stitch it into one image.
- Record a selected region as MP4 or GIF with session-owned staging, non-clobbering output naming, pipe-safe encoder logging, and bounded graceful stop.
- Upload captures to Amazon S3 using system `curl` (OS TLS) with sanitized child environments and redacted error messages, persisting remote URLs to history and optional clipboard copy.
- Switch between light and dark themes and start captures from the system tray or desktop shortcuts where supported.
- Initial Blood workspace scaffold for single-app ShareX-Lite (`app` plus `pkg/settings`, `pkg/storage`, `pkg/clipboard`, `pkg/history`, `pkg/capture`, and `pkg/ui_shell`).
- Settings persistence for save folder, clipboard behavior, S3 configuration, and minimal hotkeys (region, scrolling, record).
- Collision-safe file storage, cross-platform clipboard adapter, SQLite capture history, and CLI plus unified main window.
- GitHub Actions CI running `blood check`, `blood lint`, `blood test`, and Linux `wgpu-native` binary builds.

### Changed
- Offloaded S3 uploads and recording finalization onto background worker threads so the desktop UI stays responsive during uploads and GIF/MP4 transcodes.
- Removed the 180 ms compositor delay on region saves and released duplicate full-screen capture pixels immediately after GPU upload.
- Updated `docs/STATUS.md` and `docs/PLATFORMS.md` with verified Linux, Windows, and macOS build and runtime findings.
- Pin the Blood packages to the ShareX fork to support native desktop capture and controls.

### Fixed
- Remove the tray icon and shortcuts as soon as you quit, instead of leaving them unresponsive while a recording finishes.
- Keep a recording in your history if you quit while it is still finishing. The app closes after the file is saved, and does not upload or copy it.
- Upload to S3 with curl 8.23. Every upload failed before it connected.
- Quit promptly while uploading to S3. The running upload is stopped and waiting ones are not started. The files stay in your history.
- Keep long MP4 recordings. Finishing a large file could take more than 8 seconds, and the recording was then deleted. The limit is now 2 minutes.
- Press Backspace to erase typed characters with the Text tool.
- Type with the Text tool on any display on Windows. With two or more displays, the text was often lost.
- Save and copy a region from a lower-scaled display at its real size. Beside a more highly scaled display, captures came out enlarged.
- Start the recording timer only once capture has really begun, and say so if it never starts. A slow first start could lose the beginning of a recording.
- Record the area you selected on Windows when a display is scaled above 100%, and on displays left of or above the main one.
- Restricted the Details inspector and all capture actions strictly to visible filtered items so hidden items can no longer be copied, opened, uploaded, or removed.
- Styled Settings toggle switches in ShareX-Lite's dark and light blue palettes with flush label alignment and high-contrast knobs.
- Balanced the Recording action card beside Region Capture and Scrolling Capture so Settings fits cleanly at `1280x800` without clipping Hotkeys, with scroll cues on compact viewports.
- Added muted input placeholders, higher-contrast hover and keyboard focus outlines, wrapped inspector file paths, separated history removal controls, and error/warning status bar tinting.
- Hardened S3 `curl` invocations with `--disable` first, stripped ambient `SHAREX_S3_*` credentials from child environments, and kept Settings UI state dirty with an inline error when disk writes fail.

### Removed
- Stripped legacy ShareX-Canary Rust/NSH workspace, extra editors (photo, video, audio), OCR/ONNX, background remover, native messaging host, non-English localization catalogs, and non-S3 uploaders.
