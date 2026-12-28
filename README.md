# ShareX-Lite

A stripped-down, single-app screen capture and recording tool rewritten in [Blood](https://github.com/ShareX/blood), forked from `ShareX/ShareX-Canary`.

## Scope

ShareX-Lite keeps only the core daily workflow:

- **Region capture** with in-region annotations
- **Scrolling capture**
- **Video recording** (GIF and MP4)
- **Save to folder** and **copy to clipboard**
- **Amazon S3 upload**
- **Unified main window** with capture history, English-only UI, and 3 minimal default hotkeys (region, scrolling, record)

Target platforms: Linux (Wayland/X11), Windows, and macOS.

## Quickstart

Requires Blood `0.0.25` and Clang 16+.

```sh
blood pkg fetch
blood check
blood lint
blood test
blood build sharex_lite.main -o build/sharex-lite
./build/sharex-lite --help
```

## Architecture

See [docs/DESIGN.md](docs/DESIGN.md) for the Blood workspace layout, stripped Canary inventory, and staged milestones.

## License

GPL-3.0-or-later. See [LICENSE.txt](LICENSE.txt).
