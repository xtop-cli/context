# CLI reference

`src/cli/mod.rs` is a hand-written dispatcher (the binary in `src/main.rs`
only forwards to `xtop::cli::run()`). It does not use a CLI framework.

## Dispatch behavior

- No arguments: seed the base assets and start the TUI.
- Recognized first argument: run the command group or global flag.
- Installed layer name as first argument: dispatch to that layer (`xtop <layer> ...`); `--help` renders layered English help.
- Unrecognized first argument: fall through and start the TUI.
- Help is layered: `xtop --help`, `xtop <group> --help`,
  `xtop <group> <command> --help`, `xtop --change-theme --help`,
  `xtop --gen-config --help`, `xtop layer --help`, `xtop layer install --help`, `xtop <layer> --help`, `xtop <layer> <command> --help`.
- Help is printed to stdout and exits 0. Usage errors are printed to stderr
  and exit 2. Runtime failures exit 1.
- The only CLI-to-TUI edge is `src/cli/commands/tui.rs`; every other command
  uses `crate::core` directly.

## Global flags

| Flag | Behavior |
|---|---|
| `--change-theme <theme>` | Persist the active theme; running TUI instances follow within one tick. `--ct` is a deprecated alias. |
| `--gen-config` | Create `config.json`, `themes/x.jsonc` and `layouts/base.jsonc` when missing. |
| `-V`, `--version` | Print the package version. |
| `-h`, `--help` | Print global help. |

## Commands

| Command | Behavior |
|---|---|
| `xtop` | Start the TUI system monitor. |
| `xtop status [--json]` | One-shot system snapshot. |
| `xtop processes [--json] [--sort] [--limit]` | One-shot process list. |
| `xtop watch [--jsonl] [--interval] [--count]` | Periodic status snapshots. |
| `xtop hardware [--json]` | Hardware inventory: BIOS/board/chassis, RAM, PCI/USB, sensors, displays, storage, batteries, network. |
| `xtop connections [--json]` | Open TCP/UDP/Unix sockets with endpoints, state, inode and uid. |
| `xtop status routes\|dns [--json]` | System routes and configured DNS servers. |
| `xtop info [--json]` | Build, feature, path and tool information. |
| `xtop doctor [--json]` | Diagnose config, base assets, manifest and tools. |
| `xtop completions <shell>` | Print bash/zsh/fish/PowerShell completions. |
| `xtop update [options]` | Update through xpm, pacman, cargo or the binary installer. |
| `xtop theme list` | List installed themes with source/metadata. |
| `xtop theme available` | Fetch the catalog and list themes. |
| `xtop theme current` | Print the persisted theme. |
| `xtop theme show <theme>` | Show theme source, metadata and palette. |
| `xtop theme set <theme>` | Persist the active theme. |
| `xtop theme download <theme\|--all>` | Install themes from the catalog. |
| `xtop theme path` | Print the user themes directory. |
| `xtop layout list` | List effective installed layouts. |
| `xtop layout available` | Fetch the catalog and list layouts. |
| `xtop layout current` | Print the persisted layout. |
| `xtop layout show <layout>` | Show layout source, metadata and JSONC. |
| `xtop layout set <layout>` | Persist the active layout. |
| `xtop layout download <layout\|--all>` | Install layouts from the catalog. |
| `xtop layout install <layout\|--all>` | Alias for `layout download`. |
| `xtop layout check <file>` | Validate a layout JSONC/JSON file. |
| `xtop layout path` | Print the user layouts directory. |
| `xtop config download <name\|--all>` | Download a theme or layout by name. |
| `xtop config generate` | Create the base config and assets. |
| `xtop config get <key.path>` | Print one effective config value. |
| `xtop config set <key.path> <value>` | Validate and update a config value. |
| `xtop config list` | Print the effective config as JSON. |
| `xtop config reset --yes` | Restore config.json defaults. |
| `xtop config path` | Print config and asset directories. |
| `xtop addon list` | List themes and layouts, then installed plugin/effect/widget/extension addons. |
| `xtop addon available` | List the installable asset catalog. |
| `xtop addon install <name\|--all>` | Install catalog themes or layouts. |
| `xtop addon install --source <path\|git-url> [--force]` | Install a runtime addon from source (cargo build or prebuilt). |
| `xtop addon install --binary <url> --manifest <path\|url> [--sha256] [--force]` | Install a prebuilt runtime addon. |
| `xtop addon download <name\|--all>` | Alias for catalog `addon install`. |
| `xtop addon inspect <id>` | Show manifest, paths and declared actions. |
| `xtop addon actions [id]` | List declared actions for one or every installed addon. |
| `xtop addon run <id> <action> [params]` | Run one action on a plugin, widget or extension addon (alias: `execute`). |
| `xtop addon remove <id>` | Remove an installed executable addon. |
| `xtop addon path [kind]` | Print every addon root or one selected kind. |
| `xtop plugin install <path\|git-url> [--force]` | Build and install a runtime plugin addon; positional path/URL is a shortcut for `--source`. |
| `xtop plugin install --binary <url> --manifest <path\|url> [--sha256]` | Install a precompiled plugin addon. |
| `xtop plugin list` | List installed plugin addons and declared actions. |
| `xtop plugin remove <id>` | Remove one installed plugin addon. |
| `xtop effect install\|list\|remove ...` | The same commands scoped to effect addons. |
| `xtop widget install\|list\|remove ...` | The same commands scoped to widget addons. |
| `xtop extension install\|list\|remove ...` | The same commands scoped to extension addons. |
| `xtop layer <command> [args]` | Layer commands (`install`, `list`, `use`, `remove`, `info`, `run`, `config`), each with English `--help`. |
| `xtop layer install <name\|path\|url> [--repo <path\|url>] [--force]` | Install from the `xtop-layers` catalog, local directory or git URL (cargo build for Cargo projects); never recompiles xtop. |
| `xtop layer install <name> --binary <url> --manifest <path\|url> --sha256 <hex> [--force]` | Install a prebuilt layer binary with SHA-256 verification. |
| `xtop layer list` | List built-in `system` and installed layers; `*` marks the active one. |
| `xtop layer use <name>` | Persist `config.json` `"layer"` (`system` returns to native layouts). |
| `xtop layer remove <name>` | Delete `<config>/layers/<name>/`; resets active layer to `system` when needed. |
| `xtop layer info <name> [--json]` | Show manifest metadata (commands, actions, config schema, state). |
| `xtop layer run <name>` | Start the TUI with that layer (`system` = native pack/layouts). |
| `xtop layer config <layer> [get\|set\|reset]` | Show or update `<config>/layers/<layer>/config.json` with schema defaults. |
| `xtop <layer> [command] [flags]` | Open the continuous layer TUI (no args), run a layer command, or show layered English help. |

## Self-update

`xtop update` detects the medium that installed the running binary:

- `xpm`: owner from `xpm query --owner`, update with `xpm install --needed`.
- `pacman`: owner from `pacman -Qoq`, update with `pacman -S --needed`.
- `cargo`: cargo bin directory or `cargo install --list`, update with
  `cargo install --git ... --locked --force`.
- `binary`: official prebuilt installer for the current platform, into the
  current binary directory.

Flags: `--check`, `--dry-run`, `--method`, `--yes`, `--force`,
`--all-features`, `--version` and `--json`. Package-manager commands use
`sudo` when needed and never write config outside the platform config dir.

## Addons

The base build (`default = []`) ships the native pack (`base` plus the
historical renderers), embedded `Base` layout and `x` theme, internal
layout loader, built-in `system` layer, addon host and provider bridge. No
widget pack crate, plugin, effect or extension implementation is linked and
the native renderers never use WASM. The kernel links no wasmi; the optional
`wasm` provider layer owns the engine. Extensions/addons are installed under
the config root:

- catalog assets: themes and JSONC layouts installed with
  `xtop theme download`, `xtop layout download` or `xtop addon install`;
- runtime addons: one directory per addon under
  `<config>/<kind>/<id>/` with a `manifest.json` and, for executable
  kinds, an entrypoint. Kinds are `plugin`, `effect`, `widget`, `layout`,
  `theme` and `extension` (`AddonKind::dir_name()`). Plugin, effect and
  extension addons use `process_json_v1` or `wasm_v1` via the provider;
  widget addons use `wasm_v1` via the provider. Extension addons execute
  actions; server-style hosting is not part of the kernel. Without the
  provider layer those wasm guests are skipped with an
  `xtop layer install wasm` hint.

`xtop addon list|available|install|download|inspect|actions|run|execute|remove|path` manages
both. `--all` installs the whole catalog. For catalog names,
`xtop addon install` and `xtop addon download` are interchangeable; each
entry carries version, author and license and is verified against the
catalog SHA-256.

```sh
xtop addon list
xtop addon available
xtop addon install <name|--all> [--force]
xtop addon install --source <path|git-url> [--force]
xtop addon install --binary <url> --manifest <path|url> [--sha256 <hex>] [--force]
xtop addon inspect <id>
xtop addon actions [id]
xtop addon run <id> <action> [params]
xtop addon execute <id> <action> [params]
xtop addon remove <id>
xtop addon path [kind]
```

`xtop addon list` prints themes and layouts, then the installed plugin,
effect, widget and extension addons, including declared action names.
`xtop addon path` prints every addon root or one selected kind.
`xtop addon run` (alias `execute`) loads an installed plugin, `wasm_v1`
widget or extension addon, sends one `execute` request and prints the
result. `inspect` and `actions` expose the optional `actions` metadata from
`manifest.json`; widget addons default to `status`, `render` and `reload`.
`xtop addon remove` deletes an executable addon by id.

The TUI command bar (`/`, `ctrl+p` or a click) exposes the same surface:
**Addons** opens plugin/extension actions, applies effects and previews
widgets; **Effects** switches the frame effect live; **Widgets** previews a
widget fullscreen; the custom-action row accepts any action and params.

`--source` accepts a local directory or git URL. Git URLs are cloned with
`git clone --depth 1`; a process-addon `Cargo.toml` triggers
`cargo build --release` and the manifest entrypoint is copied from the
source tree (or `target/release/<basename>`). A `kind = widget` +
`protocol = wasm_v1` source with a root `Cargo.toml` instead builds with
`cargo build --release --target wasm32-unknown-unknown` and copies the
produced `target/wasm32-unknown-unknown/release/*.wasm` module (preferring
the manifest entrypoint stem). Files are staged in a temporary directory and
renamed into place; process entrypoints are set to mode `0755` on unix,
while WASM modules are stored as data. `--binary` downloads a precompiled
entrypoint with `curl` (local paths and `file://` also work), verifies
`--sha256` when given and requires `--manifest <path|url>`; it accepts
`process_json_v1` and `wasm_v1` manifests. Both forms install under the
manifest `kind`/`id`, and `--force` replaces an existing addon.

Plugin addons are discovered and registered at startup, independently of
Cargo features. Widget addons with `kind = widget` and `protocol = wasm_v1`
are scanned under `<config>/widget/<id>/`, loaded through the provider-backed
`core::addons::wasm::load_wasm` session (wire contract in
`xtop_addon_api::widget`) and registered with the same plugin manager;
invalid manifests or modules are logged and skipped, and the legacy bare
`wasm/` directory remains a fallback. The provider layer (`wasm`) is looked
up under `<config>/layers/`; when missing, WASM widgets are skipped with an
`xtop layer install wasm` hint. Effect addons execute when the
persisted `effect` config key matches their manifest id: the TUI sends one
`frame` request per rendered frame (200 ms timeout) and applies the returned
patch; a failing frame is skipped, logged once and retried lazily. There is
no compile-time effect. Extension addons execute process actions; server
hosting is not part of the kernel. There is no catalog of executable
runtime addons; they are installed from a source directory or a direct
binary URL (themes and layouts use the asset catalog).

The plural group names `xtop themes`, `xtop layouts`, `xtop addons`,
`xtop effects`, `xtop widgets` and `xtop extensions` are aliases for the
singular groups.

`process_tree` (`Process Tree`) is an opt-in layout addon: it enables the
processes widget's `tree` option using `ProcessInfo::parent_pid`. It is not
embedded and is installed with `xtop layout download process_tree` or
`xtop addon install process_tree`.

The typed groups `xtop plugin`, `xtop effect`, `xtop widget` and
`xtop extension` install runtime addons under the config root and never edit
the kernel source or `Cargo.toml`. `install` validates the manifest kind
before building, downloading or staging; `list` and `remove` operate on one
kind only. The generic `xtop addon` interface remains for every kind.

## External assets and catalog

Only the base `x` theme and the `Base` layout stay embedded in the binary.
Everything else is external:

- Themes live in `<config>/themes/`; layouts live in `<config>/layouts/`.
- The official `catalog.json` in `xtop-cli/themes` lists every asset with
  `id`, display `name`, `category` (layouts), `version`, `author`,
  `license`, `file`, raw `url` and `sha256`.
- `XTOP_CATALOG_URL` overrides the catalog source (HTTP(S), local path or
  `file://`).
- Downloads use `curl` (or the local file system), verify SHA-256, validate
  the JSONC (layout parser or theme parser) and write atomically.
- Installed version/author/license/checksum metadata is recorded in
  `<config>/assets.json`.
- `--force` replaces an existing file; without it, downloads skip existing
  files.

The TUI polls the persisted theme and layout name at tick boundaries. When a
downloaded theme or layout is not in the current state, it reloads the
corresponding directory, so `theme download` / `layout download` followed by
`set` works against a running instance.

## Typed addon installers

```
xtop plugin|effect|widget|extension install|list|remove
```

Each typed group manages runtime addons of exactly one kind:

```sh
xtop plugin install <path|git-url> [--force]
xtop plugin install --source <path|git-url> [--force]
xtop plugin install --binary <url> --manifest <path|url> [--sha256 <hex>] [--force]
xtop effect install <path|git-url>
xtop widget install <path|git-url>
xtop extension install <path|git-url>
xtop plugin list
xtop plugin remove <id>
```

`install` reads and validates the manifest before building, downloading or
staging anything and fails when `manifest.kind` does not match the command.
A positional path or URL is a shortcut for `--source`; `--binary` requires
`--manifest` and accepts `process_json_v1` and `wasm_v1`. `list` prints only
that kind, and `remove <id>` deletes only that kind's directory, leaving
other kinds with the same id untouched. No command edits the kernel
`Cargo.toml`, the pack table or the source tree.

## Layout check

Runs the same parser the internal `core::layout` module uses at runtime
(`parse_layout_err`) and reports structural validity. It cannot know whether
widget ids will resolve in a particular kernel build.

```
xtop layout check my_layout.jsonc
```

## Environment variables

| Variable | Effect |
|---|---|
| `XDG_CONFIG_HOME` | overrides the base Linux config directory |
| `XTOP_CATALOG_URL` | overrides the asset catalog source |
| `XTOP_MAX_PROCESSES` | overrides the process snapshot cap (default 200) |
| `XTOP_WASM_DIR` | overrides the legacy bare WASM widget directory; widget addons use `<config>/widget/<id>/` |
| `XTOP_LAYERS_CATALOG_URL` | overrides the `xtop-layers` catalog URL used by `xtop layer install <name>` (local paths/`file://` supported) |

## Dependencies and publication

The kernel links `sinf 0.1.3`, `ratatui`, `crossterm`, `anyhow`, `serde`,
`serde_json`, `sha2`, `libc`/`windows-sys`, and the two protocol APIs
`xtop-addon-api`/`xtop-layer-api` (`0.0.1`). It links no legacy `xtop-*`
crate, no `wasmi` and no `sysinfo`: internal interfaces live in
`core/plugins/runtime` and `core/pack`, layers in `core/layers`, and layout
parsing lives in `core/layout`. There are no ecosystem implementation crates, no `[patch]`
and no git dependencies.

The four api author contracts (`xtop-plugin-api`, `xtop-widget-api`,
`xtop-effect-api`, `xtop-extension-api`) are published at `0.1.1` but are not
kernel dependencies. The kernel package `xtop-cli 0.1.2` on
`release/v0.1.2` is published on crates.io.

## Usage output

`xtop --help` lists every command on stdout. Group and subcommand help is
scoped to the selected command. Usage errors print to stderr and exit with
status 2.
