# Czkawka

Cargo workspace (edition 2024) of a file cleaner with many scanning tools: duplicates, similar images/videos/music, empty files and folders, broken files, bad names/extensions, big files, EXIF remover, video optimizer, disk usage. Everything (code, comments, docs, commits) is in **English**.

## Fork Notice & Extra Features

This repository (`bigsam69/czkawka-mayhem`) is a personal fork of [qarmin/czkawka](https://github.com/qarmin/czkawka), **not** the official upstream project (see also `README.md`).

On Windows, `AGENTS.md` is a git symlink stub pointing to `CLAUDE.md` - always edit `CLAUDE.md`, never the `AGENTS.md` stub.

**Standing rule:** Whenever a new fork-only feature or behavior change is added to this repository, update the list below in the same change.

**Builds:** Windows Krokiet builds are handled by GitHub Actions (`.github/workflows/krokiet-windows-only.yml`) on every push to `my-feature` - no local Rust/`just` toolchain is needed, just commit (`[AI] ...`) and push this branch to build and publish `krokiet-windows-<version>.exe`.

Extra features in this fork (beyond upstream `qarmin/czkawka`):
- **Windows-only Krokiet CI & Releases** (`.github/workflows/krokiet-windows-only.yml`, `d7b9cb21`, `3462c110`): builds and publishes versioned `krokiet-windows-<version>.exe` releases on GitHub Actions.
- **Personal fork notice in README** (`README.md`, `6ec99c9c`): marks the repository as a personal fork with links to Releases.
- **Enabled checkbox for included folders** (`e5efb2b3`): adds a per-path `"Use"` checkbox with dimmed text when disabled; disabled paths are excluded from scans and persisted as `included_paths_disabled: Vec<PathBuf>` in Krokiet settings.
- **Faster Similar Videos visual scan** (`czkawka_core/src/tools/similar_videos/core.rs`): reuses `similario_core`'s `VideoSignature.metadata` in `read_video_properties` to skip the redundant second `ffprobe` per uncached video, and preserves hash/cancellation errors instead of overwriting them.
- **14-day video thumbnail and cache cleanup** (`krokiet/src/clear_outdated_video_thumbnails.rs`, `krokiet/src/main.rs`, `czkawka_core/src/common/cache/`): deletes unused video thumbnails and cache files older than 14 days at startup (and during manual Clean Outdated Cache), raises the default automatic cache-cleaning interval from 7 to 14 days, and notes both policies in the Krokiet Settings and Clean Cache UI.

| Crate | Role |
|-------|------|
| `czkawka_core` | scanning engine shared by all frontends, no UI |
| `czkawka_cli` | command-line frontend |
| `krokiet` | primary desktop GUI (Slint) |
| `cedinia` | Android / mobile GUI (Slint) |
| `czkawka_gui` | old GTK4 GUI, maintenance mode only |
| `misc/` | Python helper scripts (translations, checks), managed with `uv` |

Each crate has its own `CLAUDE.md` (short) and `docs/ARCHITECTURE.md` (details).

## Non-negotiable goals

1. **Performance first**: rayon parallelism, efficient algorithms, no needless allocations or copies in hot paths.
2. **Minimal non-Rust dependencies**: prefer pure-Rust crates; a native library only behind an optional Cargo feature so the default build stays pure Rust.

## Git rules

- Every commit created by an AI starts its title with `[AI] ` (e.g. `[AI] Fix crash when scanning empty directories`). Every MR/PR opened by an AI has `[AI] ` at the start of both title and description.
- Start a branch from the latest `origin/master` (`git fetch origin`, `git switch -c <name> origin/master`). Never stack it on another unmerged PR/MR branch; if a change depends on one, say so and ask.
- Never edit `CHANGELOG.md` automatically; the author maintains it by hand.

## Quality gate

After any coding task run `just fix` and resolve everything it reports; it must pass before an MR. It replaces fancy dashes with `-`, formats and type-checks the Python in `misc/`, runs `misc/run_checks.sh` (unused slint imports, translations, callbacks, settings properties), formats Rust (`cargo +nightly fmt`, `cargo fmt`) and runs `cargo clippy --fix --all-features --all-targets`. Output on stderr or a non-zero exit means the code is not ready. `just clip` additionally checks the `--no-default-features --features winit_software` build.

Code style (formatting, lints, error handling, performance hints): `docs/CODE_STYLE.md`. Clippy is `pedantic` + `nursery`; suppress locally only with `#[expect(lint, reason = "...")]`.

## i18n

Fluent `.ftl` files, English is the source. Edit only `i18n/en/*.ftl` (`krokiet.ftl`, `cedinia.ftl`, `czkawka_core.ftl`); other languages are managed in Crowdin and overwritten on `just unpack_translations`. Macros: `flk!` (krokiet), `flc!` (cedinia and core).

## Slint conventions

Enums instead of strings for fixed UI states; application state in `global` blocks accessed via `app.global::<Name>()`; off-screen `Text` elements to measure translated label widths (see `LeftSidePanel`).

## Useful commands

`just run krokiet`, `just runr krokiet` (fast_release), `just fix`, `just e2e`, `just screens` (dark and light screenshots to `tmp/screens`), `just translate`, `just android` / `just androidr`. Build profiles: `release`, `fast_release` (quick iteration), `rdebug` (profiling), `fastest` (benchmarks), `fastci`.

## Docs

- `README.md` what the project is, installation, links.
- `CHANGELOG.md` release notes (hand maintained).
- `instructions/` published user manuals (`INSTRUCTION*.md`, `FAQ.md`, `TRANSLATIONS.md`); update when behaviour changes.
- `docs/ARCHITECTURE.md` workspace split and data flow; read before changing the structure.
- `docs/CODE_STYLE.md` Rust style, lints, error handling, auto-vectorization and performance hints; read before writing code.
- `docs/DECISIONS.md` design decisions, non-goals, open questions; read before changing the design.
- `docs/TODO.md` what is missing or to verify; update in the same commit as the work.
- `<crate>/docs/ARCHITECTURE.md` per-crate details, linked from each crate's `CLAUDE.md`.
- `misc/` helper scripts (`ruff`, `pyrefly`, config in `misc/pyproject.toml`).
