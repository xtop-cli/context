# Current state

## Current state (2026-12-30, workspace `/home/x/github/xtop-cli`)

- The kernel is `xtop-cli 0.1.3` locally on `release/v0.1.2` lineage; it is
  **not published**. The latest published kernel remains `xtop-cli 0.1.2`
  (crates.io, 2026-12-11), which predates the protocol APIs, layers, wasm
  provider and 100-line gate.
- The kernel links the two protocol-only API crates `xtop-addon-api` and
  `xtop-layer-api` (`0.0.1`, now consumed from crates.io; `Cargo.lock` uses
  the registry source/checksums) and no `wasmi`; metrics come from `sinf 0.1.3`. Internal interfaces live in
  `core/plugins/runtime` (plugin host) and `core/pack` (native pack render);
  there are no copies of the public protocol types (`core/plugin_contract`,
  `core/render` and `core/addons/contract` are gone).
- The four older author crates remain frozen at `0.1.1` (legacy SDKs);
  `xtop-addon-api` and `xtop-layer-api` are `0.0.1` and published on
  crates.io (2026-12-30, addon-api then layer-api). The legacy crates are
  not linked by the kernel.
- Base build remains `default = []` with no optional features: native pack
  (`base` + nine historical widgets), embedded `Base` layout, embedded `x`
  theme, built-in `system` layer, process addon host, generic runtime-provider
  bridge and layer runtime/renderer. No WASM engine is embedded.
- The 100-line source gate (`scripts/structure.sh`) checks every hand-written
  Rust source/test under `src/` and `tests/`, plus scripts/installers
  (`scripts/**/*.sh|ps1`, `install*.sh|ps1`, `uninstall*.sh|ps1`). The
  allowlist `scripts/structure-allowlist.txt` is empty and can only shrink;
  stale entries fail. Installers bootstrap helper modules for both local and
  piped (`curl | bash`, `irm | iex`) execution.
- Layers are implemented: `core/layers` (manifest/discovery/config/native
  JSON-line runtime/provider bridge/installer/catalog), `tui/layers`
  (declarative scene renderer + controlled `Draw`, theme/state/actions,
  last-good-frame behavior), CLI `xtop layer install|list|use|remove|info|run|config`
  and direct `xtop <layer> ...` dispatch, English `--help` at every level.
  The built-in `system` layer keeps the native pack and JSONC layouts.
- `xtop-layers/` workspace exists with `catalog/`, `net/`, `dev/` and
  `wasm/` subfolders (each to be uploaded as its own repo under
  `github.com/xtop-layers`, owner Xscriptor <x@xscriptor.com>):
  - `net`: continuous network monitor (overview with Draw sparklines,
    interfaces with packets/errors/link details, network processes, routes,
    DNS/links; responsive compact layout; config sizes; actions; quick
    commands `summary|interfaces|processes|routes|dns`).
  - `dev`: developer tool monitor (filtered tool processes, overview Draw
    sparklines, table, CPU/memory chart, selected-process details; actions;
    quick commands `summary|processes|tools`).
  - `wasm`: native provider layer (`provides: ["wasm"]`, `guest_runtime`)
    owning wasmi, caching guests per kind+path, widget wire mapping and the
    generic `request` ABI for other guest kinds; absorbs `xtop-wasm-host`.
  - `catalog`: ordered routes for dev/net/wasm + validation script.
  - Layer repos initialize at `0.0.1`, source-only: no precompiled binaries
    or prebuilt index entries are published yet. `xtop layer install <name>`
    clones/builds with `cargo build --release`; `--binary <url>
    --manifest <path|url> --sha256 <hex>` is the opt-in prebuilt path.
    Note: local layer Cargo manifests still carry path dependencies to
    `../../api/crates/*`; `xtop-addon-api`/`xtop-layer-api` `0.0.1` are now
    published, so remove the `path =` fields (use crates.io `0.0.1`) before
    uploading layers for standalone `xtop layer install <name>` builds.
- Kernel WASM routing: `wasm_v1` widgets/plugins/effects/extensions and
  `runtime: wasm` layers go through the generic provider bridge; without a
  provider they are skipped/fail with
  `no runtime provider for 'wasm'; install one with 'xtop layer install wasm'`.
- `api` workspace now has six members: two new protocol crates (`0.0.1`) and
  four legacy `0.1.1` crates. `api/scripts/ci.sh`, `xtop/scripts/ci.sh`,
  and each `xtop-layers/*` crate CI are green. Kernel integration tests
  cover layer lifecycle/help/commands/config/catalog/binary/wasm-provider
  routing; layer repos have their own unit tests (9 net, 8 dev, 5 wasm).
- Smoke-tested with a temporary copy of `~/.config/xtop` (never modified):
  installed net/dev/wasm from local includes, verified list/info/help,
  net/dev quick commands, layer config/use preserving other config keys,
  and the real wasm provider executing the widget fixture.
- Performance pass 2 (same machine, release): `status --json` ~263 ms wall /
  ~53 ms CPU / ~7.8 MB RSS (was 321/138/8; original 720/440/92); `processes`
  ~263 ms; top-section `status memory` ~2 ms, `host` ~5 ms, `disks` ~6 ms,
  `routes`/`gpu` ~3 ms (`cpu`/`network`/`disk-io` keep the ~230 ms sinf
  warm-up); `hardware` ~22 ms, `connections` ~10 ms, `info` ~2 ms; `watch`
  tick ~20–25 ms CPU. Details in `ROADMAP.local.md` §11 and reproducible via
  `xtop/scripts/bench.sh`. Static process fields and extended process
  details are cached per PID/start_time (2 s details TTL), tasks refresh
  every 5 s and `cpu_details` every 2 s. GPU details without Vulkan still
  require a `sinf` change or a separate probe (pending upstream).
- Licensing clarification (2026-12-30): official repos under `xtop-cli` and
  `xtop-layers` are GPL-3.0-or-later (Xscriptor material; contributions keep
  the author's chosen license); third-party addons (plugins, widgets,
  effects, extensions, themes, layouts) and layers are independent works
  speaking the documented JSON protocols and may choose their own license.
- Asset extraction (2026-12-30): `catalog.json` and the 12 theme JSONC files
  moved from the kernel repo into the standalone `themes/` repo (created and
  uploaded as `github.com/xtop-cli/themes` on 2026-12-30). Kernel default catalog URL is
  `https://raw.githubusercontent.com/xtop-cli/themes/main/catalog.json`; the
  kernel keeps only the embedded `x` seed at `xtop/assets/themes/x.jsonc`.
  Xscriptor-authored themes for xtop are GPL-3.0-or-later; other authors'
  themes keep their own licenses.
- Addon repos (`plugins`, `effects`, `extensions`, `widgets`, `layouts`) pass
  their local CI; their only shipped runtime-facing pieces are legacy SDKs or
  the wasm guest contract/examples (wire-compatible with
  `xtop-addon-api::widget`), plus `xtop-layers/{net,dev,wasm}` installable
  layers/provider. Docs were updated to the provider-layer model; no runtime
  addon code changes were required.

## Current default feature set

```
default = []
```

No optional features are defined. The base build contains the native pack,
one embedded layout (`Base`), theme (`x`), internal layout loader, addon
host, provider bridge and layer runtime.

## Current data and platform coverage

| Signal | Linux | macOS | Windows | Fallback |
|---|---|---|---|---|
| CPU usage and frequency | yes | yes | yes | yes |
| Per-core temperature | coretemp when sensor mapping is unambiguous | no per-core source; aggregate only | no per-core source; aggregate via thermal zones | none |
| Memory and swap | yes | yes | yes | yes |
| Disks and mount options | yes | yes | yes | partial |
| Network interfaces, IPs, packets/errors/link | yes | yes | yes | partial |
| Process fields | yes | yes | yes | partial |
| Batteries | sysfs | pmset | GetSystemPowerStatus (aggregate) | empty |
| GPU | nvidia-smi plus sysfs for AMD/Intel | nvidia-smi only | nvidia-smi only | empty |
| Package power | Intel RAPL | none | none | none |

## Historical snapshot (2026-11-21, release 0.1.1)

This section records what was implemented at that date, what was
deliberately deferred and which gaps were known. Treat it as a status
report, not as a specification, and verify against the repositories before
acting on it.

## Versions

- Release `0.1.1` ships `xtop`, `xtop-layout` and the widget workspace at
  `0.1.1`. The contract and remaining ecosystem crates stay at `0.1.0`.
- Kernel commit at snapshot: `328d411` on `main` (release 0.1.1 merged).
- AUR package `xtop-git` at snapshot: `r35.cb17bb7-1`.
- No upstream repository has a release or tag at the snapshot except the
  local AUR packaging repository, which has its own history. The kernel
  release workflow exists, but no `v*` tag has been pushed yet.
- Website package `xtop-web` is private version `0.1.0`.

## Implemented

### Contracts (`api`)

- Four crates: plugin, widget, extension and effect APIs.
- Shared data model with 22-field `ProcessInfo`, snapshot lifecycle and the
  `AlertThresholds` serde contract.
- Capability-gated plugin context with `Result` reads.
- Canonical glyph helpers shared by all widget packs.
- Docker model surface removed.

### Kernel (`xtop`)

- Single package with one library and one binary, organized into `core`
  (config, providers, state, theme, plugins, shared bootstrap), `cli` and
  `tui`; platform TUI backends live under `tui/unix` and `tui/windows`.
- CPU, memory, swap, storage, disk I/O, network, process, battery and GPU
  monitoring with platform probes on Linux, macOS and Windows and honest
  empty states elsewhere.
- Twelve themes in format v2 with WCAG contrast normalization. Only the
  base `x` theme is embedded; the other eleven are catalog assets.
- Seven layout modes plus three Detail presets, user and community layouts.
- Widget packs with per-widget and per-instance options.
- Command bar (`/`, `ctrl+p` or a click) with Addons, Effects, Widgets,
  Themes, Layouts, Plugins and Processes/filter pages. Addon actions are
  discoverable from manifest `actions` metadata, effects switch live,
  widgets preview fullscreen and plugin enable/disable is persisted. Also
  help overlay, process filtering, sorting with direction, process
  termination and fullscreen mode.
- Plugin system with capability enforcement and error isolation.
- Runtime plugin/effect/widget/extension addons; MCP is no longer part of
  the kernel.
- Layered CLI help (`xtop --help`, `xtop <group> --help`,
  `xtop <group> <command> --help`), headless monitoring (`status`,
  `processes`, `watch`), diagnostics (`info`, `doctor`), config management
  (`config get/set/list/reset`), theme/layout management, `--version`,
  shell completions, self-update (`xtop update` with medium detection),
  addon management (`xtop addon`, `--all`), `--change-theme`,
  `--gen-config` and live TUI following of persisted theme/layout changes.
- Processes widget has an opt-in `tree` option; the `Process Tree` layout
  ships as a downloadable custom layout, not a default.
- Local CI and structural audit scripts.
- Roadmap-to-issues synchronization workflow.
- Tag-triggered multi-platform release workflow: gate, six-target build
  matrix, archive validation, `SHA256SUMS`, cosign keyless signature,
  provenance attestations and GitHub Release publishing.
- Install and uninstall scripts for Linux and Windows.
- AUR `xtop-git` packaging.

### Ecosystem

- Samurai plugin with 12 JSON actions and 10 heuristic rules.
- Fade effect, deterministic and stateless.
- WASM runtime widget host with fuel, memory and import limits, hot reload
  and a draw-list contract.
- External helper-process host with line-delimited JSON and per-response
  timeouts.
- Base widget pack with 11 widgets and an alternative blocks pack.
- Only the primary Dashboard layout is embedded; other mode layouts and the
  dense Detail presets are catalog assets installed with
  `xtop layout download`.
- Web site with mirrored English docs, Spanish translations, search index
  and GitHub Pages deployment.

## Deferred or not implemented

Contract and distribution:

- The four `api` crates are not published on crates.io.
- Consumer git dependencies are floating, not pinned to tags or revisions.
- Repository tags and GitHub releases do not exist upstream yet.
- CI is local only outside the kernel. The kernel has the roadmap sync and
  the tag-triggered release workflow; the other Rust repositories have no
  GitHub workflows and no release automation.

Kernel and ecosystem:

- Native dynamic plugin discovery (ABI or directory-based loading of
  compiled plugins) is deferred.
- Hook-style extensions (pre/post render hooks, config transforms) are not
  designed or implemented. Only server-style extensions exist.
- Docker container metrics were removed from the data model and are not
  planned until a real consumer exists.
- Per-process detail panels, tree process view, follow mode and per-core
  temperature coverage beyond Linux are deferred with documented reasons.
- Transparent background and 16-color terminal downconversion are deferred.
- Mouse input is limited to wheel scrolling of the process list.
- `xtop-git` is the only official package in this organization's
  distribution scope at the snapshot; Homebrew and Winget formulas are not
  present in these eight repositories.

## Known gaps and risks

- Floating git dependencies mean a sibling change can reach consumers on
  the next fetch without a version bump or tag.
- `scripts/audit.sh` passes: the provider areas are 572 lines plus 2273
  lines under `platform/`, both below the 2400-line budgets. The audit now
  also enforces the `core`/`cli`/`tui` dependency direction; module
  dependency-cycle detection and unused-public-item detection remain
  unimplemented.
- The release workflow requires the `release` environment; any required
  reviewers must be configured in repository settings.
- The `web` docs mirror is a manual sync. A stale mirror is possible until
  `scripts/sync-docs.sh` is run and the site is rebuilt.
- Widget ids in layouts are not validated at parse time; `xtop layout
  check` validates structure only.
- External runtime widgets are not sandboxed beyond the process boundary.
- The Spanish documentation mirror can lag the English canonical docs.
- No automated cross-repository compatibility test runs in CI; the
  combined-compile check is a documented manual procedure.

## Maintenance note

When any item in this file changes, update it together with
`repositories.md` and the affected per-repository documents. Do not let the
snapshot silently drift.
