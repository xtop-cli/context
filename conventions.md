# Cross-repo conventions

Rules that apply to every repository in the `xtop-cli` organization. A change
that violates one of these rules is incorrect even if it compiles.

## Version policy

- The kernel is `xtop-cli 0.1.3` locally (latest published `0.1.2`).
  The two protocol-only APIs `xtop-addon-api` and `xtop-layer-api` are
  `0.0.1` (published on crates.io 2026-12-30; linked by the kernel from
  crates.io).
  The four older author crates (`xtop-plugin-api`, `xtop-widget-api`,
  `xtop-effect-api`, `xtop-extension-api`) are frozen at `0.1.1` as legacy
  SDKs and are not linked by the kernel. Layer repos are `0.0.1` (source-only;
  no prebuilt binaries yet).
  `xtop-layout` is a legacy crate, not public API and not published.
- Do not publish or bump versions for feature work outside an explicit
  release order.
- The kernel declares `rust-version = "1.95"`. The api and ecosystem crates
  declare `rust-version = "1.87"` (workspace level plus per-member
  inheritance where applicable). Rust edition is `2021`. The edition 2024
  sweep is deferred.
- The website is `xtop-web` version `0.1.0`, private, and is not published to
  npm.

## Dependency policy

Shared, pinned choices:

| Dependency | Version | Used by |
|---|---|---|
| `ratatui` | `0.30.2` | kernel and its layout rendering, contracts, widget packs, effect tests |
| `serde` | `1` (derive) | contracts, kernel config, runtime widget contract |
| `serde_json` | `1` | contracts, kernel, runtime widget contract |
| `crossterm` | `0.29` | kernel |
| `sinf` | `0.1.3` | kernel and layer repos (`net`, `dev`) |
| `sha2` | `0.10` | kernel catalog/asset checksums |
| `anyhow` | `1` | kernel CLI |
| `wasmi` | `2` | `xtop-layers/wasm` provider layer (not the kernel) |
| `windows-sys` | `0.61` | kernel Windows probes |
| `next` | `15.5.x` | web |
| `react` / `react-dom` | `19.1.x` | web |
| `marked` | `15.x` | web markdown rendering |
| `typescript` | `5.8.x` | web |

Explicitly forbidden in the Rust repositories: `tokio`, `clap`, `chrono`.
The kernel is synchronous and argument parsing is hand-written on purpose.
Do not introduce an async runtime, a CLI framework or a date/time crate
without an explicit decision recorded in `api` or `xtop` documentation.

New dependencies must be justified by a real consumer. Prefer the standard
library and existing workspace dependencies.

The kernel links exactly two protocol-only APIs (`xtop-addon-api` and
`xtop-layer-api`) as the single source of the shared model and wire formats;
it links no `wasmi`, no legacy crate and no ecosystem implementation crate.
The layout model/loader live in `core/layout`; internal kernel interfaces
live in `core/plugins/runtime` (plugin host) and `core/pack` (native pack
render). The WASM engine lives in the optional `wasm` provider layer
(`xtop-layers/wasm`), reached through the kernel's generic provider bridge.
The kernel uses `default = []`, with no `[patch]` sections and no git
dependencies.

## Contract ownership (single-source rules)

The `api` repository is the only place where the author-facing
cross-repository types are defined. The newer protocol-only crates
(`xtop-addon-api`, `xtop-layer-api` 0.0.1) are linked directly by the kernel
as the single source; legacy `0.1.1` author crates are not linked. The rule
set is recorded as DR-1 through DR-7 in the api docs.

| Rule | Surface | Owner |
|---|---|---|
| DR-1 | Shared model (`SystemSnapshot`, `CpuInfo`, `ProcessInfo`, ...) and protocol-only addon/widget/effect wire types | `api/crates/addon-api` (`0.0.1`; legacy plugin traits in `plugin-api 0.1.1`) |
| DR-2 | Native widget render interface (`WidgetState`, `WidgetRenderer`, `WidgetRegistration`, glyph helpers) | kernel-internal `core/pack` (legacy SDK in `widget-api 0.1.1`) |
| DR-3 | Layout format; widget names are plain strings; no layout type in api (the kernel vendors the model/loader in `core/layout`; `xtop-layout` is legacy, not public API and not published) | `layouts` |
| DR-4 | Extension protocol (`Extension`, `ExtensionHost`, `ExtensionContext`) | `api/crates/extension-api` |
| DR-5 | Effect protocol (`Effect`, `EffectManifest`) | `api/crates/effect-api` |
| DR-6 | Ecosystem constants (samurai plugin id and action names) at the producer | `plugins` |
| DR-7 | Dependency and toolchain policy | all repositories |

The runtime addon/widget wire protocol lives in `api/crates/addon-api`
(`0.0.1`); layers and the provider bridge live in `api/crates/layer-api`
(`0.0.1`). Widget guests use the widget wire types from `xtop-addon-api` or
the guest SDK in `plugins`. There are no kernel copies of these public
protocols. Kernel-internal interfaces live in `core/plugins/runtime` and
`core/pack`; `core/{plugin_contract,render,addons/contract}` are removed.

Consequences:

- No sibling consumer redefines a contract type.
- `xtop_widget_api::WidgetRegistration` and
  `xtop_plugin_api::PluginWidget` are distinct types with distinct render
  views (`WidgetState` versus `HostState`). They must never share a name.
- The samurai plugin id and action names are exported by
  `xtop-plugin-samurai`; the standalone legacy MCP extension imports them
  instead of duplicating strings. The standard kernel links neither.

## Licensing

- Xscriptor-authored material in every official repository (the kernel,
  `api`, `xtop-layers`, and the repos `plugins`, `widgets`, `layouts`,
  `themes`, `extensions`, `effects`) is licensed under `GPL-3.0-or-later`.
- The component repositories (`plugins`, `widgets`, `layouts`, `themes`,
  `extensions` and `effects`) may host user contributions. Those
  contributions remain under the license chosen by their authors; the
  repository `LICENSE` carries the carve-out note. In `themes`, the
  Xscriptor-authored themes for xtop are GPL-3.0-or-later; other authors'
  themes keep their own license, recorded in the catalog `license` field.
- Third-party addons and layers created outside those repositories are not
  bound by xtop's license. They are independent works that speak the
  documented JSON protocols (addons: plugins, widgets, effects, extensions,
  themes, layouts; layers and runtime providers as separate processes). Their
  authors choose their own license, even if they depend on or install into
  xtop.
- Do not relicense user contributions. When adding third-party content,
  record its license next to the contribution or in its package metadata.

## External assets

- Only the base `x` theme and the `Base` layout are embedded in the kernel.
  Everything else is external.
- Themes live in `<config>/themes/` and layouts in `<config>/layouts/`; both
  are plain JSONC files.
- The official `catalog.json` lives in the `xtop-cli/themes` repository (not
  in the kernel repo) and is the source of truth for downloadable assets.
  Theme entries point to `themes/` in that repo; layout entries point to
  `xtop-cli/layouts` (and the kernel's embedded base layout). Every entry
  carries `id`, display `name`, `category` (layouts), `version`, `author`,
  `license`, `file`, `url` and `sha256`.
- Downloads must verify the checksum, validate the JSONC and write
  atomically. `--force` is required to replace an existing file.
- Installed metadata belongs in `<config>/assets.json`.

## Runtime addons

- Runtime addons live under `<config>/<kind>/<id>/` with a `manifest.json`
  and, for executable kinds, an entrypoint relative to that directory. The
  kind is the singular `AddonKind::dir_name()`: `plugin`, `effect`,
  `widget`, `layout`, `theme` or `extension`.
- The typed groups `xtop plugin|effect|widget|extension install|list|remove`
  manage one kind. `install` accepts a positional path/git URL (shortcut for
  `--source`) or `--binary <url> --manifest <path|url>` (`--sha256`
  optional, `--force` replaces), validates `manifest.kind` before building,
  downloading or staging, and never edits the kernel source, `Cargo.toml`
  or the pack table. `xtop addon ...` remains the generic interface.
- The shared addon manifest/kinds/protocols, process requests, effect frames
  and widget wire live in `api/crates/addon-api` (`xtop-addon-api 0.0.1`),
  linked by the kernel; layer protocol and provider bridge live in
  `api/crates/layer-api` (`xtop-layer-api 0.0.1`). Plugin and effect addons
  use `process_json_v1` and answer `tick`, `execute`, `shutdown` and, for
  effects, `frame` (200 ms frame timeout in the current TUI), or `wasm_v1`
  via the provider. Widget addons use `wasm_v1`; the kernel routes guests to
  the installed provider layer (`provides: ["wasm"]`, in
  `xtop-layers/wasm`), and widget guests use `xtop-addon-api::widget` (or
  `xtop-wasm-contract`/`xtop-wasm-guest` in plugins). The kernel links no
  `wasmi`; without a provider, WASM guests are skipped/fail with an
  `xtop layer install wasm` hint. The legacy bare `<config>/wasm/` discovery
  remains a fallback. Extension addons execute actions; MCP is no longer part
  of the kernel.
- Addon failures are isolated: log and skip the addon, never abort the host.

## Naming

- Crates: `xtop-<area>-<name>`, for example `xtop-widget-cpu`,
  `xtop-plugin-samurai`, `xtop-extension-example`, `xtop-effect-fade`.
- The kernel crate is simply `xtop`.
- Layout names are display strings, not file names. Mode layouts use
  `Dashboard`, `Vertical`, `Horizontal`, `CPU Focus`, `Memory Focus`,
  `Network Focus`, `Process Focus`. Detail presets use `Detail Dashboard`,
  `Detail Network`, `Detail Processes`.
- Widget names are lowercase strings used by layouts. Only `base` is built
  into the kernel as a native renderer; `header`, `cpu`, `memory`, `storage`,
  `network`, `processes`, `disk_io`, `battery`, `gpu`, `summary` and
  `sensors` come from widget addons or plugins.
- Theme names are lowercase: `x`, `berlin`, `bogota`, `helsinki`,
  `lahabana`, `london`, `madrid`, `miami`, `oslo`, `paris`, `praha`,
  `tokio`.
- Doc files use lowercase kebab-case (`plugin-contract.md`,
  `extension-contract.md`).

## Theme palette contract

Themes use format v2: explicit `background` and `foreground` plus a
16-entry `palette`. Slots have fixed roles and must not be repurposed.

| Slot | Role |
|---|---|
| 0 | legacy background alias (`ROLE_BG`) |
| 1 | alert / high fills |
| 2 | good / normal fills |
| 3 | warn / mid gradient |
| 4 | read / RX |
| 5 | write / TX / GPU |
| 6 | accent |
| 7 | legacy foreground alias (`ROLE_FG`) |
| 8 | dim / separators |
| 9-15 | bright multi-series ramp |

At load the kernel normalizes contrast against the explicit background with
WCAG floors. Shipped files stay canonical; normalization happens in memory.
Renderers must read colors by role.

## Layout contract

- Layout files are JSONC objects with `name` and `root`.
- A node is either a split (`direction` plus `areas`) or a widget leaf
  (`widget` plus optional `options`).
- Sizes are a fixed integer, a percentage string, `"*"`, or omitted (fill).
- Only the `Base` layout is embedded. The Dashboard and other mode layouts,
  the three `detail_*` presets and user layouts are external JSONC assets
  resolved by name; do not depend on a fixed external file order.
- Merging is by exact, case-sensitive `name`. A user file with a built-in
  name replaces that built-in in place and keeps its palette slot.
- Tiling rules: pure percentage stacks must sum to 100; fixed lengths must
  sit next to a fill; percentages next to fills must sum below 100.
- Widget ids are unvalidated strings resolved at render time. An unknown id
  renders an empty area and emits one stderr warning per name per process.

## Code style

- `cargo fmt` is mandatory. CI checks `cargo fmt --all -- --check`.
- `cargo clippy --workspace --all-targets -- -D warnings` (or the
  single-package equivalent) must pass.
- Prefer small modules; the kernel enforces a hard 100-line limit per
  hand-written source, test and script/installer file via
  `scripts/structure.sh` (empty allowlist; >250 lines is a watch metric) and
  budgets each top-level area or `core` sub-area at 2400 lines (`platform/`
  trees budgeted separately).
- Keep OS-specific code confined to `*/platform/` trees in the kernel
  (`core/config/platform/`, `core/providers/sinf/platform/`, `cli/platform/`,
  `cli/commands/update/platform/` and `tui/platform/`). The TUI dispatches
  its terminal backend with `cfg(unix)`/`cfg(windows)` in
  `tui/platform/mod.rs`; `tui/terminal.rs` is a cfg-free facade and the
  backend entry points live under `tui/platform/unix/` and
  `tui/platform/windows/` (with `tui/platform/fallback/` for other
  targets). The audit enforces zero `cfg(unix)`, `cfg(windows)`,
  `cfg(target_*)`, `std::os::*`, `libc::` and `windows_sys::` outside those
  trees.
- Respect the kernel layering: `core` never imports `cli` or `tui`; `tui`
  never imports `cli`; the CLI touches the TUI only in
  `src/cli/commands/tui.rs`. The audit enforces all three edges.
- No `TODO`, `FIXME`, `XXX` or `HACK` markers in kernel source; the audit
  fails on them.
- Public documentation comments (`//!` for modules) are expected in the
  kernel and contract crates.
- Do not add comments that restate the obvious. Explain decisions, not
  mechanics.

## Git and CI

- Default branch is `main` for every repository.
- Commit messages are descriptive, imperative or noun-phrase style. The AUR
  packaging repository uses the conventional `upgpkg: <pkg> <version>-<rel>`
  form, but that repository is outside the eight upstream repositories.
- The kernel has no git dependencies or `[patch]` sections. It links the two
  new protocol APIs (`0.0.1`, consumed from crates.io) and no
  legacy `xtop-*` author crate, no `wasmi` and no implementation crate.
  Other consumer manifests may carry floating git dependencies for the
  remaining follow-up (`effects`):
  `{ git = "https://github.com/xtop-cli/<repo>" }` without `rev` or `tag`.
  Temporary path dependencies and `[patch]` sections are development-only
  and must be removed before pushing.
- Rust repositories use local CI as their primary gate:
  `./scripts/ci.sh [stage]`. CI is being added gradually; do not add a new
  workflow to a repository without an explicit decision.
- Intentional workflows at this snapshot: `xtop` has the roadmap-to-issues
  sync and a tag-triggered `release.yml`; `web` has the GitHub Pages
  deployment workflow. The other Rust repositories have no workflows.
- The kernel commits `Cargo.lock`; it is authoritative and CI, the release
  gate and release builds run cargo with `--locked`. Never commit
  `Cargo.lock` in the library workspaces. The web application keeps its
  lockfile.

## Documentation

- English is the canonical documentation language. Spanish translations
  live only in `web/i18n/es/docs/`.
- The kernel's user docs under `xtop/docs/` use HTML inside Markdown in
  several files. Match the existing file's style when editing it.
- Contract and ecosystem docs are plain Markdown.
- Do not duplicate a whole upstream document in this context repository.
  Summarize, link and record decisions. The upstream doc remains canonical.
- No emojis. No personal contact data. No machine-specific absolute paths
  except the documented `~/repos/xtop-cli/` convention.

## Security and data honesty

- Every capability-gated read or write returns a `Result`; denied
  capabilities produce `Recoverable` errors.
- Plugin widgets require `RenderWidgets`; plugin data providers require
  `ReadSystemInfo`; mutations require `KillProcesses` or `ModifyConfig`.
- Process plugin and effect addons run with user privileges and are not
  sandboxed. WASM guests are sandboxed inside the `wasm` provider layer
  (`xtop-layers/wasm`) by wasmi fuel, memory and import limits; the kernel
  does not link wasmi, and the provider runs with user privileges. Native
  layers are trusted processes; WASM layers run through the provider.
- Hardware data is never fabricated. Missing sensors, batteries or GPUs
  produce honest empty states.
- Never log secrets or environment contents. The process model carries an
  `environ` field for consumers, but documentation must not reproduce it.
