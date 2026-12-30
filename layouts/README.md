# layouts - data-driven arrangement

The `layouts` repository provides `xtop-layout`, a legacy crate with the
layout model, JSONC loader, layout modes and shipped layouts, plus the JSONC
assets. The kernel does not link it: the layout model, loader and modes live
in `core/layout`, only the native `Base` layout is embedded, and the shipped
layouts are catalog assets.

The crate deliberately has no UI dependency and no `xtop-*` contract
dependency. It is pure data, serde parsing and small mode rules. It is not
public API and is not published.

## Workspace

```
layouts/
  Cargo.toml
  src/
    lib.rs        public exports
    model.rs      LayoutDef, LayoutNode, LayoutArea, constraints
    loader.rs     JSONC stripping, parsing, merging, base layout
    mode.rs       LayoutMode and size-based degradation
  layouts/
    default/      10 JSONC layout files (the kernel embeds only Base)
    custom/       community layouts
  docs/
```

## Shipped defaults

Seven mode-bound layouts:

- `dashboard`
- `vertical`
- `horizontal`
- `cpu_focus`
- `memory_focus`
- `network_focus`
- `process_focus`

Three detail presets:

- `detail_dashboard`
- `detail_network`
- `detail_processes`

The `xtop-layout` crate embeds only `Dashboard`; the kernel embeds only
`Base`. The mode layouts and the three presets are catalog assets addressed
by name.

## Personalization model

1. The kernel writes its embedded `Base` layout as `layouts/base.jsonc` on
   first run.
2. Every other shipped layout is installed from the `xtop-cli/themes`
   `catalog.json` with `xtop layout download <name>` (or
   `xtop config download --all`).
3. A user file whose `name` matches an installed layout replaces it in
   place.
4. A file with a new name is appended as an additional layout.
5. Community layouts live under `layouts/custom/`; they are catalog assets
   installed with `xtop layout download <name>` or copied manually.
6. `process_tree` (`Process Tree`) is an opt-in custom layout: it enables
   the processes widget's `tree` option and is not part of the default set.

## Documents

- `schema.md` - the complete JSONC schema and tiling rules.
- `authoring.md` - writing, validating, activating and sharing layouts.
- `defaults.md` - structure of the shipped layout files and the base/ catalog split.
- `operations.md` - local CI, adding a default, review checklist.

## Local CI

```
cd ~/repos/xtop-cli/layouts
./scripts/ci.sh
```

No GitHub workflows.
