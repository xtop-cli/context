# effects - frame effects

The `effects` repository hosts frame effects for the kernel. An effect
receives the fully rendered ratatui buffer plus the time since it started,
and rewrites the buffer in place before the terminal flush.

Effects implement `xtop-effect-api` from the `api` repository.

## Workspace

```
effects/
  Cargo.toml
  xtop-effect-fade/    fade-in from black over 500 ms
  docs/
    effects.md         catalog
    write-effect.md    authoring guide
```

Each effect lives in its own `xtop-effect-<name>/` crate. Shared helpers
would live in an `effects-lib/` crate, created only when two effects actually
share code.

## Current effect

| Crate | Manifest id | Behavior |
|---|---|---|
| `xtop-effect-fade` | `fade` | fades a rendered frame in from black over 500 ms, deterministic, zero configuration |

## Kernel integration

The kernel has no `effects` feature and does not link `xtop-effect-fade` or
`xtop-effect-api`. The `effect` config key selects an installed runtime
`process_json_v1` effect addon; the TUI sends one `frame` request per
rendered frame and applies the returned patch. The fade crate remains a
standalone reference implementation against the published contract.

## Documents

- `architecture.md` - contract and workspace layout.
- `catalog.md` - exact fade semantics.
- `authoring.md` - writing, testing and landing an effect.
- `operations.md` - local CI and release notes.

## Local CI

```
cd ~/repos/xtop-cli/effects
./scripts/ci.sh
```

No GitHub workflows.
