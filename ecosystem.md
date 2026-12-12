# Ecosystem architecture

The `xtop-cli` organization splits one application into a self-contained
kernel and a set of independently compilable repositories. The split is about
ownership and testability: the kernel binary carries internal contract copies
and spawns helpers for runtime addons, while the sibling repositories ship
author contracts, implementations and documentation.

## Repository roles

```
+---------------------------------------------------------------+
|                            api                                |
|  xtop-plugin-api  xtop-widget-api                             |
|  xtop-extension-api  xtop-effect-api                          |
+----------------+----------------+----------------+------------+
                 |                |                |
     +-----------+--+   +---------+----+   +-------+---------+
     |    widgets   |   |   layouts    |   |    plugins      |
     |  (renderers) |   | (arrangement)|   | (samurai, wasm, |
     +--------------+   +--------------+   |  external)      |
                                            +-----------------+
     +--------------+   +-----------------+
     |  extensions  |   |     effects     |
     |  (MCP server)|   |     (fade)      |
     +--------------+   +-----------------+

     +--------------------------------------------------+
     | xtop kernel: internal contracts + external host  |
     +--------------------------------------------------+

     +--------------------------------------------------+
     | web: site and documentation mirror               |
     +--------------------------------------------------+
```

Legend:

- `api` defines the author-facing contracts. It depends only on `ratatui` and
  `serde`; it never depends on the kernel.
- The kernel is self-contained: it links no `xtop-*` crate and no `wasmi`,
  keeps internal copies of the data model, render contract and addon
  protocol, and spawns the external `xtop-wasm-host` helper for WASM widgets.
- `widgets`, `plugins`, `extensions` and `effects` depend on `api` only;
  `layouts` has no api dependency. The standalone legacy MCP crate also
  depends on the samurai plugin crate for its constants. None of these
  crates is linked by the standard kernel.
- `web` has no compile-time dependency on the Rust crates. It mirrors their
  Markdown documentation at build time.

## Why the split exists

The kernel started as a multi-crate workspace, then became a monocrate with
plugins inside. Each customization axis was extracted so that:

- a contributor can ship a widget pack, layout, plugin, extension or effect
  without editing kernel code;
- every area compiles and tests in isolation against contracts;
- the kernel stays a thin host for metrics, state, layout rendering and
  command dispatch.

Inside the single package the kernel keeps a strict `core` <- `cli`/`tui`
module layering: `core` is frontend-agnostic, `cli` and `tui` consume it, and
the CLI reaches the TUI only through `cli/commands/tui.rs`.

The split is recorded as phases F0 through F6 in `xtop/docs/multi-repo.md`:

| Phase | State | Content |
|---|---|---|
| F0 | done | organization, repositories, sibling checkouts |
| F1 | done | contract crates extracted into `api` |
| F2 | done | samurai moved to `plugins`; MCP moved to `extensions` |
| F3 | done | effect workspace and fade effect |
| F4 | done | server-style extension contract and MCP |
| F5 | done | the kernel internalizes the contracts and moves the WASM sandbox to `xtop-wasm-host`; no compile-time ecosystem dependency remains |
| F6 | partial | the four api crates are published at `0.1.1`; the kernel is `0.1.2` on `release/v0.1.2` and is published on crates.io; tags, pinned consumer dependencies and per-repo CI remain pending |

## Contract graph

```
xtop-plugin-api   -> ratatui, serde
xtop-widget-api   -> ratatui, serde, xtop-plugin-api (path inside api)
xtop-effect-api   -> ratatui
xtop-extension-api -> no dependencies
```

Only one edge exists between the four contract crates: the widget contract
names data-model types from the plugin contract. The effect and extension
contracts are standalone.

Consumer edges today:

| Consumer | Contract edges | Ecosystem edges |
|---|---|---|
| `xtop` | none; internal copies under `core/{plugin_contract,render,addons/contract}` | external `xtop-wasm-host` helper at runtime |
| `widgets` | widget-api, plugin-api (`0.1.1`) | none |
| `layouts` | none | none |
| `plugins` | plugin-api, widget-api (`0.1.1`) | in-repo wasm crates |
| `extensions` | extension-api (`0.1.1`) | plugin-samurai (compile-time for constants; standalone legacy MCP) |
| `effects` | effect-api (`0.1.1`) | none |

The api crates are published at `0.1.1`. The `effects` repository still
declares its contract through a floating git dependency; tags and pinning are
the remaining release follow-up. The kernel links none of these author
contracts; it keeps internal copies.

## Integration modes

| Mode | Mechanism | Current use |
|---|---|---|
| Runtime addons | installed `plugin`/`effect`/`widget`/`extension` directories, managed by `xtop addon ...` or the typed `xtop plugin|effect|widget|extension install|list|remove` groups | process plugins/effects/extensions and WASM widgets without recompiling the kernel; WASM modules run in the external `xtop-wasm-host` helper |
| Future runtime ABI | native dynamic discovery of `xtop-plugin-*` and friends | explicitly deferred, not implemented |

There is no compile-time ecosystem integration and no command that edits the
kernel manifest or source. The default kernel build enables no ecosystem
features (`default = []`). Runtime addons are installed under the config
root; MCP is no longer part of the kernel.

## Data flow of one monitoring tick

1. The kernel ticks at `update_interval_ms` (default 1000 ms).
2. The sinf provider refreshes metrics and records byte-counter baselines
   for rate computation.
3. The provider assembles one `SystemSnapshot`.
4. `AppState` caches the snapshot; widgets and actions in that frame read
   the same cache. The render path never resamples.
5. History buffers (per-core CPU, memory, network rates, disk rates, load)
   are pushed from that sample.
6. Plugin tick handlers run against `PluginContext`; plugin data providers
   are merged through `CompositeProvider`.
7. Extension runtime addons execute process actions; server-style extension
   hosting (the former `ExtensionHost` path used by MCP) is not part of the
   kernel.

## Render resolution order

When the layout engine draws a widget name:

1. Plugin and runtime widget addons are checked first, so they can replace
   any name.
2. The internal pack table is consulted; the base build contains only the
   native `base` renderer.
3. A missing name is left empty and the kernel emits one stderr warning per
   unknown name per process.

The kernel does not link the `xtop-widgets` aggregator pack; additional
widget names come from runtime addons or plugins.

## Extensibility axes

| Axis | Unit | Contract | Repository |
|---|---|---|---|
| Visual renderer | widget crate | widget-api | `widgets` |
| Arrangement | JSONC layout | layout format (string names) | `layouts` |
| Domain functionality | plugin crate | plugin-api | `plugins` |
| Server integration | extension crate | extension-api | `extensions` |
| Frame post-processing | effect crate | effect-api | `effects` |
| Presentation site | Next.js app | none | `web` |

## Distribution

- `cargo install xtop-cli` (published `0.1.2`)
- `cargo install --git https://github.com/xtop-cli/xtop`
- `install.sh` for Linux distributions (builds from source)
- `install.ps1` for Windows (requires Rust)
- AUR package `xtop-git` tracks the `xtop` repository HEAD
- The website is a static Next.js export deployed to GitHub Pages

The four api author contracts are published at `0.1.1` on crates.io. The
kernel package is `xtop-cli 0.1.2` on `release/v0.1.2`; it is published on
crates.io. Kernel release
tagging and per-repository release automation remain pending. WASM widget
addons additionally require the external `xtop-wasm-host` helper from the
plugins repository.
