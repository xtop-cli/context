# api architecture

The `api` repository implements the single-source-of-truth rules for the
author-facing ecosystem contracts. Its four crates are pure contracts: types
and protocols only, with no kernel knowledge and no sibling dependency. The
`xtop` kernel does not link them; it keeps internal copies of the same
shapes.

## Workspace layout

```
api/
  Cargo.toml
  crates/
    plugin-api/
      src/
        model.rs        shared data model
        plugin.rs       Plugin trait
        manifest.rs     PluginManifest
        context.rs      PluginContext and capability enforcement
        host.rs         HostState, RuntimeConfig, AlertThresholds
        capability.rs   PluginCapability
        error.rs        PluginError
        provider.rs     SystemDataProvider
        widget.rs       PluginWidget
        color.rs        hex_to_rgb
        lib.rs
    widget-api/
      src/
        state.rs        WidgetState trait
        renderer.rs     WidgetRenderer, WidgetRegistration
        glyph.rs        ChartCharset, WidgetBorders, helpers
        lib.rs
    effect-api/
      src/lib.rs        Effect, EffectManifest
    extension-api/
      src/
        context.rs
        error.rs
        extension.rs
        host.rs
        manifest.rs
        lib.rs
  docs/
  scripts/ci.sh
```

## Ownership rules

| Rule | Surface | Location |
|---|---|---|
| DR-1 | data model and plugin protocol | `crates/plugin-api/src/` |
| DR-2 | widget render contract and glyph mapping | `crates/widget-api/src/` |
| DR-4 | extension protocol | `crates/extension-api/src/` |
| DR-5 | effect protocol | `crates/effect-api/src/` |

DR-3 states that layouts have no api surface: layout files address widgets
by plain string names, and the kernel vendors the layout model and loader in
`core/layout`. The legacy `xtop-layout` crate in the `layouts` repository
has no api dependency, is not public API and is not published. DR-6 places
ecosystem constants at the producer: the samurai plugin id and action names
are exported by `xtop-plugin-samurai`, not by `api`; the standalone MCP
extension consumes them at compile time, a legacy path the kernel does not
link. Both rules keep the contract surface small.

## Boundary types

- `xtop_widget_api::WidgetRegistration` renders over `&dyn WidgetState`.
- `xtop_plugin_api::PluginWidget` renders over `&dyn HostState`.
- The two are deliberately distinct and must not share a name. A grep gate
  checks that `WidgetRegistration` does not appear outside `widget-api`.
- `AlertThresholds` is defined once, in `plugin-api`, and re-exported at
  the crate root. A grep gate checks that no other definition exists.

## Consumption model

The four contracts are published at `0.1.1`:

```toml
xtop-widget-api = "0.1.1"
```

Consumers:

- `xtop` kernel: none; internal copies live under
  `xtop/src/core/{plugin_contract,render,addons/contract}`;
- `widgets` and `plugins`: plugin and widget APIs `0.1.1`;
- `extensions`: extension API `0.1.1`; its standalone MCP crate also links
  the samurai plugin for constants (legacy compile-time path, not
  kernel-linked);
- `effects`: effect API `0.1.1` (currently through a floating git
  dependency);
- `layouts`: no api dependency; `xtop-layout` is legacy, not public API and
  not published.

Repository tags and the pinning of the remaining consumer git dependency are
the pending release follow-up. Local working-tree changes in `api` are
invisible to siblings until pushed.

The runtime addon protocol is not an api surface. The kernel owns it
internally; widget guests use `xtop-wasm-contract` from `plugins`.

## Temporary path-dependency pattern

Two forms are used for local multi-repo development.

Per-repository override with a patch:

```toml
[patch."https://github.com/xtop-cli/api"]
xtop-widget-api = { path = "../api/crates/widget-api" }
xtop-plugin-api = { path = "../api/crates/plugin-api" }
```

Direct path dependency when there is no git declaration to patch:

```toml
xtop-plugin-api = { path = "../api/crates/plugin-api" }
```

Absolute `file://` URLs are equivalent. Relative `../api/...` paths are the
norm because the repositories are siblings.

Combined verification wires all repositories into a scratch workspace with
path dependencies, then runs tests and clippy across the whole ecosystem.
The scratch workspace lives outside the repositories or in a git-ignored
directory.

Mandatory rule: every development path dependency or `[patch]` section is
removed before the owner pushes, restoring the published or declared form. A
`[patch]` section is preferred because restoring means deleting the section.

## Repository hygiene

- Local CI only: `./scripts/ci.sh [fmt|clippy|check|test]`.
- No GitHub workflows.
- `cargo doc --workspace --no-deps` must build without warnings.
- Grep gates:
  - no `WidgetRegistration` outside `widget-api`;
  - no `AlertThresholds` definition outside `plugin-api`;
  - no `PluginWidgetFn` alias;
  - no `plugins_dir_tmp` references;
  - no Docker symbols.
- Tests cover capability gating, `top_processes` ordering, the
  `AlertThresholds` serde contract, the glyph mapping tables and a
  fake-frame effect test.

## Publication state

The four crates are published at `0.1.1` on crates.io. The kernel is not a
consumer; `xtop-cli 0.1.2` (branch `release/v0.1.2`) is published on
crates.io. `xtop-layout` and the ecosystem implementation crates are not
published. The remaining release follow-up is repository tagging, pinning or
switching the last consumer git dependency (`effects`), and per-repository
release automation. No other publication is asserted here.

## Adding a contract type

1. Decide which crate owns it using the ownership rules above.
2. Prefer additive changes with default implementations.
3. Document the semantics and the host obligations in the crate docs and in
   the matching contract document under `docs/`.
4. Add a test that pins serde shape or trait behavior when the type crosses
   a persistence or wire boundary.
5. Record breaking changes in `docs/changes.md`.
6. Run local CI.
7. Update consumers and this context repository.
