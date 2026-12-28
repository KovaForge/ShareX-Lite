# AGENTS.md

## Overview

`KovaForge/ShareX-Lite` is a stripped-down, single-app rewrite of ShareX-Lite in [Blood](https://github.com/ShareX/blood), forked directly from `ShareX/ShareX-Canary` (default branch `develop`).

## Start Every Session

1. Read `~/.agents/skills/blood/SKILL.md` before writing or reviewing Blood code.
2. Check `git status -sb`, `git branch -vv`, and `git remote -v`.
3. Pull `develop` with fast-forward only (`git pull --no-rebase --ff-only origin develop`) before branching or editing. Never auto-stash, reset, or force-push.

## Narrow Product Scope

See [docs/SCOPE.md](docs/SCOPE.md). Keep only:
- Region capture with in-region annotations
- Scrolling capture
- Video recording (GIF and MP4)
- Save to specified folder and copy to clipboard
- Amazon S3 upload
- Unified main window with capture history, English-only UI, and 3 minimal default hotkeys (region, scrolling, record)
- Cross-platform targets: Linux (Wayland/X11), Windows, macOS

Do not reintroduce stripped Canary crates, extra editors (photo/video/audio), OCR/ONNX, background remover, non-S3 uploaders, or non-English localization catalogs.

## Blood Toolchain & Coding Rules

- **Toolchain:** Blood `0.0.25` (from `https://github.com/ShareX/blood` / `anomalyco/blood`) and Clang 16+.
- **Single-app architecture:** One executable (`app`, built as `sharex-lite`) backed by focused packages under `pkg/*` split by real capability or domain boundaries.
- **Inner loop:** `blood test <pkg>` (pass `--db <dir>` when running parallel builders on the same checkout so stores never contend).
- **Finish gate:** Run `blood check`, `blood lint`, `blood test`, and `blood build sharex_lite.main -o build/sharex-lite`, plus a real CLI smoke check.
- **Style:** Explicit `pub`/`priv`, no trailing semicolons, `//` comments only, minimal `caps` per package, clean Blood `0.0.25` idioms.

## Hygiene, Attribution & Commits

- **Zero PII:** Never hardcode personal names, home paths, personal domains, bucket names, or credentials in code, docs, or tests.
- **No em dashes:** Never use em dashes in prose, docs, or comments; use commas, colons, parentheses, or hyphens.
- **Conventional Commits 1.0.0:** `<type>(<scope>): <description>` (imperative, <= 72 chars, no trailing period). Put issue refs in footers (`Fixes: #123`). Never add `Co-Authored-By` trailers or AI mentions.
- **Changelog:** Update `CHANGELOG.md` under `## Unreleased` in plain user-friendly language with no `{#v...}` anchor markers.
- **Git identity (`KovaForge/*`):** Use per-agent `git-<agent>` wrappers so `Author` is always `McoreD <McoreD@users.noreply.github.com>` and `Committer` is the agent. Verify with `git log -1 --format='%an <%ae> | %cn <%ce>'` before pushing.
