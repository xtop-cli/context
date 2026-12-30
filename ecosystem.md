# Ecosystem architecture

The `xtop-cli` organization splits one application into a kernel, protocol
crates, layer repositories and a set of independently compilable legacy
repositories. Ownership and testability drive the split: the kernel links
exactly two protocol-only APIs, while layers, addons and providers are
runtime installables.

## Repository roles

```
+---------------------------------------------------------------+
|                            api                                |
|  xtop-addon-api (0.0.1)   xtop-layer-api (0.0.1)              |
|  legacy: plugin-api/widget-api/effect-api/extension-api 0.1.1 |
+----------------+---------------------+------------------------+
                 |                     |
           +-----v------+       +------v---------+
           |    xtop    |       |  xtop-layers   |
           |  kernel    |       | catalog, dev,  |
           | links both |       | net, wasm, ... |
           +------------+       +----------------+
                 ^
                 | docs mirror
           +-----+------+
           |    web     |
           +------------+

legacy ecosystem (not linked by the kernel):
widgets, layouts, plugins, extensions, effects
```

- `api` defines protocol crates plus frozen legacy SDKs; it never depends on
  the kernel. `xtop-addon-api` owns the shared serde model, addon manifests/
  kinds/protocols, process requests, effect frames and widget wire.
  `xtop-layer-api` (depends on `xtop-addon-api`) owns layer manifests,
  scenes/`Draw`, actions/config/state, requests/responses and the generic
  runtime-provider bridge.
- `xtop` links both APIs always, contains the internal host/render
  interfaces (`core/plugins/runtime`, `core/pack`), and never links `wasmi`.
  The optional `wasm` provider layer owns the engine.
- `xtop-layers` hosts the catalog and one repo per layer (`dev`, `net`,
  `wasm` provider). Local workspace:
  `/home/x/github/xtop-cli/xtop-layers/{catalog,dev,net,wasm}/`; each
  subfolder becomes its own repo under `https://github.com/xtop-layers`
  (owner Xscriptor <x@xscriptor.com>).
- Legacy repositories (`widgets`, `layouts`, `plugins`, `extensions`,
  `effects`) are not linked by the kernel. `plugins` keeps `xtop-wasm-guest`
  and `xtop-wasm-contract` for guest authors; `xtop-plugin-wasm`'s host
  logic is absorbed by the `wasm` provider layer.

## Contract graph

```
xtop-addon-api -> serde, serde_json
xtop-layer-api -> serde, serde_json, xtop-addon-api

legacy 0.1.1:
xtop-plugin-api -> ratatui, serde
xtop-widget-api -> ratatui, serde, xtop-plugin-api
xtop-effect-api -> ratatui
xtop-extension-api -> nothing
```

## Kernel consumption

| Consumer | Contract edges | Ecosystem edges |
|---|---|---|
| `xtop` | `xtop-addon-api`, `xtop-layer-api` (`0.0.1`, crates.io) | runtime provider layers (e.g. `wasm`), layers, addons |
| `xtop-layers/net`, `dev` | `xtop-addon-api`, `xtop-layer-api` | `sinf 0.1.3` |
| `xtop-layers/wasm` | `xtop-addon-api`, `xtop-layer-api` | `wasmi 2` |
| `widgets` | legacy `xtop-widget-api`/`xtop-plugin-api` `0.1.1` | none |
| `plugins` | legacy `0.1.1` crates; wasm guest crates use in-repo path deps | none |
| `extensions`, `effects` | legacy `0.1.1` crates | none |
| `layouts` | none | none |

## Integration modes

- **Addons**: runtime `process_json_v1` plugin/effect/extension addons or
  `wasm_v1` guests routed through a provider; widgets are `wasm_v1` guests.
- **Layers**: native persistent processes or `runtime: wasm` guests through a
  provider; declarative scene + controlled `Draw`; actions/config/state;
  commands (`xtop <layer> ...`) and English help at every level.
- **Providers**: installed layers declaring `provides`/`guest_runtime`;
  generic bridge (`detect`, `describe`, `execute`, install-related
  operations) over JSON lines. Missing provider yields
  `xtop layer install wasm`.
- **Built-in `system` layer**: native pack + JSONC layouts.
- **Legacy compile-time SDKs**: published `0.1.1`, not kernel dependencies.

## Data flow of one monitoring tick

1. The provider refreshes sinf and builds one `SystemSnapshot` (shared model
   from `xtop-addon-api`, including network packet/error/link fields).
2. `AppState` caches it and updates histories; plugins tick against the same
   sample.
3. The native TUI renders the active layout from the cached sample; when an
   external layer is active, `tui/layers` sends a `LayerRequest::render` with
   the cached snapshot/state/size/config/theme and renders the returned
   scene (or keeps the last good frame on timeout/error).
4. Layer actions/commands return `LayerResponse` with stdout/stderr/exit code,
   optional `LayerState` updates and optional scenes.
