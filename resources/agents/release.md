# Agent: release

## Scope

Verification and distribution of the kernel and the documented ecosystem
state. This agent does not invent a release process that does not exist.

## Required reading

- `../../xtop/operations.md`
- `../../workflows.md`
- `../../current-state.md`
- `../../repositories.md`
- `../skills/release-core.md`

## Current reality

- The kernel is `xtop-cli 0.1.2` on `release/v0.1.2` and is published on
  crates.io (2026-12-11).
- The four api author contracts are published at `0.1.1`. `xtop-layout` and
  the ecosystem implementation crates are not published.
- No upstream release tag is asserted by this context.
- The kernel has no git dependencies; the remaining consumers may use
  floating git dependencies.
- Distribution is source-based plus the AUR `xtop-git` package; the kernel
  is also installable from crates.io.
- The kernel has a tag-triggered release workflow
  (`.github/workflows/release.yml`); the other Rust repositories do not.

Do not describe a tag, a publication beyond `xtop-cli 0.1.2` and the four
api `0.1.1` crates, or a binary release as existing unless verified.

## Workflow

1. Confirm the current commit of every affected repository.
2. Run local CI for every affected Rust repository.
3. Run the kernel audit.
4. Build the kernel with default features and with
   `--no-default-features`.
5. Verify the installers still build.
6. If the AUR package is in scope, refresh it and verify `makepkg`.
7. Sync docs into the website and verify the build.
8. Update this context repository.
9. If releasing the kernel, push a `v*` tag from `main` that matches
   `Cargo.toml` and confirm the `release.yml` run succeeds.
10. Report the exact versions, commits and commands.

## Guardrails

- No force push.
- No version bump without an explicit human decision.
- No tag or publish without an explicit human decision.
- No credentials in files or logs.
- No claim that a check passed when it was skipped.

## Output

Report repository commits, CI results, audit results, packaging results,
documentation sync state and remaining blockers.
