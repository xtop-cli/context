# plugins - functionality and runtime widgets

The `plugins` repository hosts plugin implementations, the former
`xtop-wasm-host` source (now absorbed by the `xtop-layers/wasm` provider
layer) and the shared widget crates. Every crate builds against
`xtop-plugin-api` and the shared widget contract; the kernel links none of
them and does not spawn the legacy helper — `wasm_v1` guests go through the
installed `wasm` provider layer (`xtop layer install wasm`).

## Workspace

```
plugins/
  plugins/
    xtop-plugin-samurai/    legacy compile-time plugin: monitoring, process
                            queries, heuristic alerts, one widget
    xtop-plugin-wasm/       external helper: sandboxed WASM modules
    xtop-plugin-external/   legacy alternative: helper processes
    xtop-wasm-contract/     serializable manifest, state and draw list
    xtop-widget-replay/     host-side draw-list replay
    xtop-wasm-guest/        Rust guest SDK with export_widget!
  examples/
    wasm/                   Rust and C guests
    external/               Lua, Python and Node widgets
  docs/
  scripts/
```

## Plugins

- `xtop-plugin-samurai` is the reference plugin crate (compile-time, legacy
  relative to the kernel). It exposes 12 JSON actions, runs 10 heuristic
  rules over the process table and registers one widget named `samurai`. The
  kernel does not link it; plugin behavior is installed as a runtime
  `process_json_v1` addon.
- The kernel has no compile-time plugin features or git dependencies. Install
  a runtime addon with `xtop plugin install <path|git-url>` (or
  `--binary --manifest`).

## Runtime widgets

Runtime widgets are not compiled into the kernel:

- `xtop-plugin-wasm` keeps the source/host logic now absorbed by the `xtop-layers/wasm` provider layer, which owns
  the wasmi sandbox and serves one `.wasm` module over line-delimited JSON.
- `xtop-plugin-external` is a legacy alternative helper-process host
  implemented in this repository; the current kernel runtime path is the
  external WASM host.

Installed widget addons register through the plugin widget path, so they take
precedence over the internal pack table and can replace any widget name.
The kernel routes WASM guests to the installed `wasm` provider layer under `<config>/layers/`; without it guests are skipped with an `xtop layer install wasm` hint. (Historically the kernel discovered `xtop-wasm-host` through `XTOP_WASM_HOST`, next to the
`xtop` binary, or on `PATH`; when missing, WASM widgets are skipped.

## Documents

- `architecture.md` - samurai lifecycle, action API, analysis and widget.
- `samurai.md` - detailed action and params reference.
- `rules.md` - the ten heuristic detection rules.
- `runtime-widgets.md` - shared runtime widget model and security notes.
- `wasm-widgets.md` - WASM ABI, sandbox, hot reload and authoring.
- `external-widgets.md` - descriptor format, protocol and lifecycle.
- `operations.md` - local CI, examples and extension checklist.

## Local CI

```
cd ~/repos/xtop-cli/plugins
./scripts/ci.sh                 # fmt, clippy, check, test
./scripts/ci.sh wasm            # build guests and smoke-test the host
./scripts/ci.sh external        # drive Lua/Python/Node examples
```

The optional stages need extra toolchains; the default stages do not.
