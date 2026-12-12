# Current state

## Current state (2026-12-11, branch `release/v0.1.2`)

- The kernel is `xtop-cli 0.1.2` on `release/v0.1.2`, with local CI
  (`xtop/scripts/ci.sh`) green. The package is published on crates.io as
  `xtop-cli 0.1.2` (2026-12-11).
- The kernel is self-contained: it links no `xtop-*` crate, no `wasmi` and
  no `sysinfo`. Metrics come from `sinf 0.1.1`. Internal copies of the data
  model, render contract and addon JSON protocol live in
  `xtop/src/core/{plugin_contract,render,addons/contract}`.
- The base build remains `default = []` with no optional features: native
  `base` renderer, embedded `Base` layout and embedded `x` theme. The
  compile-time integrations and their features (`plugin-samurai`,
  `mcp-extension`, samurai, MCP, fade and compile-time widget hosts) were
  removed from the kernel.
- Runtime addons are the only extension path. The typed groups
  `xtop plugin|effect|widget|extension install|list|remove` manage one kind
  at a time; `install` accepts a positional path or git URL (a shortcut for
  `--source`) or `--binary <url> --manifest <path|url>` (`--sha256`
  optional, `--force` replaces). The typed command validates
  `manifest.kind` before building, downloading or staging, lists only that
  kind, and removes only that kind's directory. The generic
  `xtop addon ...` interface remains across every kind.
- The former compile-time install flow behind `xtop plugin install` and
  `xtop widget install` (which edited `Cargo.toml`, the pack table or the
  kernel source) was removed. Addons install under the config root and never
  modify the kernel source.
- WASM widget addons are served by the external `xtop-wasm-host` binary in
  `plugins/plugins/xtop-plugin-wasm`. xtop discovers it through
  `XTOP_WASM_HOST`, next to the `xtop` binary, or on `PATH`, and speaks
  line-delimited JSON (`manifest` / `render` / `shutdown`). If the helper is
  missing, WASM widgets are skipped and the base keeps running. The helper
  owns the wasmi sandbox.
- The `api` workspace keeps four author-facing crates: `xtop-plugin-api`,
  `xtop-widget-api`, `xtop-effect-api` and `xtop-extension-api`, published at
  `0.1.1` for external authors. The kernel does not consume any api crate.
  `xtop-addon-api` was removed from the workspace and does not exist on
  crates.io (404).
- Verified locally: `xtop/scripts/ci.sh` passes all stages, and the real
  external-host test with `tests/fixtures/addon-widget/widget.wasm` passes.
- Publication claims in this context are limited to `xtop-cli 0.1.2`
  (published 2026-12-11) and the four api author contracts at `0.1.1`. No
  other package is asserted as published: `xtop-layout` and the ecosystem
  implementation crates remain unpublished.

## Current default feature set

```
default = []
```

No optional features are defined. The base build contains the native
`base` renderer, one embedded layout (`Base`) and theme (`x`), the internal
layout loader and the runtime addon/WASM widget host client.

## Current data and platform coverage

| Signal | Linux | macOS | Windows | Fallback |
|---|---|---|---|---|
| CPU usage and frequency | yes | yes | yes | yes |
| Per-core temperature | coretemp when sensor mapping is unambiguous | no per-core source; aggregate only | no per-core source; aggregate via thermal zones | none |
| Memory and swap | yes | yes | yes | yes |
| Disks and mount options | yes | yes | yes | partial |
| Network interfaces and IPs | yes | yes | yes | partial |
| Process fields | yes | yes | yes | partial |
| Batteries | sysfs | pmset | GetSystemPowerStatus (aggregate) | empty |
| GPU | nvidia-smi plus sysfs for AMD/Intel | nvidia-smi only | nvidia-smi only | empty |
| Package power | Intel RAPL | none | none | none |

The dated snapshot below is preserved as history.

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
