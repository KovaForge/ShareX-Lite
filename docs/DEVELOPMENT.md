# Development Guide

## Prerequisites

- **Blood `0.0.25`** (`blood --version`). Install from [ShareX/blood](https://github.com/ShareX/blood) or [anomalyco/blood](https://github.com/anomalyco/blood/releases).
- **Clang 16+** (`clang --version`).
- **Linux desktop build headers:** `pkg-config`, `libwayland-dev`, `libxkbcommon-dev`, `libx11-dev`, `libxcb1-dev`, `libxcb-randr0-dev`, `libdbus-1-dev`, `libharfbuzz-dev`, `libfreetype-dev`, `libfontconfig1-dev`.
- **Optional Linux runtime tools (Stage 1 capture/clipboard):** `grim` (Wayland capture), `wl-copy` (Wayland clipboard), `xclip` / `import` (X11), `ffmpeg` (Stage 3 recording).

## Everyday Commands

```sh
# Fetch locked Blood dependencies
blood pkg fetch

# Fast package test loop
blood test pkg/settings
blood test pkg/storage pkg/history

# Full workspace finish gate
blood check
blood lint
blood test

# Build the single sharex-lite executable
mkdir -p build && blood build sharex_lite.main -o build/sharex-lite

# Smoke-test the built binary
./build/sharex-lite --version
./build/sharex-lite status
./build/sharex-lite capture --demo --output /tmp/sharex-lite-smoke --no-clipboard
./build/sharex-lite history --limit 5
```

## Parallel Development on One Checkout

Blood stores compiled verdicts in `.blood/store` by default. When running multiple builders or checks simultaneously on the same checkout, pass an isolated `--db` directory per process:

```sh
blood --db /tmp/blood-sxl-worker-a test pkg/settings pkg/storage
blood --db /tmp/blood-sxl-worker-b test pkg/capture pkg/ui_shell
```

## Coding & Commit Standards

- Follow Blood `0.0.25` idioms: explicit `pub`/`priv`, no trailing semicolons, `//` comments only, and minimal package `caps`.
- Commit messages follow Conventional Commits 1.0.0 (`<type>(<scope>): <description>`, <= 72 chars, no trailing period).
- Keep `CHANGELOG.md` updated under `## Unreleased` with plain user-friendly entries and no `{#v...}` anchors.
- Never commit personal data, local `.db` files, or cloud credentials.
