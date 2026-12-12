# extensions - server-style integrations

The `extensions` repository hosts extension implementations. The kernel
manages runtime `process_json_v1` extension addons that execute process
actions; server-style hosting (the former `xtop mcp` path) is not part of
the kernel.

## Workspace

```
extensions/
  Cargo.toml
  extensions/
    xtop-extension-mcp/    MCP server over JSON-RPC 2.0 stdio
  docs/
    architecture.md
    mcp-protocol.md
```

## Model

- An extension implements `Extension` from `xtop-extension-api`.
- `manifest()` declares identity and the server ids it provides.
- `run_server(server_id, ctx)` runs the server loop.
- The extension drives the kernel only through `ExtensionContext::tick` and
  `ExtensionContext::execute_plugin`.
- Domain behavior stays in plugins; extensions delegate through
  `execute_plugin`.

The kernel works fully without any extension.

## Current extension

`xtop-extension-mcp`:

- is a standalone legacy MCP server; the kernel no longer exposes `xtop mcp`
  or hosts server-style extensions;
- exposes the samurai plugin as 12 MCP tools;
- builds its tool table from the plugin's exported constants, so a rename
  breaks the build instead of breaking AI clients;
- maps plugins errors to JSON-RPC errors.

## Documents

- `architecture.md` - MCP extension structure and the samurai coupling.
- `mcp-protocol.md` - transport, methods, tool table, error mapping.
- `operations.md` - build, CI, adding an extension.

## Local CI

```
cd ~/repos/xtop-cli/extensions
./scripts/ci.sh
```

No GitHub workflows.
