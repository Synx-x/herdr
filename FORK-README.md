# herdr fork: bottom tab bar (`custom/bottom-tabs`)

Moves the workspace tab bar to the bottom of the screen. Adds `[ui] tab_bar_position = "top"|"bottom"` (default `top`, identical to upstream).

Base: upstream tag `v0.7.1` (https://github.com/ogulcancelik/herdr). Branch `custom/bottom-tabs`.

## Why a fork (not a plugin)

herdr's plugin system (`herdr-plugin.toml`: panes / actions / event-hooks / link-handlers) cannot touch core chrome layout. Tab bar position is computed in `compute_view_internal` (`src/ui.rs`, the `split_tab_and_terminal` call site). Only a source change moves it. Verified: no tab-position key in `herdr --default-config`; plugin manifest handling is `src/plugin_command.rs` / `src/plugin_paths.rs`.

## Merge-safe design

All *behavior* lives in two new, upstream-nonexistent items that cannot merge-conflict:
- `TabBarPosition` enum — new block in `src/config/model.rs` (after `ToastHerdrPosition`)
- `split_tab_and_terminal()` — new fn in `src/ui.rs` (before `compute_view_internal`) holding the layout flip

The rest is 8 one-line mechanical adds, each mirroring the existing `pane_borders` field flow:
- `src/config/model.rs`: `UiConfig` field + `Default` impl
- `src/config.rs`: `pub use` re-export list (+1 token)
- `src/app/state.rs`: `AppState` field (`pub tab_bar_position`) + `Default`
- `src/app/mod.rs`: `App::new` copy (`config.ui.tab_bar_position`) + `apply_live_config` reload copy
- `src/main.rs`: `DEFAULT_CONFIG` template comment

If upstream touches an adjacent line, resolution is "keep both", never a logic merge.

Rebase onto a new release:
```
git fetch --tags origin
git rebase v0.7.X
```

## Build

System zig must be **0.15.2**: vendored libghostty-vt pins it at `vendor/libghostty-vt/build.zig.zon:6` (`.minimum_zig_version = "0.15.2"`), and zig 0.16 breaks the build (std `Dir` API arg-count change, observed at `build.zig:27:62`). The nix package also pins `zig_0_15` (`nix/package.nix:8,88`). Use a local zig without touching the system:
```
ZIG=/path/to/zig-0.15.2/zig cargo build --release --locked
```
`build.rs` honors the `ZIG` env var (`src/build.rs:60`: `env::var("ZIG").unwrap_or_else(|_| "zig".into())`). Official zig 0.15.2 tarball: https://ziglang.org/download/0.15.2/zig-x86_64-linux-0.15.2.tar.xz

## Activate

`~/.config/herdr/config.toml`:
```toml
[ui]
tab_bar_position = "bottom"
```

## Roll out to a RUNNING server without killing panes

herdr has live handoff: a new local binary takes over the running server's sessions, transferring pane PTY file descriptors so child processes never restart. Subcommand (verified via `herdr server live-handoff --help`):
```
herdr server live-handoff [--import-exe <path>] [--expected-protocol <n>] [--expected-version <version>]
```

Procedure:
```
# 1. place the built binary over the installed one (atomic rename, same as `herdr update` does at src/update.rs:622)
install -m755 target/release/herdr ~/.local/bin/herdr

# 2. hand the live server off to it (panes survive via SCM_RIGHTS fd passing)
herdr server live-handoff --import-exe ~/.local/bin/herdr

# 3. apply the new config live
herdr server reload-config
```

Same version (0.7.1) and protocol, so the optional `--expected-version` / `--expected-protocol` gates are not needed: they reject only when supplied and mismatched (`src/server/handoff.rs:40-41` are `Option`, checked with `is_some_and` at lines 238-254). A plain `herdr server stop` / restart kills panes (`src/update.rs:1015`: "Stopping exits pane processes."); `live-handoff` does not.

## Revert

```
install -m755 /path/to/upstream-herdr ~/.local/bin/herdr
herdr server live-handoff --import-exe ~/.local/bin/herdr
```
Or set `tab_bar_position = "top"` (or remove it) and `herdr server reload-config` — no rebuild needed to return to the top bar (reload wiring at `src/app/mod.rs` `apply_live_config`).
