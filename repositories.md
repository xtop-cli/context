# Repository inventory

Current inventory of the `xtop-cli` organization plus the `xtop-layers` organization. Every
repository is licensed under GPL-3.0-or-later. The component repositories
(`plugins`, `widgets`, `layouts`, `extensions`, `effects`, `xtop-layers`)
carry a license note: Xscriptor-authored material is GPL, while user
contributions remain under the license chosen by their authors. Third-party
addons/layers authored outside these repos are independent works speaking the
documented protocols and may choose any license. Snapshot
date: 2026-12-30; local kernel tree is `0.1.3` (published latest `0.1.2`).

## Summary

| Repository | Kind | Role | Workspace members | Docs entry |
|---|---|---|---|---|
| `api` | Rust workspace | protocol APIs + legacy author SDKs | 6 crates | `api/README.md` |
| `xtop` | Rust package (lib + bin) | kernel core, CLI and TUI | 1 library + 1 binary | `xtop/README.md` |
| `xtop-layers` | multi-repo workspace | layer catalog and one repo per layer | `catalog`, `dev`, `net`, `wasm` | `xtop-layers/*/README.md` |
| `widgets` | Rust workspace | widget renderer packs | aggregator + 11 widget crates + core + blocks | `widgets/README.md` |
| `layouts` | Rust single crate | layout model and shipped layouts | 1 crate | `layouts/README.md` |
| `themes` | asset repo | 12 JSONC themes + `catalog.json` for downloadable themes/layouts | data only | `themes/README.md` |
| `plugins` | Rust workspace | plugins and runtime widget hosts | 6 crates | `plugins/README.md` |
| `extensions` | Rust workspace | server-style extensions | 1 crate | `extensions/README.md` |
| `effects` | Rust workspace | frame effects | 1 crate | `effects/README.md` |
| `web` | Next.js app | site and documentation mirror | not applicable | `web/README.md` |

## api

- URL: `https://github.com/xtop-cli/api`
- Role: author-facing shared contracts.
- Members:
  - `crates/addon-api` -> `xtop-addon-api` `0.0.1` (protocol-only; linked by kernel)
  - `crates/layer-api` -> `xtop-layer-api` `0.0.1` (protocol-only; depends on addon-api; linked by kernel)
  - legacy `crates/{plugin,widget,effect,extension}-api` -> `xtop-*-api` `0.1.1`
- Dependencies: `serde 1`, `serde_json 1`; legacy crates also use `ratatui 0.30.2`.
- Local CI: `./scripts/ci.sh` with stages `fmt`, `clippy`, `check`, `test`.
- Publication: legacy `0.1.1` crates are on crates.io; `xtop-addon-api`
  and `xtop-layer-api` `0.0.1` were published on crates.io on 2026-12-30
  (addon-api then layer-api). The kernel links both new crates and no legacy
  crate.
- Key docs: `docs/architecture.md`, `docs/addon-contract.md`,
  `docs/layer-contract.md`, `docs/data-model.md`, legacy contract guides,
  `docs/changes.md`.

## xtop

- URL: `https://github.com/xtop-cli/xtop`
- Role: kernel application; `core` (providers, state, config, theme, layout,
  `pack` native render interface, `plugins/runtime` host interface, addons,
  `layers` runtime/installer/catalog, assets), `cli` commands and `tui`
  frontend (packs, layer scene renderer, platform terminals).
- Package: `xtop-cli` version `0.1.3` locally (latest published `0.1.2`),
  binary `xtop`.
- Runtime dependencies: `crossterm 0.29`, `ratatui 0.30.2`,
  `sinf 0.1.3` (features `serde`), `anyhow 1`, `serde 1`, `serde_json 1`,
  `sha2 0.10`, `xtop-addon-api 0.0.1` and `xtop-layer-api 0.0.1` from
  crates.io, `libc 0.2` (unix), `windows-sys 0.61` (windows). No
  `sysinfo`, no `wasmi`.
- Internal interfaces: `core/plugins/runtime` (plugin host) and `core/pack`
  (native pack render). No copies of public protocols.
- Default features: `default = []`; base build ships native pack (`base` +
  nine historical widgets), embedded `Base` layout and `x` theme, built-in
  `system` layer, addon host, provider bridge and layer runtime; no widget
  pack crate linked.
- Addons: plugins/effects/extensions run as `process_json_v1` processes or
  `wasm_v1` guests via the `wasm` provider; widgets are `wasm_v1` guests.
  Layouts/themes are catalog assets (catalog in `xtop-cli/themes`). Typed
  groups
  `xtop plugin|effect|widget|extension install|list|remove` manage one kind;
  install accepts positional path/URL, `--source`, or `--binary --manifest`.
  No command edits kernel source or `Cargo.toml`; no `xtop mcp` command.
- Layers: `xtop layer install|list|use|remove|info|run|config` plus direct
  `xtop <layer> ...`; native or wasm-via-provider runtime; scene + `Draw`;
  built-in `system`; catalog in `xtop-layers/catalog`.
- WASM: the optional `wasm` provider layer (repo `xtop-layers/wasm`) owns
  wasmi and executes guests; without it guests fail/skip with
  `xtop layer install wasm`.
- Publication: legacy api contracts `0.1.1` and new APIs `0.0.1` published;
  kernel `0.1.3` and layers `0.0.1` unpublished.
- Local CI: `./scripts/ci.sh` with stages `fmt`, `clippy`, `check`, `test`,
  `no-default`. `Cargo.lock` is committed and clippy/check/test/no-default
  run with `--locked`; CI uses an ubuntu/macos/windows matrix.
- Structural audit: `./scripts/audit.sh`.
- Automation: `.github/workflows/roadmap-sync.yml` syncs `ROADMAP.md` with
  GitHub issues; `.github/workflows/release.yml` builds multi-platform
  binaries and publishes a GitHub Release on `v*` tags.
- Packaging: `install.sh`, `install.ps1`, `uninstall.sh`, `uninstall.ps1`,
  `PKGBUILD` (AUR `xtop-git`).
- Key docs: `docs/features.md`, `docs/usage.md`, `docs/configuration.md`,
  `docs/customization.md`, `docs/design.md`, `docs/plugin.md`,
  `docs/multi-repo.md`, `docs/colors.md`, `docs/installation.md`,
  `ROADMAP.md`, `CHANGELOG.md`.

## xtop-layers

- URL: `https://github.com/xtop-layers` (owner Xscriptor <x@xscriptor.com>)
- Local workspace: `/home/x/github/xtop-cli/xtop-layers/{catalog,dev,net,wasm}/`;
  each subfolder is uploaded later as its own repository (no monorepo).
- Members/subfolders:
  - `catalog`: central routing `index.json` (dev, net, wasm), README and
    `scripts/validate.py`.
  - `net`: `xtop-layer-net` (0.0.1) continuous network monitor; config sizes,
    actions, Draw sparklines, quick commands.
  - `dev`: `xtop-layer-dev` (0.0.1) developer tool monitor; CPU/memory chart,
    details, actions, quick commands.
  - `wasm`: `xtop-layer-wasm` (0.0.1) native runtime provider (`provides:
    ["wasm"]`, `guest_runtime`), wasmi engine, guest cache, widget wire +
    generic request ABI.
- Layer contract: `api/crates/layer-api` (`xtop-layer-api 0.0.1`).
- Local CI per repo: `scripts/ci.sh` (fmt, clippy, test).
- Key docs: each repo `README.md`, `docs/`, `xtop-layer.json`, `index.json`.

## widgets

- URL: `https://github.com/xtop-cli/widgets`
- Role: renderer packs against `xtop-widget-api`.
- Members:
  - `xtop-widget-core` (shared engine, chart, options, formatting, painter,
    `testkit` feature)
  - `xtop-widget-header`, `xtop-widget-cpu`, `xtop-widget-memory`,
    `xtop-widget-storage`, `xtop-widget-network`, `xtop-widget-processes`,
    `xtop-widget-disk_io`, `xtop-widget-battery`, `xtop-widget-gpu`,
    `xtop-widget-summary`, `xtop-widget-sensors`
  - `xtop-widgets` (workspace root aggregator pack)
  - `xtop-widget-blocks` (alternative ASCII pack)
- Names registered by the `xtop-widgets` source pack: `header`, `cpu`,
  `memory`, `storage`, `network`, `processes`, `disk_io`, `battery`, `gpu`,
  `summary`, `sensors`. The kernel links none of them; they come from runtime
  addons or plugins.
- Community packs: `custom/`.
- Local CI: `./scripts/ci.sh`.
- Key docs: `docs/authoring.md`, `docs/widgets.md`.

## layouts

- URL: `https://github.com/xtop-cli/layouts`
- Role: layout JSONC assets, layout modes and the legacy layout crate; the
  kernel keeps its own model and loader in `core/layout`.
- Package: `xtop-layout` version `0.1.1`; legacy, not public API, not
  published and not linked by the kernel.
- Dependencies: `serde`, `serde_json`; no ratatui and no api dependency.
- Shipped layouts:
  - `layouts/default/` with ten JSONC layout files: seven mode layouts plus
    three `detail_*` presets. Only the native `Base` layout is embedded in
    the kernel; the rest are catalog assets.
  - `layouts/custom/` with community layouts.
- Local CI: `./scripts/ci.sh`.
- Key docs: `docs/layout-schema.md`, `docs/authoring.md`,
  `docs/decisions.md`.

## themes

- URL: `https://github.com/xtop-cli/themes` (created and uploaded 2026-12-30).
- Role: official themes for xtop plus the asset catalog (`catalog.json`) for
  downloadable themes and layouts. Local folder `themes/` is at workspace root
  alongside the other repos.
- Contents: `themes/*.jsonc` (12 files: `x` + 11 downloadable themes),
  `catalog.json`, `scripts/validate.py`, `scripts/ci.sh`, `LICENSE`,
  `README.md`, `CHANGELOG.md`.
- Licensing: Xscriptor-authored themes for xtop (and catalog/scripts/docs) are
  GPL-3.0-or-later; user-contributed themes remain under their author's
  chosen license; third-party themes may use any license.
- Catalog: theme URLs point to `xtop-cli/themes/main/themes/`; layout entries
  still point to `xtop-cli/layouts` and the kernel base layout. Kernel default
  URL is `https://raw.githubusercontent.com/xtop-cli/themes/main/catalog.json`.
- Local CI: `./scripts/ci.sh` (Python catalog + SHA-256 validation).
- The kernel keeps only the embedded `x` base seed at
  `xtop/assets/themes/x.jsonc`; keep it identical to `themes/themes/x.jsonc`.

## plugins

- URL: `https://github.com/xtop-cli/plugins`
- Role: plugin implementations and runtime widget hosts. The workspace
  crates are author-facing or standalone; the standard kernel links none of
  them. `plugins/xtop-plugin-wasm` is the former source of the legacy
  `xtop-wasm-host` helper, now absorbed by the `xtop-layers/wasm` provider
  layer; the kernel does not spawn it.
- Members:
  - `xtop-plugin-samurai` (native plugin, 12 actions, 10 heuristic rules;
    compile-time legacy crate)
  - `xtop-plugin-wasm` (legacy `xtop-wasm-host` source for standalone tests)
  - `xtop-plugin-external` (helper-process host; not linked by the kernel)
  - `xtop-wasm-contract` (manifest, state and draw-list contract)
  - `xtop-widget-replay` (host-side draw-list replay)
  - `xtop-wasm-guest` (Rust guest SDK with `export_widget!`)
- Examples: `examples/wasm/` (Rust and C guests) and `examples/external/`
  (Lua, Python, Node).
- Local CI: `./scripts/ci.sh` with default stages `fmt`, `clippy`, `check`,
  `test`, and optional stages `wasm`, `external`.
- Key docs: `docs/architecture.md`, `docs/rules.md`,
  `docs/decisions.md` (ADR-001), `docs/wasm-widgets.md`,
  `docs/external-widgets.md`, `CHANGELOG.md`.

## extensions

- URL: `https://github.com/xtop-cli/extensions`
- Role: extension implementations; the kernel hosts runtime
  `process_json_v1` extension addons that execute process actions.
  Server-style hosting (including MCP) is not part of the kernel.
- Members: `xtop-extension-mcp` (standalone legacy MCP server over JSON-RPC
  2.0 stdio; not hosted by the kernel).
- Compile-time dependency on `xtop-plugin-samurai` for the plugin id and
  action constants; the kernel does not link this crate. The kernel runtime
  extension path is the `process_json_v1` action addon.
- Local CI: `./scripts/ci.sh`.
- Key docs: `docs/architecture.md`, `docs/mcp-protocol.md`,
  `extensions/xtop-extension-mcp/README.md`.

## effects

- URL: `https://github.com/xtop-cli/effects`
- Role: frame effects over the rendered ratatui buffer. The kernel links no
  effect crate; it runs installed `process_json_v1` effect addons.
- Members: `xtop-effect-fade` (manifest id `fade`, 500 ms fade-in;
  standalone reference, not published).
- Local CI: `./scripts/ci.sh`.
- Key docs: `docs/effects.md`, `docs/write-effect.md`.

## web

- URL: `https://github.com/xtop-cli/web`
- Role: landing page and documentation site.
- Stack: Next.js 15 App Router, React 19, TypeScript 5.8, `marked`.
- Output: static export (`output: "export"`).
- Languages: Spanish at the root and under `/docs/es/`; English under
  `/en/` and `/docs/en/`.
- Docs source: `docs/` is an English mirror synced from the sibling
  repositories; `i18n/es/docs/` is the Spanish translation.
- Automation: `.github/workflows/deploy.yml` builds and deploys to GitHub
  Pages.
- Key docs: `README.md`, `lib/repos.ts`, `lib/docs.ts`, `lib/i18n.ts`,
  `scripts/sync-docs.sh`, `scripts/build-search-index.mjs`.

## Local checkout and synchronization

```
mkdir -p ~/repos/xtop-cli
cd ~/repos/xtop-cli
for repo in api effects extensions layouts plugins web widgets xtop; do
  [ -d "$repo" ] || git clone "https://github.com/xtop-cli/$repo.git" "$repo"
done
```

Update every checkout:

```
for repo in api effects extensions layouts plugins web widgets xtop; do
  git -C ~/repos/xtop-cli/$repo fetch --all --prune
  git -C ~/repos/xtop-cli/$repo pull --ff-only
done
```

This context repository is a separate repository and is not part of the
loop above.
