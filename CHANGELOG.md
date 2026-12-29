# Changelog

All notable changes to ShareX-Lite are documented in this file.

## Unreleased

### Added
- Initial Blood workspace scaffold for single-app ShareX-Lite (`app` plus `pkg/settings`, `pkg/storage`, `pkg/clipboard`, `pkg/history`, `pkg/capture`, and `pkg/ui_shell`).
- Settings persistence for save folder, clipboard behavior, S3 configuration, and minimal hotkeys (region, scrolling, record).
- Collision-safe file storage, cross-platform clipboard adapter, SQLite capture history, and Stage 1 CLI plus unified main window skeleton.
- GitHub Actions CI running `blood check`, `blood lint`, `blood test`, and Linux binary builds.

### Changed
- Pin the Blood packages to the ShareX fork to prepare native desktop capture and controls.

### Removed
- Stripped legacy ShareX-Canary Rust/NSH workspace, extra editors (photo, video, audio), OCR/ONNX, background remover, native messaging host, non-English localization catalogs, and non-S3 uploaders.
