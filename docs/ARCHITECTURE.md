# ShareX-Lite Architecture

## Single-App Design

ShareX-Lite compiles to **one executable** (`sharex-lite`, entry `sharex_lite.main` in `app/`) rather than a multi-binary suite. Core logic lives in small, focused Blood library packages under `pkg/`, split strictly along domain and capability boundaries.

```text
workspace.blood          # Root workspace manifest ("app", "pkg/*")
app/                     # Single executable `sharex-lite`: CLI router + desktop window wiring
pkg/
  settings/              # JSON settings model, defaults, validation, load/save
  storage/               # Filename pattern expansion, path sanitization, atomic file writes
  clipboard/             # Cross-platform clipboard abstraction and backend command planner
  history/               # SQLite (`bsqlite`) capture and recording history store
  capture/               # Capture pipeline, PNG encoding (`image`), platform grabbers, demo PNG
  ui_shell/              # Unified main window state, draw tree, and update loop (`ui` + `ui.app`)
```

## Package Capabilities & Dependencies

| Package | Responsibility | Declared `caps` | External Blood Deps (`source: .Blood`) |
|---|---|---|---|
| `pkg/settings` | Settings schema, defaults, validation, JSON I/O | `.Env`, `.Fs` | None (`std.json`) |
| `pkg/storage` | UTC timestamps, filename patterns, collision-safe atomic writes | `.Clock`, `.Env`, `.Fs` | None |
| `pkg/clipboard` | Cross-platform text, file path, and PNG clipboard copy | `.Env`, `.Fs`, `.Process` | None |
| `pkg/history` | Persistent SQLite history (init, add, list, search, delete, count) | `.Clock`, `.Env`, `.Fs`, `.Stdio` | `bsqlite` |
| `pkg/capture` | PNG generation/parsing and native screen grabber invocations | `.Clock`, `.Env`, `.Fs`, `.Process` | `image` |
| `pkg/ui_shell` | Decoupled main window UI state, filter/panel views, `ui.app` runner | `[]` | `ui`, `ui.app` |
| `app` | Composition root (`sharex-lite` CLI + desktop window entry) | Host app caps | All `pkg/*`, `ui`, `ui.app` |

## Data Flow (Capture Pipeline)

1. User triggers capture from CLI (`sharex-lite capture ...`) or the unified main window.
2. `pkg/capture` produces validated PNG bytes and dimensions (either synthetic demo PNG or platform screen grab).
3. `pkg/storage` resolves the configured output folder, formats and sanitizes the filename from `pkg/settings`, and atomically writes a collision-free file.
4. `pkg/clipboard` copies the captured image or path when enabled in settings.
5. `pkg/history` records the capture metadata in SQLite so the unified window and `sharex-lite history` show it immediately.
6. In Stage 3, `pkg/s3` (planned) will upload the saved asset to Amazon S3 and record the remote URL in `pkg/history`.
