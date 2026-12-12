# Repository inventory

Current inventory of the `xtop-cli` organization. Every repository is
licensed under GPL-3.0-or-later. The component repositories (`plugins`,
`widgets`, `layouts`, `extensions` and `effects`) carry a license note:
Xscriptor-authored material is GPL, while user contributions remain under
the license chosen by their authors. `main` is the default branch; the
kernel work described here lives on `release/v0.1.2` (package `0.1.2`).
Snapshot date: 2026-12-11.

## Summary

| Repository | Kind | Role | Workspace members | Docs entry |
|---|---|---|---|---|
| `api` | Rust workspace | author contracts | 4 crates | `api/README.md` |
| `xtop` | Rust package (lib + bin) | kernel core, CLI and TUI | 1 library + 1 binary | `xtop/README.md` |
| `widgets` | Rust workspace | widget renderer packs | aggregator + 11 widget crates + core + blocks | `widgets/README.md` |
| `layouts` | Rust single crate | layout model and shipped layouts | 1 crate | `layouts/README.md` |
| `plugins` | Rust workspace | plugins and runtime widget hosts | 6 crates | `plugins/README.md` |
| `extensions` | Rust workspace | server-style extensions | 1 crate | `extensions/README.md` |
| `effects` | Rust workspace | frame effects | 1 crate | `effects/README.md` |
| `web` | Next.js app | site and documentation mirror | not applicable | `web/README.md` |

## api

- URL: `https://github.com/xtop-cli/api`
- Role: author-facing shared contracts.
- Members:
  - `crates/plugin-api` -> `xtop-plugin-api`
  - `crates/widget-api` -> `xtop-widget-api`
  - `crates/effect-api` -> `xtop-effect-api`
  - `crates/extension-api` -> `xtop-extension-api`
- Dependencies: `ratatui 0.30.2`, `serde 1`, `serde_json 1`.
- Local CI: `./scripts/ci.sh` with stages `fmt`, `clippy`, `check`, `test`.
- Publication: the four `0.1.1` contracts are on crates.io. The kernel does
  not consume them; it keeps internal copies. There is no addon contract
  crate.
- Key docs: `docs/architecture.md`, `docs/data-model.md`,
  `docs/plugin-contract.md`, `docs/widget-contract.md`,
  `docs/extension-contract.md`, `docs/effect-contract.md`,
  `docs/changes.md`.

## xtop

- URL: `https://github.com/xtop-cli/xtop`
- Role: kernel application; `core` (providers, state, config, theme, plugins,
  internal layout, internal contracts and external WASM host client), `cli`
  commands and `tui` frontend with platform terminal backends.
- Package: `xtop-cli` version `0.1.2` on `release/v0.1.2`, binary `xtop`.
- Runtime dependencies: `crossterm 0.29`, `ratatui 0.30.2`,
  `sinf 0.1.1` (features `serde`), `anyhow 1`, `serde 1`, `serde_json 1`,
  `sha2 0.10`, `libc 0.2` (unix) and
  `windows-sys 0.61` (windows, `Win32_System_Power`). No `sysinfo`.
- Ecosystem dependencies: none. The kernel links no `xtop-*` crate and does
  not link `wasmi`; it keeps internal copies under
  `core/{plugin_contract,render,addons/contract}`. No `xtop-layout`,
  `xtop-plugin-wasm`, `xtop-widget-replay`, `xtop-wasm-contract`,
  `xtop-plugin-samurai`, `xtop-plugin-external`, `xtop-extension-*` or
  `xtop-effect-*` dependency, no `[patch]` section and no git dependencies.
- Default features: `default = []`; no optional features. The base build
  ships the native `base` renderer, one embedded layout (`Base`), the
  embedded `x` theme, the internal layout loader and the external
  `xtop-wasm-host` client; it links no widget pack.
- Addons: plugins/effects/extensions use `process_json_v1`; widgets use
  `wasm_v1` with the kernel-local wire contract (guests use
  `xtop-wasm-contract` from `plugins`); layouts/themes are data installed
  through the catalog. Typed groups
  `xtop plugin|effect|widget|extension install|list|remove` manage one
  runtime kind; `install` accepts a positional path/git URL, `--source`, or
  `--binary --manifest`. The generic `xtop addon` interface remains. There
  are no commands that edit the kernel source or `Cargo.toml`; there is no
  `xtop mcp` command. WASM widget modules are served by the external
  `xtop-wasm-host` binary, discovered through `XTOP_WASM_HOST`, next to
  `xtop`, or on `PATH`.
- Publication: the four api author contracts are published at `0.1.1`; the
  kernel is self-contained, has no `xtop-addon-api` dependency, and
  `xtop-cli 0.1.2` is published on crates.io.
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

## plugins

- URL: `https://github.com/xtop-cli/plugins`
- Role: plugin implementations and runtime widget hosts. The workspace
  crates are author-facing or standalone; the standard kernel links none of
  them. `plugins/xtop-plugin-wasm` is the source of the external
  `xtop-wasm-host` helper.
- Members:
  - `xtop-plugin-samurai` (native plugin, 12 actions, 10 heuristic rules;
    compile-time crate, installed through the runtime path)
  - `xtop-plugin-wasm` (builds the external `xtop-wasm-host` binary)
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
