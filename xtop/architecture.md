# Kernel architecture

The kernel is a single Cargo package with one library (`src/lib.rs`) and one
binary (`src/main.rs`). `main` only forwards to `xtop::cli::run()`. The
library is organized into three top-level areas with a strict dependency
direction:

```
core  <-  tui
  ^
  |
 cli  (the only cli -> tui edge is cli/commands/tui.rs)
```

## Module map

```
src/
  main.rs                  binary entry: xtop::cli::run()
  lib.rs                   library surface: pub mod bootstrap/cli/core/tui
  bootstrap.rs             composition root: provider, themes, layouts, plugins
  catalog.json             official downloadable asset catalog
  core/
    mod.rs
    assets/
      mod.rs               external asset facade
      base.rs              base x theme + Dashboard seeding, --gen-config
      catalog.rs           catalog schema, validation and lookup
      download.rs          curl/file fetch, SHA-256, atomic install
      installed.rs         local assets.json metadata
    config/
      mod.rs
      io.rs                load and save
      persist.rs           persisted theme/layout selection for the TUI
      keybinding.rs        keybinding schema
      schema.rs            persisted config
      platform/            Linux, macOS, Windows and fallback config dirs
    plugins/
      mod.rs
      manager.rs           lifecycle, tick, key, collect, execute
      manager_tests.rs     manager tests
    providers/
      mod.rs
      composite.rs         primary provider plus plugin extras
      sinf/
        mod.rs
        provider/
          mod.rs           SinfProvider state, cadences and module wiring
          construct.rs     try_new construction and slow disk details
          probes.rs        cached battery, mount and GPU fallbacks
          queries.rs       on-demand system and network queries
          rates.rs         network and disk rate baselines
          refresh.rs       per-tick refresh
          system_info.rs   initial SystemInfo capture
          trait_impl.rs    SystemDataProvider implementation
          details/
            mod.rs         sinf extended data -> SystemDetails mapping
            common.rs      detail bounds and shared helpers
            disk_usage.rs  disk usage and inode refresh
            disks.rs       disk details mapping
            memory.rs      meaningful-only memory details
            networks.rs    network details, routes and DNS
            processes.rs   per-process details mapping
          snapshot/
            mod.rs         SystemSnapshot assembly
            cpus.rs        CPU snapshot (matched by cpu_index)
            memory.rs      memory and swap snapshot
            disks.rs       disk snapshot
            disk_io.rs     disk I/O snapshot mapping
            gpu.rs         GPU mapping and cached fallback
            networks.rs    network snapshot
            processes/
              mod.rs       process snapshot collection
              row.rs       process row mapping
        platform/
          mod.rs           Linux, macOS, Windows and fallback dispatch
          shared/env.rs    desktop/shell environment probe
          shared/gpu.rs    shared nvidia-smi GPU fallback
          linux/           battery and sysfs GPU probes
          macos/           battery and mount options probes
          windows/         battery and SID->RID user probes
          fallback.rs      empty probes for other targets
    state/
      mod.rs
      app/
        mod.rs             AppState fields and construction
        plugins.rs         plugin manager wiring
        settings.rs        theme, layout and alert setters
        tick.rs            per-tick sampling and history
        processes.rs       process selection, sorting and kill
        ui.rs              view-control helpers
      app_tests.rs         AppState tests
      host.rs              HostState implementation
      extension_host.rs    ExtensionHost implementation
      history.rs           bounded history buffers
      persist.rs           runtime state -> config.json
      proc_history.rs      per-process CPU history
      process_query.rs     shared process filter/sort/limit
      users.rs             uid-to-name map
      view.rs              shared view-control types (fullscreen/input/palette)
    theme/
      mod.rs
      model.rs             Theme and role accessors
      loader.rs            JSONC loading and themes directory
      contrast.rs          WCAG normalization
  cli/
    mod.rs                 argument dispatch and --version
    format.rs              byte/uptime/JSON/finite helpers
    platform/
      mod.rs               unix/fallback dispatch
      unix.rs              sigpipe reset on unix
      fallback.rs          non-unix sigpipe stub
      paths.rs             home, tilde and local-path helpers
    help/
      mod.rs               global help and shared helpers
      addon.rs             theme/layout/config help
      config.rs            config help
      dev.rs               plugin/widget help
      layout.rs            layout help
      system.rs            monitoring/diagnostics/completions help
      theme.rs             theme help
    commands/
      mod.rs
      addon.rs             unified theme/layout addon management
      completions.rs       shell completion scripts
      config.rs            config download/generate/get/set/list/reset/path
      connections.rs       open socket listing
      download.rs          shared download flag parsing/reporting
      hardware.rs          hardware inventory
      layout.rs            layout list/set/download/check/path
      mcp.rs               MCP server command
      monitor/
        mod.rs             shared headless sampling
        format.rs          table formatting
        processes_json.rs  process JSON
        report.rs          shared report output
        status_json.rs     status JSON
      processes.rs         one-shot process list
      status.rs            one-shot system snapshot
      status/
        section.rs         section parsing and aliases
        print/
          mod.rs           renderer dispatch
          cpu.rs           CPU section
          devices.rs       battery and GPU sections
          host.rs          host section
          memory.rs        memory, swap, load and uptime
          network.rs       network, routes and DNS
          storage.rs       disks and disk I/O
      system.rs            info and doctor
      theme.rs             theme list/set/download/available/path
      tui.rs               the single cli -> tui launch edge
      update/
        mod.rs             self-update command
        options.rs         option parsing
        medium.rs          installation-medium detection
        plan.rs            update plan construction
        execute.rs         plan execution
        version.rs         release version lookup
        tests.rs           update unit tests
        platform/
          mod.rs           installer and elevation dispatch
          unix.rs          bash/sudo execution
          windows.rs       powershell/elevation execution
          fallback.rs      unsupported-platform stubs
      watch.rs             periodic status snapshots
    dev/
      mod.rs               developer tooling boundary
      manifest.rs          shared manifest helpers
      source.rs            shared source/URL helpers
      plugins/             list/install/scaffold
      widget/
        mod.rs             widget developer tooling
        list.rs            installed pack listing
        scaffold.rs        pack scaffolding
        install/
          mod.rs           pack installation
          manifest.rs      Cargo.toml edits
          pack_table.rs    pack-table edits
          source.rs        source resolution
          tests.rs         install tests
  tui/
    mod.rs
    run.rs                 TUI run loop
    input.rs               key mapping and mode dispatch
    actions.rs             keybinding action -> state mutations
    palette.rs             command bar state logic
    widget_state.rs        WidgetState implementation for AppState
    screen.rs              top-level composition
    terminal.rs            cfg-free platform backend facade
    terminal_common.rs     shared crossterm/ratatui primitives
    platform/
      mod.rs               unix/windows/fallback dispatch
      unix/
        mod.rs
        terminal.rs        Unix terminal lifecycle
      windows/
        mod.rs
        terminal.rs        Windows terminal lifecycle
      fallback/
        mod.rs
        terminal.rs        non-Unix/non-Windows terminal lifecycle
    layout/
      mod.rs
      engine.rs            layout tree to ratatui
      pack_table.rs        compile-time pack catalog
    overlay/
      mod.rs
      help/mod.rs          help overlay
      palette/mod.rs       command bar overlay
    effects/
      mod.rs
      off.rs               no-op host
      on.rs                active effect driver
```

## Areas and responsibilities

| Area | Responsibility |
|---|---|
| `core` | configuration, providers, live state, themes and plugins; frontend-agnostic and adapter-free |
| `bootstrap` | composition root at `src/bootstrap.rs`; the only place that names concrete providers, plugins, extensions and effects |
| `cli` | argument dispatch, layered help, headless monitoring, config/asset management and source-management tools; consumes `core` |
| `tui` | terminal lifecycle, input, screen composition, layout rendering, overlays and effects; consumes `core` |
| `tui/platform/unix`, `tui/platform/windows`, `tui/platform/fallback` | platform terminal backends dispatched by `tui/platform/mod.rs` behind the `tui/terminal.rs` facade |

The audit enforces the direction: `core` never references `cli` or `tui`,
`tui` never references `cli`, and `cli` reaches the TUI only through
`src/cli/commands/tui.rs`. It also enforces `plugins -> state = 0` and
rejects concrete adapter references in `core`.

## Data flow

1. `main` calls `cli::run`; the dispatcher selects a command or the TUI.
2. `--change-theme`, `mcp` and the TUI call
   `core::assets::ensure_default_assets()`, which seeds only `x` and
   Dashboard. `--gen-config` additionally writes `config.json`.
3. The TUI/CLI composition root (`bootstrap::initialize_state` in
   `src/bootstrap.rs`) builds `AppState`, the concrete provider, themes,
   layouts and the plugin manager. `SinfProvider::try_new()` errors
   propagate to the caller.
4. On every tick:
   - the provider refreshes and produces one `SystemSnapshot`;
   - `AppState` caches it and pushes history points;
   - the plugin manager ticks plugins;
   - the TUI renders the active layout from the cached sample.
5. On quit, `core::assets::save_config` persists runtime-owned fields.

The render path never resamples the system. Widgets and plugins in a frame
see the same sample.

## Render pipeline

1. `tui/screen.rs` handles terminal-too-small detection and chooses the
   effective layout.
2. The active `LayoutDef` is rendered by `tui/layout/engine.rs`.
3. The engine walks the layout tree, converts size constraints to ratatui
   constraints and splits rectangles.
4. For each widget leaf, `render_named` resolves the renderer:
   - plugin widget first;
   - chosen pack for the name;
   - base pack.
5. Per-instance layout `options` are set on `AppState` for the duration of
   the render call and exposed through `WidgetState::widget_options`.
6. Overlays (help, process filter, command bar) draw above the layout.
7. If the `effects` feature is enabled and the config selects an effect, the
   effect rewrites the buffer before flush.
8. Unknown widget names produce one stderr warning per name per process.

## Plugin hosting

- `PluginManager` registers plugins, creates per-plugin data directories,
  ticks them, dispatches keys, collects providers and widgets, executes
  named actions and disables them on shutdown. Its methods take
  `&mut dyn HostState`, so `core::plugins` does not depend on `AppState`.
- Errors are isolated per plugin and logged to stderr.
- `core/state/host.rs` implements `HostState` for `AppState`, so plugins
  see only the contract view.
- Provider collection is filtered by `ReadSystemInfo`; widget collection is
  filtered by `RenderWidgets`.
- `core/state/extension_host.rs` implements `ExtensionHost` and maps
  `PluginError` to `ExtensionError`.

## Provider composition

`CompositeProvider` wraps the primary provider.

- `refresh_all` refreshes the primary and every extra.
- `snapshot` starts from the primary and overlays empty `disk_io`,
  `batteries`, `gpus` and `sys_info` from the extras.
- `disk_io`, `batteries`, `gpu_info` and `system_info` use the primary when
  non-empty, otherwise the first non-empty extra.
- `kill_process` tries the primary, then the extras.

## Platform separation

All OS-specific code lives under `platform/` trees:
`core/config/platform/`, `core/providers/sinf/platform/`, `cli/platform/`,
`cli/commands/update/platform/` and `tui/platform/`. The TUI selects its
terminal backend with `cfg(unix)`/`cfg(windows)` in `tui/platform/mod.rs`;
`tui/terminal.rs` is a cfg-free facade and the backend modules under
`tui/platform/unix/`, `tui/platform/windows/` and `tui/platform/fallback/`
own the platform entry points. The audit fails if `cfg(unix)`,
`cfg(windows)`, `cfg(target_*)`, `std::os::*`, `libc::` or `windows_sys::`
appears outside those trees. Fallback platforms return empty values rather
than fabricated data.

## State

`AppState`'s inherent API is split across `core/state/app/`
(`mod`, `plugins`, `settings`, `tick`, `processes`, `ui`); the plugin and
extension contracts are implemented in `core/state/host.rs` and
`core/state/extension_host.rs`, and `core/state/process_query.rs` owns the
shared process filtering and sorting used by the TUI and CLI.

`AppState` holds:

- the cached snapshot and last refresh timestamp;
- bounded histories: per-core CPU, memory, network RX/TX rates, disk
  read/write rates and load;
- per-process CPU history ring;
- the process selection, search query and sort state;
- theme, layout definitions, layout index and mode;
- alert thresholds, update interval and keybindings;
- widget style resolution;
- active widget options for the current render call;
- the uid-to-name map;
- shared view-control state consumed by the TUI (fullscreen, input mode,
  command bar).

TUI-only action dispatch and palette logic live under `tui/`, not in core.

## Theme handling

`Theme` stores the explicit background and foreground plus a 16-entry
palette. `core/theme/loader.rs` reads JSONC theme files from the platform
config directory; `core/theme/contrast.rs` normalizes role colors against
the background at load time, never rewriting user files.
`core/config/persist.rs` exposes the persisted theme and layout selection to
the CLI and the TUI run loop.

## Constraints enforced by the audit

`scripts/audit.sh` enforces:

- no `cfg(unix)`, `cfg(windows)`, `cfg(target_*)`, `std::os::*`, `libc::`
  or `windows_sys::` outside `platform/` trees;
- no source file above 500 lines (warn above 250);
- no TODO/FIXME/XXX/HACK markers;
- at most 30 wildcard `pub use ...::*` re-exports;
- at most 2400 lines of code per area or `core` sub-area, with `platform/`
  budgeted separately;
- the frontend dependency direction (`core`/`tui`/`cli` rules above);
- `plugins -> state` references = 0;
- concrete adapter references in `core` = 0;
- the dead pre-monocrate plugin tree is absent;
- exactly one embedded theme seed (`x`) and the root `catalog.json`.

CI runs on an ubuntu/macos/windows matrix with `--locked` against the
committed `Cargo.lock`; the release gate and release builds also use
`--locked`, and the release smoke test runs `xtop status --json`.

Module dependency-cycle detection and unused-public-item detection are not
implemented.
