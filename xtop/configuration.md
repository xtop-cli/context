# Configuration

The kernel persists configuration on quit. The file is `config.json` in the
platform config directory, next to `themes/` and `layouts/`.

## Locations

| Platform | Config directory |
|---|---|
| Linux | `$XDG_CONFIG_HOME/xtop` or `~/.config/xtop` |
| macOS | `~/Library/Application Support/xtop` |
| Windows | `%APPDATA%\xtop` |

Files:

```
config.json
themes/*.jsonc
layouts/*.jsonc
plugin/<id>/           (process_json_v1 plugin addons)
effect/<id>/           (process_json_v1 effect addons)
widget/<id>/           (wasm_v1 widget addons)
extension/<id>/        (process actions)
layers/<name>/         (installed layers: xtop-layer.json, binary/, config.json)
wasm/*.wasm            (legacy bare WASM widgets)
```

## Schema

| Key | Type | Default | Meaning |
|---|---|---|---|
| `theme` | string | `"x"` | active theme name |
| `layout_mode` | string | `"Dashboard"` | requested mode; its layout is a catalog asset (only `Base` is embedded) |
| `layout_name` | string | `""` | active custom or preset layout name; takes precedence over `layout_mode` when it resolves |
| `update_interval_ms` | integer | `1000` | sampling interval, clamped to 100 through 3,600,000 |
| `history_points` | integer | `100` | retained chart points |
| `alerts` | object | 90/90/90 | alert thresholds |
| `keybindings` | object | see below | action to key list |
| `style` | object | classic | chart charset, borders, pack selection |
| `effect` | string or absent | absent | id of an installed effect addon; absent disables effects |
| `disabled_plugins` | array | `[]` | plugin ids disabled from the command bar; restored at startup |
| `layer` | string | `"system"` | active layer for interactive sessions; `system` uses the native pack and JSONC layouts, any installed layer name starts the TUI with that layer |

`layout_mode` values: `Dashboard`, `Vertical`, `Horizontal`, `CpuFocus`,
`MemoryFocus`, `NetworkFocus`, `ProcessFocus`.

Unknown keys and missing optional keys are ignored. A file that cannot be
parsed falls back to defaults. Existing configs that bind `/` to `search` are
migrated in memory to `command_palette` on load; the next save persists it.

## Example

```json
{
  "theme": "miami",
  "layout_mode": "Dashboard",
  "layout_name": "",
  "update_interval_ms": 1000,
  "history_points": 100,
  "alerts": {
    "cpu_high": 90.0,
    "mem_high": 90.0,
    "disk_high": 90.0
  },
  "keybindings": {
    "quit": ["q"],
    "help": ["?"],
    "next_theme": ["t"],
    "prev_theme": ["T"],
    "next_layout": ["l"],
    "toggle_fullscreen": ["f"],
    "cycle_fullscreen": ["F"],
    "search": ["ctrl+f"],
    "command_palette": ["ctrl+p", "ctrl+P", "/"],
    "cancel": ["escape"],
    "kill_process": ["k"],
    "process_up": ["up"],
    "process_down": ["down"],
    "cycle_sort": ["s"]
  },
  "style": {
    "charset": "braille",
    "borders": "native",
    "pack": null,
    "widgets": {}
  },
  "disabled_plugins": []
}
```

## Alerts

| Key | Default | Effect |
|---|---|---|
| `cpu_high` | 90.0 | CPU warning threshold |
| `mem_high` | 90.0 | memory warning threshold |
| `disk_high` | 90.0 | disk warning threshold |

Exceeding a threshold changes the widget color and adds a warning marker to
its title.

## Keybindings

Each action accepts a list of key strings; the first match wins.

Supported spellings:

- single characters: `"q"`, `"/"`, `"?"`;
- shifted characters: `"T"`, `"F"`;
- modified keys: `"ctrl+p"`, `"alt+x"`;
- named keys: `escape`, `enter`, `backspace`, `tab`, `up`, `down`, `left`,
  `right`, `delete`, `home`, `end`, `pageup`, `pagedown`.

Actions: `quit`, `help`, `next_theme`, `prev_theme`, `next_layout`,
`toggle_fullscreen`, `cycle_fullscreen`, `search`, `command_palette`,
`cancel`, `kill_process`, `process_up`, `process_down`, `cycle_sort`.
Defaults include `search = ["ctrl+f"]` and
`command_palette = ["ctrl+p", "ctrl+P", "/"]`.

`ctrl+p` and `/` also work as hardcoded fallbacks for the command bar, which
covers terminals that report the modifier with different casing.

## Style

Values come from the kernel-local render contract (the published
`xtop-widget-api` mirrors the same enums for widget authors).

- `charset`: `braille` (default), `dot`, `block`, `half_block`, `bar`.
- `borders`: `native` (default), `rounded`, `double`, `plain`, `ascii`.
  `plain` and `ascii` both draw the pure `+ - |` frame.
- `pack`: pack used for every widget without a per-widget override.
- `widgets`: per-widget overrides, each accepting `charset`, `borders` and
  `pack`.

Per-widget overrides beat global values. Layout-node `options` beat both for
the widget instance.

## Save behavior

On quit, the kernel reloads the existing file and overwrites only the fields
the runtime owns:

- `theme`;
- `layout_name` and `layout_mode`;
- `update_interval_ms`;
- `alerts`;
- `keybindings`.

User values such as `history_points` and `style` are preserved.

## Base assets and downloads

On startup, before the TUI or asset-dependent commands, the kernel creates
only the embedded base files:

- `themes/x.jsonc` from the embedded `x` theme;
- `layouts/base.jsonc` from the embedded `Base` layout.

`xtop --gen-config` additionally creates `config.json`. Files are written
only when missing; user edits are never overwritten.

Every other theme or layout is external. The official `catalog.json` (in
`xtop-cli/themes`) lists each asset's id, display name, category, version,
author, license, file, raw URL and SHA-256. Install assets with `xtop theme download`, `xtop layout
download` or `xtop config download`; metadata is recorded in `assets.json`.
`XTOP_CATALOG_URL` overrides the catalog source. `--force` replaces an
existing file; without it downloads skip existing files.

## Effect selection

`effect` is optional. A value such as `"my-effect"` selects the installed
effect addon whose manifest id matches; the TUI applies its `frame` patches
live. Any other value, or a missing key, disables effects. There is no
compile-time effect or `effects` feature; the former fade crate is not
linked by the kernel.
