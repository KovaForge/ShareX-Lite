# ShareX-Lite

A stripped-down, single-app screen capture and recording tool rewritten in [Blood](https://github.com/ShareX/blood), forked directly from `ShareX/ShareX-Canary`.

## Scope

ShareX-Lite removes the bulk of full ShareX and focuses on one fast daily workflow:

- **Region capture** with in-region annotations
- **Scrolling capture**
- **Video recording** (GIF and MP4)
- **Save to folder** and **copy to clipboard**
- **Amazon S3 upload**
- **Unified main window** with capture history, English-only UI, and 3 minimal default hotkeys (region, scrolling, record)

Target platforms: Linux (Wayland/X11), Windows, and macOS.

## Current Status

ShareX-Lite is in **Stage 1** (Blood workspace scaffold, core libraries, CLI vertical slice, and unified main window skeleton). See [docs/STATUS.md](docs/STATUS.md) for what is implemented today versus planned for Stages 2 and 3.

## Quickstart

Requires Blood `0.0.25` and Clang 16+. On Linux, desktop UI builds also use standard Wayland/X11/FreeType/HarfBuzz/Fontconfig/D-Bus development headers.

```sh
blood pkg fetch
blood check
blood lint
blood test
mkdir -p build && blood build sharex_lite.main -o build/sharex-lite
./build/sharex-lite --version
./build/sharex-lite capture --demo --output /tmp/sharex-lite-demo --no-clipboard
```

## Documentation

- [docs/SCOPE.md](docs/SCOPE.md): Included features, stripped Canary inventory, and non-goals
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): Single-app Blood workspace layout and package boundaries
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md): Toolchain setup, build/test commands, and contribution rules
- [docs/PLATFORMS.md](docs/PLATFORMS.md): Linux, Windows, and macOS backend matrix
- [docs/STATUS.md](docs/STATUS.md): Honest Stage 1, 2, and 3 progress tracker
- [docs/DESIGN.md](docs/DESIGN.md): Rewrite plan and staged milestones

## License

GPL-3.0-or-later. See [LICENSE.txt](LICENSE.txt).
