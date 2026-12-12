# widgets - renderer packs

The `widgets` repository contains widget packs. A widget is a pure renderer
that draws inside a rectangle using only the read-only `WidgetState`
contract from `xtop-widget-api`.

The kernel links no pack: it ships only the native `base` renderer and loads
runtime widget addons, resolving names at render time. A pack can replace a
name in a host that links it, without a layout change.

## Workspace

```
widgets/
  Cargo.toml                workspace root and xtop-widgets aggregator
  xtop-widget-core/         shared engine: chart, options, formatting,
                            palette roles, frames, Painter, testkit
  xtop-widget-header/       one crate per widget
  xtop-widget-cpu/
  xtop-widget-memory/
  xtop-widget-storage/
  xtop-widget-network/
  xtop-widget-processes/
  xtop-widget-disk_io/
  xtop-widget-battery/
  xtop-widget-gpu/
  xtop-widget-summary/
  xtop-widget-sensors/
  xtop-widget-blocks/       alternative ASCII pack
  src/                      aggregator registry (xtop-widgets)
  custom/                   community packs
  docs/                     authoring guide and widget reference
```

## Registered names

Base pack:

`header`, `cpu`, `memory`, `storage`, `network`, `processes`, `disk_io`,
`battery`, `gpu`, `summary`, `sensors`.

Blocks pack:

`cpu`, `memory`, `processes`, `network`, `storage`, `disk_io`, `summary`,
`sensors`.

Names the blocks pack does not register can fall back to the base pack in a
host that links both; the kernel links neither.

## Pack selection

```json
{
  "style": {
    "pack": "blocks",
    "widgets": { "cpu": { "pack": "default" } }
  }
}
```

- global `style.pack` applies to names without an override;
- per-widget `style.widgets.<name>.pack` wins;
- the base build resolves only the native `base` renderer, and runtime widget
  addons are referenced by their manifest name;
- plugin and runtime widgets keep precedence over the internal pack table.

There is no `widget-blocks` kernel feature and no compile-time pack wiring.
The blocks pack is a source pack that can be built into a host or packaged as
a runtime addon.

## Documents

- `architecture.md` - crate model, shared engine, registry, resolution.
- `widget-reference.md` - every widget, its options and rendering rules.
- `authoring.md` - creating, registering and testing a widget crate.
- `operations.md` - local CI and installation flow.

## Local CI

```
cd ~/repos/xtop-cli/widgets
./scripts/ci.sh
```

No GitHub workflows.
