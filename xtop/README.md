# xtop - kernel

`xtop` is a cross-platform TUI system monitor written in Rust. It renders
with ratatui, samples with sinf and platform probes, and hosts a modular
ecosystem of widgets, layouts, plugins, extensions and effects.

The kernel is a single package (one library and one binary), not a
workspace. It is a thin host split into `core` (metrics, state, config,
theme, plugins, internal layout), `cli` (dispatch and commands) and `tui`
(rendering, input and platform terminal backends). It is self-contained: it
keeps internal contract copies and links no `xtop-*` crate or `wasmi`.
Renderers come from widget addons or plugins, and layouts are JSONC assets
loaded by the internal `core/layout`.

## Features

- CPU usage per core and per thread, frequency, governor and temperature.
- RAM and swap monitoring with history charts.
- Network RX/TX per interface with cumulative totals and rates.
- Storage usage per mount and disk I/O rates per device.
- Process list with live search, CPU/Memory/PID/Name sorting, direction
  markers, PID-anchored selection and process termination.
- Battery probes on Linux, macOS and Windows.
- GPU monitoring through nvidia-smi on any platform, plus Linux sysfs for
  AMD/Intel; honest empty states where no API exists.
- Twelve themes in JSONC with WCAG contrast normalization: the base `x` theme is embedded and the rest are catalog assets.
- Layout modes plus three Detail presets, custom layouts and fullscreen mode; only the native `Base` layout is embedded and the rest are catalog assets.
- Configurable alert thresholds and keybindings.
- Persistent configuration, base asset seeding and catalog-driven theme/layout downloads.
- Plugin system with capability enforcement and command-bar enable/disable.
- Command bar (`/`, `ctrl+p` or a click) with Addons, Effects, Widgets, themes, layouts, plugins and process filtering; addon actions, live effects and widget previews.
- Headless CLI monitoring (`status`, `processes`, `watch`, `info`, `doctor`) with JSON output.
- Self-update through xpm, pacman, cargo or the standalone binary installer (`xtop update`).
- CLI theme/layout/config management (`xtop theme`, `xtop layout`, `xtop config`, `--change-theme`, `--gen-config`) that running instances follow.
- Runtime widgets: sandboxed WASM modules served by the external `xtop-wasm-host` helper; plugin and effect addons are helper processes.
- Runtime addon management: `xtop plugin|effect|widget|extension install|list|remove` (positional path/git URL or `--binary --manifest`) plus the generic `xtop addon` interface; no command edits the kernel source or `Cargo.toml`.

## Install

Linux:

```
curl -fsSL https://raw.githubusercontent.com/xtop-cli/xtop/main/install.sh | bash
```

Windows PowerShell (requires Rust):

```
irm https://raw.githubusercontent.com/xtop-cli/xtop/main/install.ps1 | iex
```

macOS and other platforms:

```
cargo install xtop-cli
```

From git instead:

```
cargo install --git https://github.com/xtop-cli/xtop
```

WASM widget addons additionally need `xtop-wasm-host` from the plugins
repository; without it they are skipped.

From source:

```
git clone https://github.com/xtop-cli/xtop.git
cd xtop
cargo run --release
```

## Quick keys

| Key | Action |
|---|---|
| `q` | quit and save configuration |
| `?` | help overlay |
| `t` / `T` | next / previous theme |
| `l` | next layout |
| `f` / `F` | toggle / cycle fullscreen |
| `/` / `ctrl+p` | command bar |
| `ctrl+f` | process filter |
| `k` | kill selected process |
| `s` | cycle process sort column |

## Documentation map

- `architecture.md` - module map, data flow, render pipeline.
- `cli.md` - commands, flags and environment variables.
- `configuration.md` - config schema and persistence.
- `theming.md` - theme format, roles, contrast, shipped themes.
- `layouts-and-widgets.md` - modes, presets, packs and runtime widgets.
- `plugins-and-extensions.md` - runtime addons, actions, capabilities and extensions.
- `providers.md` - data collection and platform probes.
- `operations.md` - build, test, audit, packaging, release.

Upstream user documentation lives in `xtop/docs/`:

- `features.md`, `installation.md`, `usage.md`, `commands.md`, `core.md`,
  `configuration.md`, `customization.md`, `colors.md`, `plugin.md`,
  `multi-repo.md`, `design.md`.
- `ROADMAP.md`, `CHANGELOG.md`, `CONTRIBUTING.md`.

## Default and optional features

Default:

```
[]
```

No optional features are defined. Runtime addons are installed under the
config root; the base build contains the native renderer, one layout/theme
and the external `xtop-wasm-host` client. The kernel links no `xtop-*` crate
and no `wasmi`.

## License

GPL-3.0-or-later. See [`LICENSE`](../LICENSE).
