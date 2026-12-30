# Plugins, widgets, effects and extensions

The kernel ships no ecosystem implementation. Optional behavior is installed
as runtime addons under `~/.config/xtop/<kind>/<id>/` and loaded at
startup, independently of Cargo features.

| Kind | Runtime | Entry |
|---|---|---|
| `plugin` | `process_json_v1` process or `wasm_v1` guest via provider | `tick`, `execute`, `shutdown` |
| `effect` | `process_json_v1` process or `wasm_v1` guest via provider | `frame` with an `EffectPatch` |
| `widget` | sandboxed `wasm_v1` module via provider | draw list through the `xtop-addon-api::widget` wire |
| `extension` | `process_json_v1` process or `wasm_v1` guest via provider | `execute` actions |

`layout` and `theme` are data assets, not executable addons.

## Plugin architecture

| Component | Location | Purpose |
|---|---|---|
| host interfaces | `src/core/plugins/runtime` | trait, manifest, context, capabilities (internal); shared model in `xtop-addon-api::model` |
| `PluginManager` | `src/core/plugins/manager.rs` | registration, tick and key dispatch, execution, shutdown |
| `HostState` impl | `src/core/state/host.rs` | live-state view plugins may touch |
| `CompositeProvider` | `src/core/providers/composite.rs` | merge plugin data providers with the kernel provider |

Plugins never depend on kernel types. They see state only through
`PluginContext`, which wraps `HostState`.

- `register` reads the manifest id, creates the plugin data directory,
  builds a context with the declared capabilities and calls `on_enable`.
- `tick_all` calls `on_tick` on each plugin and logs errors per plugin.
- `handle_key` dispatches a key and returns true if a plugin consumed it.
- `collect_data_providers` only includes plugins with `ReadSystemInfo`.
- `collect_widgets` only includes plugins with `RenderWidgets`.
- `execute` finds an enabled plugin by id and calls its action API.
- `set_enabled` toggles a plugin, calls `on_enable`/`on_disable` and refreshes
  providers/widgets; disabled ids persist in `config.json`.
- `disable_all` calls `on_disable` at shutdown.

A failing addon is logged and never crashes the kernel.

## Addon actions

The optional `actions` array in `manifest.json` is read by
`core/addons/metadata.rs` without changing the internal addon contract:

```json
{
  "id": "demo",
  "actions": [
    "ping",
    {"name": "summary", "description": "Show summary", "params": "{}"}
  ]
}
```

- `xtop addon inspect <id>` shows manifest, paths and actions.
- `xtop addon actions [id]` lists declared actions.
- `xtop addon run <id> <action> [params]` executes one (alias: `execute`).
- Widget addons default to `status`, `render` and `reload`.

The TUI command bar (`/`, `ctrl+p` or a click) exposes the same actions:
**Addons** opens plugin/extension actions, applies effects and previews
widgets; **Effects** switches live; **Widgets** previews fullscreen; the
custom-action row accepts any action and params. Palette state and click
geometry live in `core/state/palette.rs`; rendering stays in
`tui/overlay/palette/`.

## Extensions

Extensions are runtime process addons: the kernel hosts no server. The
`xtop addon run`/TUI path sends one `execute` request and prints the result.
Server-style hosting is not part of the kernel.

## Capabilities

- `ReadSystemInfo`: snapshot, system info, top processes.
- `KillProcesses`: process termination.
- `ModifyConfig`: theme, layout, thresholds, interval.
- `RenderWidgets`: custom widget registration.
- `Custom(String)`: escape hatch with no built-in enforcement.

Denied capabilities produce `PluginError::Recoverable` naming the missing
capability.

## Kernel wiring

`default = []`; there are no optional features. The base build includes the
native pack, one embedded layout/theme, internal layout loader, built-in
`system` layer and the generic runtime-provider bridge. The kernel links
`xtop-addon-api` and `xtop-layer-api` (`0.0.1`) and no `wasmi`. `wasm_v1`
guests are routed to an installed provider layer (`provides: ["wasm"]`,
e.g. `xtop layer install wasm`); without it they are skipped/fail with the
install hint and startup continues.

The typed groups `xtop plugin|effect|widget|extension install|list|remove`
install runtime addons under the config root. `install` accepts a positional
path/git URL, `--source`, or `--binary --manifest`; it validates the manifest
kind before building or staging and never edits the kernel source or
`Cargo.toml`. The generic `xtop addon install --source` / `--binary` form
remains.

## Security notes

- Capability checks are mandatory; do not bypass `PluginContext`.
- Process addons run as the current user; the kernel does not sandbox them.
- WASM guests are constrained inside the `wasm` provider layer by wasmi
  fuel, memory and import limits; the kernel does not link wasmi, and the
  provider runs with the user's privileges.
- Process termination is limited to processes owned by the current user.

## Layers

Layers are separate from addons (see `xtop-layers/`): the built-in `system`
layer renders the native pack and JSONC layouts; installed native or
wasm-via-provider layers are persistent processes speaking
`describe`/`render`/`command`/`shutdown` from `xtop-layer-api`. A layer can
declare commands and flags (`xtop net ...`, `xtop dev ...`), actions and
shortcut keys, a config schema stored at
`<config>/layers/<name>/config.json`, and declared host state
(`selection`, `search`, `sort`, `focus`, `fullscreen`). It returns a
declarative scene (`Split`, `Panel`, `Text`, `Gauge`, `Bar`, `Sparkline`,
`Chart`, `Table`, `ProcessTable`, `Widget`) plus a controlled versioned
`Draw` escape; the host applies theme, clipping, caps, focus, help and
last-good-frame fallback. Installation is catalog/local/git/prebuilt via
`xtop layer install`; the CLI never recompiles xtop.
