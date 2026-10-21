# herdr fork (`custom/bottom-tabs`)

Personal fork of https://github.com/ogulcancelik/herdr. The branch name is historical: the bottom tab bar
that started this fork is upstream now (`[ui] tab_bar_position = "top"|"bottom"`, rendered in
`src/client/shell/config.rs`). The fork no longer carries any tab-bar code.

## What the fork adds

1. **Chartreuse theme.** `Palette::hermes_agent()` in `src/app/state.rs`, registered as `hermes-agent` in
   `src/config/theme.rs` with the aliases `chartreuse`, `hermes`, and `hermes-green`. The fork default theme is
   `chartreuse` (`theme_runtime_config` in `src/app/mod.rs`).
2. **Pane equalize.** The `layout.equalize` API method (`src/app/api/layouts.rs`, `Layout::equalize` in
   `src/layout.rs`) and the `equalize_panes` keybind (default `prefix+=`). The client shell maps the key to the
   method in `src/client/shell/actions.rs`. A default split (no `--ratio`) also equalizes the tab
   (`src/workspace/tab.rs`).
3. **Sticky Claude launch flags on resume.** The Claude hook records allowlisted launch flags per session in
   `$XDG_STATE_HOME/herdr/agent-launch-flags.json`. `agent_resume::plan` re-applies them after a second filter.
   Permission flags are never sticky.

## Version numbers the fork owns

- `PROTOCOL_VERSION` is upstream + 1 (`src/protocol/wire.rs`), because the fork adds a wire method.
- `CLAUDE_INTEGRATION_VERSION` is upstream + 1 (`src/integration/mod.rs` and the hook header), because the fork
  hook records launch flags.

On each upstream merge, re-derive both from upstream's value. Then update the snapshot tests that pin them:
`tests/support/mod.rs` (`CURRENT_PROTOCOL`), `tests/api_ping.rs` and `tests/cli/sessions.rs` (protocol), `src/integration/tests.rs`,
`src/api/schema/operations.rs`, `src/server/client_commands.rs` (fork digest for
`layout.equalize`), and `docs/next/api/herdr-api.schema.json`
(`HERDR_UPDATE_API_SCHEMA=1 cargo test --release --bin herdr api::schema::tests::generated_protocol_schema_artifact_is_current -- --exact`).

## Sync, build, install

Run `~/.local/bin/herdr-fork-sync.sh`. It merges `origin/master`, builds, tests, and installs to
`~/.local/bin/herdr`. It needs Zig 0.16.0 (`vendor/libghostty-vt/build.zig.zon`, `.minimum_zig_version`) in
`~/.local/opt/zig-x86_64-linux-0.16.0`. It builds into `~/.cache/herdr-fork-target`, off the dusk disk.

Full background: `/home/pc/docs/herdr-custom-fork-build.md`.
