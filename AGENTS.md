# AGENTS.md

## Overview

`KovaForge/ShareX-Lite` is a stripped-down, single-app rewrite of ShareX-Lite in [Blood](https://github.com/ShareX/blood), forked directly from `ShareX/ShareX-Canary`.

## Start Every Session

Check `git status -sb`, `git branch -vv`, and `git remote -v`. Pull the default branch (`develop`) with fast-forward only (`git pull --no-rebase --ff-only origin develop`) before branching or editing. Never auto-stash, reset, or force-push.

## Hard Scope & Hygiene Rules

- **Single-app Blood architecture:** Build one unified desktop binary (`app`, compiled as `sharex-lite`) backed by focused library packages under `pkg/*`. Do not expand into a multi-binary suite.
- **Kept features only:**
  - Region capture with in-region annotations
  - Scrolling capture
  - Video recording (GIF and MP4)
  - Save to specified folder and copy to clipboard
  - Amazon S3 upload
  - Unified main window with capture history, English-only UI, and minimal default hotkeys (region, scrolling, record)
  - Cross-platform targets: Linux (Wayland/X11), Windows, macOS
- **English-only:** Keep all user-visible text in plain English. Do not add multi-language translation catalogs.
- **Zero PII:** Never hardcode personal names, home paths, domains, bucket names, or credentials in source, docs, or tests.
- **No em dashes in prose or docs:** Use commas, colons, parentheses, or hyphens instead.

## Blood Workflow

- Toolchain: Blood `0.0.25` (`blood --version`).
- Fast inner loop: `blood test <pkg>` (or `blood --db <isolated-dir> test <pkg>` when running parallel builders on the same checkout).
- Finish gate before committing: `blood check`, `blood lint`, `blood test`, and `blood build sharex_lite.main -o build/sharex-lite`.
- Follow `blood guide style` and `blood guide naming`: explicit `pub`/`priv`, no trailing semicolons, `//` comments only, minimal capability sets (`caps`) per package.

## Git & Attribution

- Commit messages follow Conventional Commits 1.0.0 (`<type>(<scope>): <description>`, imperative, <= 72 chars, no trailing period).
- Put issue references in footers (`Fixes: #123`, `Refs: #123`). Never add `Co-Authored-By` trailers or AI mentions.
- Update `CHANGELOG.md` under `## Unreleased` (plain user-friendly bullets, no `{#v...}` anchor markers) for user-visible changes.
- In `KovaForge/*` repos, use per-agent `git-<name>` wrappers so `Author` is always `McoreD <McoreD@users.noreply.github.com>` and `Committer` is the agent. Never force-push.
