# Keep Miniflare security overrides active

Dependabot PR #69 advances Wrangler to 4.152.0 and its exact Miniflare
dependency to 5.20261019.2-beta. The existing parent-qualified overrides name
the previous Miniflare release, so the lockfile falls back to vulnerable
`undici@7.29.1` and fails the required OSV scan.

Retarget both Miniflare selectors to the installed release and regenerate the
lockfile. Preserve `sharp@0.35.5`, `undici@7.30.1`, all other targeted security
overrides, and the seven-day release-age policy with its exact exceptions.

Finish within PR #69. Pass local preflight and GitHub required checks, obtain a
native Codex result for the final full HEAD SHA, resolve the fixed P1 thread,
then complete the required pre-merge wait and merge verification.

## Wrangler 4.156.1 update (PR #71)

Wrangler 4.156.1 selects Miniflare 5.20261101.0-beta. The lockfile already
resolves the reviewed versions of `sharp` and `undici`, but the overrides still
target the previous Miniflare release. Retarget both selectors and keep
`sharp@0.35.5`, `undici@7.30.1`, and the existing release-age exceptions.

## Wrangler 4.158.0 update (PR #74)

Wrangler 4.158.0 selects Miniflare 5.20261104.0-beta. Retarget both
parent-qualified selectors to that release so future lockfile regeneration
continues to enforce `sharp@0.35.5` and `undici@7.30.1`.

## Wrangler 4.162.0 update (PR #77)

Wrangler 4.162.0 selects Miniflare 5.20261113.0-beta. Retarget both
parent-qualified selectors to that release so subsequent lockfile regeneration
continues to enforce `sharp@0.35.5` and `undici@7.30.1`.

## Wrangler 4.166.0 update (PR #81)

Wrangler 4.166.0 selects Miniflare 5.20261119.0-beta. Retarget both
parent-qualified selectors to that release, preserve `sharp@0.35.5`, advance
the protected Undici edge to `undici@7.30.2`, and keep the exact release-age
exception and durable dependency graph synchronized with the lockfile.
