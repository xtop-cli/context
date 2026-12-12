# xtop-cli

A cross-platform TUI system monitor written in Rust, built as a thin kernel
around a modular ecosystem.

- `xtop` - the application: ratatui interface, sinf providers, CLI and
  plugin hosting.
- `api` - shared contract crates: plugin, widget, extension and effect
  protocols plus the system data model.
- `widgets` - widget packs: one crate per renderer, plus a shared engine.
- `layouts` - data-driven JSONC layouts, seven modes and three detail
  presets; the legacy `xtop-layout` crate is not public API.
- `plugins` - samurai monitoring plugin, the WASM widget host source and
  the legacy external helper-process host.
- `extensions` - server-style integrations; the MCP server is standalone
  and not hosted by the kernel.
- `effects` - frame effects over the rendered buffer.
- `web` - the landing page and documentation site.

The ecosystem crates compile standalone against the published author
contracts where they use them; the kernel links none of them and keeps
internal contract copies. A plain kernel build requires no optional
ecosystem piece.

Start with the kernel documentation at
`https://github.com/xtop-cli/xtop` and the site at
`https://xtop-cli.github.io/web/`.

License: GPL-3.0-or-later.
