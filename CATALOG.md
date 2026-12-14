# Catalog rules

`data/history.json` lists every Rust framework the site knows about. `data/resets.toml` lists the releases that reset the counter. This file explains what goes in them, so additions stay consistent whether a person or the weekly review agent makes them.

## Kinds

`classification` must be one of the following:

| value | label | covers |
|---|---|---|
| `backend` | web backend | HTTP server frameworks (Actix Web, Axum, Rocket) |
| `frontend` | web frontend | browser UI frameworks (Yew, Leptos client side) |
| `full-stack` | full-stack web | server plus browser (Leptos, Dioxus, Laravel Rust) |
| `gui` | gui | native GUI toolkits and desktop/mobile app frameworks (egui, iced, Slint, Tauri) |
| `tui` | terminal ui | terminal UI frameworks (Ratatui, Cursive) |
| `game` | game engine | game engines and game frameworks (Bevy, Fyrox, Macroquad) |
| `embedded` | embedded | embedded application frameworks (RTIC, Embassy) |
| `cli` | cli | CLI application frameworks (Abscissa), not argument parsers |
| `ml` | machine learning | machine-learning frameworks (Burn, Candle) |
| `agent` | ai agent | AI/LLM agent frameworks (Rig) |
| `actor` | actor | actor frameworks (Actix, Kameo, Ractor) |
| `rpc` | rpc | RPC and microservice frameworks (tonic, tarpc) |

Adding a kind means adding a variant to `Classification` in `src/history.rs` and a row here.

## What counts

An entry must meet all three of these:

1. **It is a framework.** You build your application inside it, and it supplies the structure, runtime or main loop. Plain libraries don't count. Neither do bindings to a non-Rust framework, component kits or plugins for another framework, renderers, windowing, terminal backends, protocol implementations, code generators, template engines, HALs or argument parsers. A framework that sits on top of bindings still counts: Relm4 counts even though it builds on gtk4-rs.
2. **It is its own project.** A sub-crate or first-party component of a listed framework is not a new entry. A rename or continuation fork is the same entry, recorded with a lineage date. A new framework by the same people is a separate entry.
3. **It has a public footprint.** That means at least one of:
   - a listing on a curated index for its domain (areweguiyet.com, arewegameyet.rs, awesome-rust, awesome-embedded-rust, arewelearningyet.com, and the like)
   - 100+ GitHub stars
   - 10,000+ crates.io downloads
   - coverage in This Week in Rust, a talk or the tech press

   Weekend experiments with no footprint are turned down; for example, Rustlavel (11 stars) and Larust (74 stars) were rejected. Every week brings a stream of tiny crates calling themselves frameworks. Counting them would keep the counter near zero.

Candidates that were looked at and turned down go in `not_included`. That keeps discovery from bringing them back.

## Dates

`first_framework_registry_release` is the first substantive crates.io release of the framework's main crate, or of its core crate if that came out first.

- Skip name-reservation placeholders such as 0.0.0. Axum is dated by 0.1.0.
- Skip helper crates that went out minutes earlier (`-macros`, `-cli`, `-utils`). Rapina is dated by `rapina`, not `rapina-macros`.
- Skip an older, unrelated crate that later handed over its name.
- Pre-releases and yanked releases count. Mark them with `prerelease` and `yanked`.

`at` is the version's `created_at` with full precision, and `source` is `https://crates.io/api/v1/crates/<crate>/<version>`.

For a rename or continuation fork, also set `lineage_first_framework_registry_release` to the predecessor's first release. The counter uses the earlier date, so a rename never resets it. A notable project that never published to crates.io gets `git_release` instead (`at` date and `source` URL). Git-only entries appear in the history but never reset the counter.

## Counter resets

When a new entry's first release is later than the current counter event, add a `[[reset]]` to `data/resets.toml` with `event = "framework-registry-release"`. Then move `checked_through` to the date discovery was run through. Production builds only use `approval = "approved"` resets. The pull request review is the approval.

## Weekly review

1. Run `mise run discover`. It lists crates and repositories created since `checked_through`. A source marked `truncated` hit its page limit, so check that area by hand.
2. Triage the candidates using the rules above. Also check This Week in Rust issues and news since `checked_through` for launches the sources missed.
3. Add the qualifying entries and notable rejections. Add a reset if the counter moves. Move `checked_through`.
4. Run `cargo test`, `cargo clippy --all-targets -- -D warnings` and `cargo run -- build --production`, then open a pull request that names every addition and its evidence.
