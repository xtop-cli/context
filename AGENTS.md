# AGENTS.md

Operating instructions for AI coding agents working with the `xtop-cli`
ecosystem and this context repository.

## Precedence

1. The upstream repository being changed is authoritative.
2. The contracts in `api/` are authoritative for every type that crosses a
   repository boundary: the protocol-only `xtop-addon-api` and
   `xtop-layer-api` (`0.0.1`) linked by the kernel, and the frozen legacy
   `0.1.1` author SDKs. The kernel's internal interfaces under
   `core/plugins/runtime` and `core/pack` are kernel-internal, not public
   contracts.
3. This context repository is derived documentation. It explains and
   indexes; it does not override source code.
4. If code and documentation disagree, stop, verify against the code, and
   correct the documentation rather than silently following the stale text.

## Ground rules

- Work in English. The only non-English content in the ecosystem is the
  Spanish documentation mirror under `web/i18n/es/docs/` and some historical
  changelog entries.
- Do not add emojis to code, documentation, commit messages or issue text
  unless a human explicitly requests them.
- Never write secrets, tokens, SSH keys, credentials, personal email
  addresses or absolute local paths into this context repository.
- Do not invent facts. Every architectural claim must be traceable to a
  file, doc or command in an upstream repository.
- Do not add speculative API surface. The ecosystem deliberately grows
  contracts only when a real consumer exists.
- Respect the version policy: the kernel source is `xtop-cli 0.1.3`
  locally (latest published `0.1.2`); `xtop-addon-api` and `xtop-layer-api`
  are `0.0.1`, published on crates.io (2026-12-30), and linked by the kernel;
  the four legacy api author crates stay at `0.1.1`; layer repos are `0.0.1`
  (source-only, no prebuilt binaries yet); `xtop-layout` and ecosystem
  implementations are unpublished. Do not bump versions or publish anything
  unless the human explicitly requests a release.
- CI is being introduced gradually. The Rust repositories keep local CI as
  their gate (`scripts/ci.sh`); do not add a new workflow without an
  explicit decision. Current intentional workflows: `xtop` has the
  roadmap-to-issues sync and a tag-triggered `release.yml`; `web` has the
  Pages deployment workflow.
- Do not commit generated build output, `Cargo.lock` files in library
  workspaces, `node_modules`, `target/`, `pkg/` or `out/`.

## Checkout assumptions

The repositories are siblings:

```
~/repos/xtop-cli/
  api/  effects/  extensions/  layouts/  plugins/  web/  widgets/  xtop/
  context/
```

All commands must use this layout. If a checkout differs, state the actual
layout explicitly instead of hardcoding it into documentation.

## Repository ownership map

| Area | Repository | Contract dependency |
|---|---|---|
| Shared model, addon/widget wire protocol, layer protocol and provider bridge | `api` (`xtop-addon-api`, `xtop-layer-api` 0.0.1) | none |
| Legacy author SDKs (plugin/widget/effect/extension) | `api` (0.1.1) | none |
| Kernel application, CLI, providers, state, theme, UI engine, addon/layer hosting | `xtop` | `xtop-addon-api`, `xtop-layer-api` (0.0.1) |
| Widget renderers (legacy) | `widgets` | legacy `api` `0.1.1` |
| Layout model and loader | `layouts` | none |
| Legacy plugin implementations, guest SDK/contract | `plugins` | legacy `api` `0.1.1` |
| Server-style extensions | `extensions` | `api`; the standalone legacy MCP crate also compiles against samurai constants |
| Frame effects (legacy) | `effects` | legacy `api` `0.1.1` |
| Site, docs mirror, search | `web` | none at compile time |

## Required reading per task

- Kernel work: `xtop/README.md`, `xtop/architecture.md`,
  `xtop/operations.md`, and the relevant module doc.
- Contract change: `api/architecture.md`, the affected contract document,
  `api/changes.md`, and `conventions.md`.
- Widget work: `widgets/architecture.md`, `widgets/widget-reference.md`,
  `widgets/authoring.md`, `api/widget-contract.md`.
- Layout work: `layouts/schema.md`, `layouts/authoring.md`,
  `layouts/defaults.md`.
- Plugin or runtime widget work: `plugins/architecture.md`,
  `plugins/runtime-widgets.md`, `plugins/wasm-widgets.md`,
  `plugins/external-widgets.md`.
- MCP work: `extensions/mcp-protocol.md`, `extensions/architecture.md`.
- Effect work: `effects/architecture.md`, `effects/catalog.md`,
  `effects/authoring.md`.
- Web work: `web/architecture.md`, `web/content.md`, `web/operations.md`.
- Release or packaging work: `xtop/operations.md`, `workflows.md`,
  `resources/skills/release-core.md`.

## Change procedure

1. Confirm the current state of the affected repository:
   `git -C ~/repos/xtop-cli/<repo> status`, `git log -1`.
2. Read the relevant context documents and the upstream source.
3. If the change crosses repositories, start with `api`. Temporary path
   dependencies or `[patch]` sections are allowed during development, but
   every manifest must be restored to its committed form before anything is
   pushed: the kernel links the two protocol APIs from crates.io (`0.0.1`),
   and consumers use the published or remaining legacy deps.
4. Implement the smallest complete change. Match existing style, module
   boundaries and documentation tone.
5. Run the repository's local CI. Never claim a check passed without
   running it.
6. Update this context repository when the change alters documented
   behavior.
7. Report exactly what changed, what was verified and what remains
   unverified.

## Verification commands

```
# API contracts
cd ~/repos/xtop-cli/api && ./scripts/ci.sh

# Kernel
cd ~/repos/xtop-cli/xtop && ./scripts/ci.sh
cd ~/repos/xtop-cli/xtop && ./scripts/audit.sh

# Widgets
cd ~/repos/xtop-cli/widgets && ./scripts/ci.sh

# Layouts
cd ~/repos/xtop-cli/layouts && ./scripts/ci.sh

# Plugins (default stages)
cd ~/repos/xtop-cli/plugins && ./scripts/ci.sh

# Plugins runtime host stages (extra toolchains)
cd ~/repos/xtop-cli/plugins && ./scripts/ci.sh wasm
cd ~/repos/xtop-cli/plugins && ./scripts/ci.sh external

# Extensions
cd ~/repos/xtop-cli/extensions && ./scripts/ci.sh

# Effects
cd ~/repos/xtop-cli/effects && ./scripts/ci.sh

# Web
cd ~/repos/xtop-cli/web && npm ci && npm run build
```

## Forbidden actions

- Editing or deleting upstream history.
- Force pushing any repository.
- Committing generated `target/`, `pkg/`, `out/` or `node_modules/` trees.
- Adding a dependency that violates the ecosystem dependency policy
  (`conventions.md`).
- Copying the implementation of a contract type into a consumer.
- Reporting a warning or a skipped check as a pass.
- Adding personal data or machine-specific paths to documentation.

## Output expectations

When a task completes, report:

- repositories and files touched;
- contract or behavior changes;
- commands executed and their result;
- follow-up work that remains, if any.

Keep the report short and factual. Do not include speculative roadmap items
as if they were implemented.
