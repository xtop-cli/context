# api — architecture

The `api` repository hosts two protocol-only crates linked by the xtop kernel
and four legacy author SDKs.

## Workspace

```
api/
  crates/
    addon-api/       xtop-addon-api  0.0.1  protocol only
    layer-api/       xtop-layer-api  0.0.1  protocol only (depends on addon-api)
    plugin-api/      xtop-plugin-api 0.1.1  legacy
    widget-api/      xtop-widget-api 0.1.1  legacy
    effect-api/      xtop-effect-api 0.1.1  legacy
    extension-api/   xtop-extension-api 0.1.1 legacy
  scripts/ci.sh
  docs/
```

## Ownership

- `xtop-addon-api`: shared serde/default model (`SystemSnapshot`, processes,
  details including network packet/error/link fields), `AddonManifest`,
  `AddonKind`, `AddonProtocol`, `ProcessRequest`/`ProcessResponse`,
  `EffectFrame`/`EffectCell`/`EffectColor`/`EffectPatch`, widget wire
  (`State`, `Snapshot`, `Manifest`, `DrawList`, `Op`, `Request`, `Response`).
  No native traits (`Plugin`, `WidgetState`, `Effect`, `Extension` are not
  part of public API).
- `xtop-layer-api`: `LayerManifest` (`xtop-layer.json`), operations
  (`describe`, `render`, `command`, `shutdown`), typed request/response
  (snapshot/state/size/config/theme), scene tree (`Split`, `Panel`, `Text`,
  `Gauge`, `Bar`, `Sparkline`, `Chart`, `Table`, `ProcessTable`, `Widget`)
  plus controlled `Draw` escape reusing widget-wire ops, actions/config/state
  schemas, `LayerTheme`, and generic runtime-provider bridge
  (`ProviderRequest`/`ProviderResponse`, `GuestRuntime`, `GuestDescriptor`,
  operations `detect`/`describe`/`execute`/install-related). Adds optional
  `LayerState` updates to responses.
- Legacy `0.1.1` crates stay frozen for external authors; not kernel
  dependencies.

## Dependency graph

```
xtop-addon-api -> serde, serde_json
xtop-layer-api -> serde, serde_json, xtop-addon-api (path in workspace)
xtop-plugin-api -> ratatui, serde
xtop-widget-api -> ratatui, serde, xtop-plugin-api
xtop-effect-api -> ratatui
xtop-extension-api -> nothing
```

## Consumption

| Consumer | Contract edges |
|---|---|
| `xtop` kernel | links `xtop-addon-api` and `xtop-layer-api`; no legacy crate; no `wasmi` |
| `xtop-layers/{net,dev,wasm}` | links `xtop-addon-api`/`xtop-layer-api` locally via path deps |
| legacy consumers | `0.1.1` crates unchanged |

## Publication state

- Legacy `0.1.1` crates were published previously.
- `xtop-addon-api 0.0.1` and `xtop-layer-api 0.0.1` were published on
  crates.io on 2026-12-30 (addon-api then layer-api). Next when requested:
  `xtop-cli 0.1.3`.
- Kernel publication: `xtop-cli 0.1.2` published; local `0.1.3` unpublished.

## Local CI

`./scripts/ci.sh` runs fmt, clippy `-D warnings`, check and test for the
workspace.
