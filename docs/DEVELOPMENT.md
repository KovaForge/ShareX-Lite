# Development Guide

## Prerequisites

- **Blood `0.0.25`** (`blood --version`). Install from [ShareX/blood](https://github.com/ShareX/blood) or [anomalyco/blood](https://github.com/anomalyco/blood/releases).
- **Clang 16+** (`clang --version`, `clang-19` on Ubuntu 24.04 CI).
- **Linux desktop build headers:** `pkg-config`, `libwayland-dev`, `libxkbcommon-dev`, `libx11-dev`, `libxcb1-dev`, `libxcb-randr0-dev`, `libdbus-1-dev`, `libharfbuzz-dev`, `libfreetype-dev`, `libfontconfig1-dev`.
- **Linux GUI renderer (`wgpu-native` `v29.0.1.1`):** Required so `sharex-lite ui` opens a native Wayland/X11 window instead of compiling the headless stub. Blood `0.0.25` refuses non-system `-I` header prefixes outside the package root for the external `ui` package, so install `wgpu-native` headers and shared library into `/usr/local`:

```sh
tmp=$(mktemp -d)
curl -fsSL "https://github.com/gfx-rs/wgpu-native/releases/download/v29.0.1.1/wgpu-linux-x86_64-release.zip" -o "$tmp/wgpu.zip"
unzip -q "$tmp/wgpu.zip" -d "$tmp"
sudo mkdir -p /usr/local/include/webgpu /usr/local/lib
sudo cp "$tmp/include/webgpu/"* /usr/local/include/webgpu/
sudo cp "$tmp/lib/libwgpu_native.so" /usr/local/lib/libwgpu_native.so
sudo ldconfig
rm -rf "$tmp"
```

- **Optional Linux runtime tools:** `grim` (Wayland capture), `wl-copy` (Wayland clipboard), `xclip` / `import` (X11), `ffmpeg` / `wf-recorder` (recording).
- **Windows runtime tool:** `ffmpeg` on `PATH` (recording).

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

# Build the single sharex-lite executable with Linux wgpu-native v29 enabled
cat > /tmp/sharex-lite-wgpu-cc <<'EOF'
#!/bin/sh
exec clang -DUI_LINUX_HAS_WGPU=1 -I/usr/local/include -L/usr/local/lib -Wl,-rpath,'$ORIGIN' -Wl,-rpath,/usr/local/lib "$@"
EOF
chmod +x /tmp/sharex-lite-wgpu-cc
mkdir -p build
BLOOD_CC=/tmp/sharex-lite-wgpu-cc blood build sharex_lite.main -o build/sharex-lite

# Verify the binary links libwgpu_native.so (not the headless stub)
ldd ./build/sharex-lite | grep libwgpu_native.so

# Smoke-test the built binary
./build/sharex-lite --version
./build/sharex-lite status
./build/sharex-lite capture --demo --output /tmp/sharex-lite-smoke --no-clipboard
./build/sharex-lite history --limit 5
```

For packaged Linux builds, copy `/usr/local/lib/libwgpu_native.so` alongside `sharex-lite` so `$ORIGIN` rpath resolves it without requiring system installation.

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
