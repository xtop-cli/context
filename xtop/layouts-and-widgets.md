# Layouts and widgets in the kernel

The kernel owns the layout model and loader in `core/layout` and the native
`base` renderer in `tui/base/`. It does not link `xtop-layout`; widget names
come from runtime widget addons or plugins. Layout JSONC assets still ship
from the `layouts` repository.

## Layout modes

The mode names are:

1. `Dashboard`
2. `Vertical`
3. `Horizontal`
4. `CPU Focus`
5. `Memory Focus`
6. `Network Focus`
7. `Process Focus`

Only the native `Base` layout is embedded. The mode layouts and the three
Detail presets are catalog assets:

- `Detail Dashboard`
- `Detail Network`
- `Detail Processes`

Layouts are resolved by display name; there is no fixed seven-slot contract
for external layouts. Overrides replace an installed layout by name; new
layouts append.

## Layout directories

| Platform | Directory |
|---|---|
| Linux | `$XDG_CONFIG_HOME/xtop/layouts` or `~/.config/xtop/layouts` |
| macOS | `~/Library/Application Support/xtop/layouts` |
| Windows | `%APPDATA%\xtop\layouts` |

Both `.jsonc` and `.json` are accepted. The directory is read at startup; the
TUI also reloads it when a downloaded layout appears after startup.

## Layout model

A layout is a recursive tree:

```
LayoutDef { name, root }
  root: Area (split or widget)
    split: { direction, size, areas }
    widget: { widget, size, options }
```

Size constraints:

- fixed integer: rows or columns;
- percentage string: share of the enclosing split;
- `"*"` or omitted: fill the remainder.

Direction:

- `vertical`: children stack top to bottom;
- `horizontal`: children sit left to right.

Tiling rules:

- pure percentage stacks should sum to 100;
- fixed lengths must sit next to a fill, not next to a percentage;
- a fill can absorb the remainder next to percentages that sum below 100.

## Widget names

Only `base` is built into the kernel as a native renderer. The names
`header`, `cpu`, `memory`, `storage`, `network`, `processes`, `disk_io`,
`battery`, `gpu`, `summary` and `sensors` come from widget addons or plugins.

- Plugin and runtime widgets can register any name and take precedence over
  every pack.
- A missing widget name renders an empty area and warns once per name per
  process.

## Per-instance options

A widget leaf may carry an `options` object. The kernel stores it verbatim
and forwards it to the renderer through `WidgetState::widget_options` for
that render call.

Recognized keys by widget (see `widgets/widget-reference.md` for details):

- `cpu`: `chart`, `cores`, `show_freq`, `show_temp`.
- `processes`: `cpu`, `columns.memory`, `columns.user`, `columns.cmd`,
  `zebra`.
- `network`: `ifaces`.
- `storage`: `disks`.
- `memory`: `sections`.
- `disk_io`, `summary`, `sensors`, `header`, `battery`, `gpu`: glyph keys
  only.
- Every widget also accepts `charset` and `borders` as layout options, which
  beat the style configuration for that instance.

Unknown keys and malformed values are ignored.

## Widget packs and addons

The kernel ships no widget pack crate: `base` is a native renderer. The
internal pack table (`src/tui/layout/pack_table.rs`) contains only that
native entry; there are no compile-time widget-pack features or install
commands. The only addon path is a runtime widget addon installed with
`xtop widget install <path|git-url>` or
`--binary <url> --manifest <path|url>`.

- `style.pack` and `style.widgets.<name>.pack` select a pack name; the base
  build resolves only the native `base` renderer, and runtime widget addons
  are referenced by their manifest name.
- Plugin and runtime widgets precede every pack.
- Removed: the former `xtop widget install` flow that edited `Cargo.toml`
  and the pack table, and the `xtop-widgets`/`xtop-widget-blocks` kernel
  dependencies.

## Runtime widgets

Runtime widget addons are installed under `<config>/widget/<id>/` with a
`manifest.json` (`kind = widget`, `protocol = wasm_v1`) and a `.wasm`
entrypoint. The WASM sandbox lives in the external `xtop-wasm-host` binary
from `plugins/plugins/xtop-plugin-wasm`:

- build it with `cargo build --release -p xtop-plugin-wasm`;
- install `target/release/xtop-wasm-host` next to `xtop` or on `PATH`;
- `XTOP_WASM_HOST` overrides the path; discovery order is the environment
  variable, the directory of the running `xtop` binary, then `PATH`;
- when the helper is missing, WASM widgets are skipped with one warning and
  the base keeps running.

The helper uses wasmi with a 100 million fuel budget per call sequence, a
64 MiB memory cap and only the `host.log` import. It hot-reloads on file
mtime change, calls the guest once per tick and returns the cached draw list
to the kernel for replay. The kernel does not link wasmi.

Legacy bare `*.wasm` files in `<config>/wasm/` (or `XTOP_WASM_DIR`) are still
discovered as a fallback. The legacy external helper-process host
(`xtop-plugin-external`) remains an implementation in the plugins repository;
the current kernel runtime path is the external WASM host.

Widgets register through the plugin widget path, keep precedence over packs,
and are referenced in layouts by their manifest name.

## Fullscreen and minimal views

- `f` toggles fullscreen for the focused widget.
- `F` cycles through CPU, memory, storage, network, processes, disk I/O, GPU,
  battery, then exits.
- Fullscreen looks up the widget's layout options from the current layout by
  name; if absent, it uses defaults.
- Below 60 columns or 14 rows the kernel uses a minimal renderer with CPU,
  memory and processes.
- Below 40x8 the screen shows a terminal-too-small notice.

## Responsive thresholds

| Mode and size | Effective layout |
|---|---|
| any, width under 60 or height under 14 | minimal |
| Dashboard, width under 80 | Vertical |
| Dashboard, width 80-99 or height under 28 | Compact |
| Dashboard, width 100+ and height 28+ | Dashboard |
| other modes at 60x14 or larger | requested mode |

## Layout validation and installation

- `xtop layout check <file>` validates structure with the same parser used
  at runtime.
- `xtop layout download <name>` (or the `install` alias) fetches a layout
  from the official catalog, verifies its checksum and writes it into the
  user directory. `xtop config download --all` installs every catalog
  layout and theme.
- Unknown widget ids are not a parse error. They render an empty area and
  warn once per name.
