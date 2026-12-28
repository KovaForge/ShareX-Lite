# Contributing to ShareX-Lite

ShareX-Lite is a stripped-down, single-app rewrite of ShareX in [Blood](https://github.com/ShareX/blood).

## Scope

Before opening a pull request, read [docs/SCOPE.md](../docs/SCOPE.md). Changes outside the narrow ShareX-Lite feature set (region capture with annotations, scrolling capture, GIF/MP4 recording, save to folder, clipboard copy, Amazon S3 upload, and the unified English-only main window) are out of scope.

## Workflow

1. Fork or branch from `develop`.
2. Install Blood `0.0.25` and Clang 16+ (see [docs/DEVELOPMENT.md](../docs/DEVELOPMENT.md)).
3. Run the verification gate before opening a PR:
   ```sh
   blood pkg fetch
   blood check
   blood lint
   blood test
   mkdir -p build && blood build sharex_lite.main -o build/sharex-lite
   ```
4. Follow Conventional Commits 1.0.0 (`<type>(<scope>): <description>`, imperative, <= 72 chars, no trailing period).
5. Keep pull requests focused on one logical change with matching tests and docs.
