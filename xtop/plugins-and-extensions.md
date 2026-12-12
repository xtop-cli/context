# Plugins, widgets, effects and extensions

The kernel ships no ecosystem implementation. Optional behavior is installed
as runtime addons under `~/.config/xtop/<kind>/<id>/` and loaded at
startup, independently of Cargo features.

| Kind | Runtime | Entry |
|---|---|---|
| `plugin` | `process_json_v1` helper process | `tick`, `execute`, `shutdown` |
| `effect` | `process_json_v1` helper process | `frame` with an `EffectPatch` |
| `widget` | sandboxed `wasm_v1` module | draw list through the external `xtop-wasm-host` helper |
| `extension` | `process_json_v1` helper process | `execute` actions |

`layout` and `theme` are data assets, not executable addons.

## Plugin architecture

| Component | Location | Purpose |
|---|---|---|
| contract types | `src/core/plugin_contract` | trait, manifest, context, capabilities, model (authors use the published `xtop-plugin-api`) |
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
native `base` renderer, one embedded layout/theme, the internal layout
loader and the external `xtop-wasm-host` client. The kernel links no
`xtop-*` crate and no `wasmi`. The helper is discovered through
`XTOP_WASM_HOST`, next to `xtop`, or on `PATH`; missing helpers skip WASM
widgets without failing startup.

The typed groups `xtop plugin|effect|widget|extension install|list|remove`
install runtime addons under the config root. `install` accepts a positional
path/git URL, `--source`, or `--binary --manifest`; it validates the manifest
kind before building or staging and never edits the kernel source or
`Cargo.toml`. The generic `xtop addon install --source` / `--binary` form
remains.

## Security notes

- Capability checks are mandatory; do not bypass `PluginContext`.
- Process addons run as the current user; the kernel does not sandbox them.
- WASM widgets are constrained inside the external `xtop-wasm-host` helper by
  wasmi fuel, memory and import limits; the kernel does not link wasmi, and
  the helper runs with the user's privileges.
- Process termination is limited to processes owned by the current user.
