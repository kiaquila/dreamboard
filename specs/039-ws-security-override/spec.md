# Spec 039: ws Security Override

## Problem

OSV reports GHSA-37g9-w4hg-h9qr against the transitive `ws@8.21.0` release in
the repository lockfile. The advisory is fixed in `ws@8.23.0`, but the normal
seven-day release-age policy can delay that security update.

## Goal

Keep the dependency graph free of the known `ws` vulnerability without
weakening the repository-wide release-age policy.

## Scope

- Pin transitive `ws` resolutions to `8.23.0` through a pnpm override.
- Exempt only `ws@8.23.0` from the seven-day release-age hold.
- Regenerate the lockfile and document the security exception.
- Require local checks, OSV Scan, and AI Review to pass on the final PR head.

## Out of Scope

- Changing direct dependency versions unrelated to the active Dependabot PR.
- Adding a broad release-age exception for all `ws` versions.
