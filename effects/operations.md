# Effect operations

## Local CI

```
cd ~/repos/xtop-cli/effects
./scripts/ci.sh
./scripts/ci.sh fmt
./scripts/ci.sh clippy
./scripts/ci.sh check
./scripts/ci.sh test
```

No GitHub workflow exists in this repository.

## Development notes

- The workspace ignores `Cargo.lock` by design.
- During local multi-repo development the effect contract may be pointed at
  `../api/crates/effect-api` temporarily; restore the floating git form
  before pushing.
- Effects are tested with synthetic buffers; no terminal is required.

## Adding an effect addon

1. Follow `authoring.md`.
2. Add the crate to the workspace.
3. Package it as a runtime `process_json_v1` effect addon with a
   `manifest.json` and an entrypoint.
4. Install it with `xtop effect install <path|git-url>` (or `--binary
   --manifest`).
5. Select it through the `effect` config key.
6. Document the accepted value in `xtop/configuration.md` and the kernel
   docs.
7. Update `effects/catalog.md`, the README table and this context.

## Compatibility

- The effect contract has no registration type; the kernel keeps an internal
  copy for its runtime addon bridge and does not link the contract crate.
- Contract changes must remain source compatible for existing effects or be
  recorded as breaking changes in `api/changes.md`.
- Effects must remain deterministic and must not depend on frame pacing.

## Release checklist

- CI passes across the workspace;
- the fade window and determinism tests pass;
- the runtime addon manifest and `frame` protocol are documented;
- the config key is documented;
- the catalog and README are current.
