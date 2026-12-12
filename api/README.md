# api - shared contracts

The `api` repository hosts the author-facing contract crates that the
sibling repositories build against. The `xtop` kernel is self-contained and
keeps internal copies instead of linking them. The repository never depends
on the kernel or on a sibling repository.

## Workspace

```
api/
  Cargo.toml
  crates/
    plugin-api/      -> xtop-plugin-api
    widget-api/      -> xtop-widget-api
    effect-api/      -> xtop-effect-api
    extension-api/   -> xtop-extension-api
  scripts/ci.sh
  docs/
```

Workspace facts:

- resolver 2;
- version `0.1.1`, edition 2021, license GPL-3.0-or-later, `rust-version = "1.87"`;
- shared dependencies: `ratatui 0.30.2`, `serde 1` with derive,
  `serde_json 1`;
- no `tokio`, `clap` or `chrono`.

## Crates

| Crate | Package | Owns |
|---|---|---|
| `plugin-api` | `xtop-plugin-api` | data model, plugin protocol, capabilities, host state, errors, data provider, `PluginWidget` |
| `widget-api` | `xtop-widget-api` | `WidgetState`, renderer registration, glyph enums and canonical glyph helpers |
| `effect-api` | `xtop-effect-api` | `Effect` and `EffectManifest` |
| `extension-api` | `xtop-extension-api` | `Extension`, `ExtensionHost`, `ExtensionContext`, manifests and errors |

## Dependency shape

```
xtop-plugin-api   -> ratatui, serde
xtop-widget-api   -> ratatui, serde, serde_json, xtop-plugin-api
xtop-effect-api   -> ratatui
xtop-extension-api -> no dependencies
```

The only internal edge is `widget-api -> plugin-api`, because `WidgetState`
uses data-model types in its signatures. The data model deliberately lives
in `plugin-api` rather than in a neutral crate. The runtime addon protocol
is not part of this workspace; the kernel owns it internally and widget
guests use `xtop-wasm-contract` from the `plugins` repository.

## Consumption

The four crates are published at `0.1.1`:

```toml
xtop-plugin-api = "0.1.1"
```

`xtop-cli 0.1.2` (branch `release/v0.1.2`) is published on crates.io;
no other package is asserted as published.

Consumers:

- `xtop` kernel: none; it keeps internal copies of the model, render
  contract and addon protocol and links no `xtop-*` crate;
- `widgets`: widget and plugin APIs `0.1.1`;
- `plugins`: plugin and widget APIs `0.1.1`;
- `extensions`: extension API `0.1.1`; the standalone MCP crate also links
  `xtop-plugin-samurai` for constants (legacy compile-time path, not used by
  the kernel);
- `effects`: effect API `0.1.1` (currently through a floating git dependency);
- `layouts`: no api dependency by design; `xtop-layout` is a legacy crate,
  not public API and not published.

Repository tags and consumer pinning remain the pending release follow-up.

## Documents

- `architecture.md` - crate graph, ownership, consumption, temporary path
  dependencies, hygiene, publish plan.
- `data-model.md` - every system model struct, provider population,
  snapshot lifecycle, `AlertThresholds`.
- `plugin-contract.md` - plugin protocol and authoring.
- `widget-contract.md` - renderer protocol, glyph helpers, pack rules.
- `extension-contract.md` - server-style extension protocol.
- `effect-contract.md` - frame effect protocol.
- `changes.md` - decision log and breaking changes.
- `operations.md` - local CI, gates, publication state and checklist.

## Local CI

```
cd ~/repos/xtop-cli/api
./scripts/ci.sh
./scripts/ci.sh fmt
./scripts/ci.sh clippy
./scripts/ci.sh check
./scripts/ci.sh test
```

There are no GitHub workflows in this repository.
