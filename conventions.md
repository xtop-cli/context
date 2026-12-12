# Cross-repo conventions

Rules that apply to every repository in the `xtop-cli` organization. A change
that violates one of these rules is incorrect even if it compiles.

## Version policy

- The kernel is `xtop-cli 0.1.2` on `release/v0.1.2`, published on
  crates.io. The four api author contracts (`xtop-plugin-api`,
  `xtop-widget-api`, `xtop-effect-api`, `xtop-extension-api`) are published
  at `0.1.1`. The ecosystem repositories keep their own package versions
  (for example `widgets 0.1.2`, `plugins` and `layouts 0.1.1`; `effects`
  and `extensions 0.1.0`) unless a crate's own release says otherwise.
  There is no `xtop-addon-api` crate, and no fifth author API. The four api
  crates are author-only; the kernel links none of them. `xtop-layout` is a
  legacy crate, not public API and not published.
- Do not bump crate versions for feature work outside a release.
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
| `sinf` | `0.1.1` | kernel |
| `sha2` | `0.10` | kernel catalog/asset checksums |
| `anyhow` | `1` | kernel CLI |
| `wasmi` | `2` | plugins repo `xtop-wasm-host` helper (not the kernel) |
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

The kernel is self-contained: it has no `xtop-*` crate dependencies and does
not link `wasmi`. The layout model and loader live in `core/layout`; the data
model, render contract and addon protocol are internal copies under
`core/{plugin_contract,render,addons/contract}`. The WASM sandbox lives in
the external `xtop-wasm-host` helper from `plugins/plugins/xtop-plugin-wasm`;
the kernel keeps the client and draw-list replay in `core/addons/wasm`. The
kernel uses `default = []`, with no `[patch]` sections and no git
dependencies.

## Contract ownership (single-source rules)

The `api` repository is the only place where the author-facing
cross-repository types are defined. The kernel keeps internal copies of the
same shapes so it can stay self-contained. The rule set is recorded as DR-1
through DR-7 in the api docs.

| Rule | Surface | Owner |
|---|---|---|
| DR-1 | Data model (`SystemSnapshot`, `CpuInfo`, `ProcessInfo`, `AlertThresholds`, ...) and plugin protocol (`Plugin`, `PluginContext`, `HostState`, `PluginError`, `SystemDataProvider`) | `api/crates/plugin-api` (kernel copy in `core/plugin_contract`) |
| DR-2 | Widget render contract (`WidgetState`, `WidgetRenderer`, `WidgetRegistration`, glyph enums and helpers) | `api/crates/widget-api` (kernel copy in `core/render`) |
| DR-3 | Layout format; widget names are plain strings; no layout type in api (the kernel vendors the model/loader in `core/layout`; `xtop-layout` is legacy, not public API and not published) | `layouts` |
| DR-4 | Extension protocol (`Extension`, `ExtensionHost`, `ExtensionContext`) | `api/crates/extension-api` |
| DR-5 | Effect protocol (`Effect`, `EffectManifest`) | `api/crates/effect-api` |
| DR-6 | Ecosystem constants (samurai plugin id and action names) at the producer | `plugins` |
| DR-7 | Dependency and toolchain policy | all repositories |

The runtime addon protocol is not an api crate and sits outside DR-1..DR-7;
the kernel owns it internally, and widget guests use `xtop-wasm-contract` from
the plugins repository. See the runtime addon rules below.

Consequences:

- No sibling consumer redefines a contract type.
- `xtop_widget_api::WidgetRegistration` and
  `xtop_plugin_api::PluginWidget` are distinct types with distinct render
  views (`WidgetState` versus `HostState`). They must never share a name.
- The samurai plugin id and action names are exported by
  `xtop-plugin-samurai`; the standalone legacy MCP extension imports them
  instead of duplicating strings. The standard kernel links neither.

## Licensing

- Xscriptor-authored material in every repository is licensed under
  `GPL-3.0-or-later`.
- The component repositories (`plugins`, `widgets`, `layouts`, `extensions`
  and `effects`) may host user contributions. Those contributions remain
  under the license chosen by their authors; the repository `LICENSE`
  carries the carve-out note.
- Do not relicense user contributions. When adding third-party content,
  record its license next to the contribution or in its package metadata.

## External assets

- Only the base `x` theme and the `Base` layout are embedded in the kernel.
  Everything else is external.
- Themes live in `<config>/themes/` and layouts in `<config>/layouts/`; both
  are plain JSONC files.
- The official `catalog.json` at the kernel repo root is the source of truth
  for downloadable assets. Every entry carries `id`, display `name`,
  `category` (layouts), `version`, `author`, `license`, `file`, `url` and
  `sha256`.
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
- The kernel owns the manifest schema, kinds, protocols and the
  line-delimited JSON process protocol internally in
  `core/addons/contract`; sibling hosts do not redefine them. Plugin and
  effect addons use `process_json_v1` and answer `tick`, `execute`,
  `shutdown` and, for effects, `frame` (200 ms frame timeout in the current
  TUI). Widget addons use `wasm_v1`; the kernel talks to the external
  `xtop-wasm-host` helper, and widget guests use `xtop-wasm-contract` from
  the plugins repository. The kernel does not link `xtop-plugin-wasm`,
  `xtop-widget-replay` or `xtop-wasm-contract`, or `wasmi`. The helper is
  discovered through `XTOP_WASM_HOST`, next to `xtop`, or on `PATH`; when it
  is missing, WASM widgets are skipped. The legacy bare `<config>/wasm/`
  discovery remains a fallback. Extension addons execute process actions;
  MCP is no longer part of the kernel.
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
- Prefer small modules; the kernel audit warns above 250 lines and fails a
  source file above 500, and budgets each top-level area or `core` sub-area
  at 2400 lines (`platform/` trees budgeted separately).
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
- The kernel has no git dependencies or `[patch]` sections and no `xtop-*`
  crate dependencies: it uses crates.io versions plus internal copies.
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
  sandboxed. WASM widget addons are sandboxed inside the external
  `xtop-wasm-host` helper by wasmi fuel, memory and import limits; the kernel
  does not link wasmi, and the helper runs with user privileges.
- Hardware data is never fabricated. Missing sensors, batteries or GPUs
  produce honest empty states.
- Never log secrets or environment contents. The process model carries an
  `environ` field for consumers, but documentation must not reproduce it.
