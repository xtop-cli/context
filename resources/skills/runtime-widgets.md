# Skill: runtime widgets

Use this to build and install a widget that is not compiled into the kernel.

## Choose the host

- WASM addon: `kind = widget`, `protocol = wasm_v1`, served by the external
  `wasm` provider layer (`xtop-layers/wasm`), routed through the kernel generic provider bridge. This is the current kernel runtime path.
- External helper process: any language, process isolation, runs with user
  privileges, no hot reload. The `xtop-plugin-external` host remains an
  in-repo alternative; the kernel does not link or launch it.

## Build a WASM guest

1. Create a `cdylib` crate depending on `xtop-wasm-guest`.
2. Write `src/lib.rs` with `export_widget!`.
3. Build:

```
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
```

4. Test without the kernel:

```
cd ~/repos/xtop-cli/plugins
cargo run -p xtop-plugin-wasm --example inspect -- path/to/widget.wasm
```

5. Install the runtime provider layer `wasm`:

```
xtop layer install wasm
# or: xtop layer install /path/to/xtop-layers/wasm
```

The provider is discovered under `<config>/layers/`; without it WASM guests
are skipped with an `xtop layer install wasm` hint.

6. Package the addon with a `manifest.json`:

```json
{
  "schema": 1,
  "id": "my-widget",
  "name": "my-widget",
  "version": "0.1.0",
  "kind": "widget",
  "protocol": "wasm_v1",
  "entrypoint": "widget.wasm"
}
```

7. Install it:

```
xtop widget install ./my-widget
xtop widget install --binary <url> --manifest <path|url> [--sha256 <hex>]
```

The addon lands under `<config>/widget/<id>/`. The legacy bare `wasm/`
directory (`XTOP_WASM_DIR`) is still scanned. The kernel never edits its
`Cargo.toml` or pack table.

## Build an external widget

1. Create a helper program in any language.
2. Write a descriptor under `external/`:

```json
{
  "name": "my-widget",
  "command": ["python3", "/absolute/path/widget.py"],
  "timeout_ms": 2000,
  "max_processes": 1
}
```

3. The program must:
   - answer `{"type":"manifest"}` with a manifest;
   - answer `{"type":"render","state":...}` with a draw list;
   - write only JSON to stdout;
   - send diagnostics with `log` messages or stderr;
   - exit cleanly on shutdown or EOF.
4. Build a host that links `xtop-plugin-external`; the kernel has no
   `plugin-external` feature and does not use this path.

## Reference in a layout

```jsonc
{
  "name": "Runtime Demo",
  "root": {
    "direction": "vertical",
    "areas": [
      { "widget": "header", "size": 3 },
      { "widget": "my-widget", "size": "*" }
    ]
  }
}
```

## Limits and behavior

- WASM helper: 100M fuel, 64 MiB memory, only `host.log`, rect clipping, hot
  reload.
- External: per-response timeout, no hot reload, no sandbox.
- Both: `max_processes` caps the process list after a CPU-descending sort.
- Both: the guest is called per tick; frames replay the cached draw list.

## Debug

Plugin actions `status`, `render` and `reload` are reachable through
`execute_plugin`. `reload` is unavailable for external widgets.

## Checklist

- [ ] correct host/helper available
- [ ] discovery directory or override set
- [ ] unique widget name
- [ ] state and draw list valid JSON
- [ ] no non-JSON stdout
- [ ] timeouts acceptable
- [ ] layout references the name
- [ ] docs updated
