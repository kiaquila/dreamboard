# Spec 040: Miniflare Security Overrides

## Problem

The Wrangler update in PR #83 moves the transitive Miniflare parent from
`5.20261119.0-beta` to `5.20261129.0-beta`. The parent-qualified security
overrides still name the old parent, so a future lockfile regeneration could
stop enforcing the patched `sharp` and `undici` releases.

## Goal

Keep the existing Miniflare security remediations active for the exact parent
selected by Wrangler 4.170.0.

## Scope

- Retarget both parent-qualified overrides to Miniflare 5.20261129.0-beta.
- Keep `sharp@0.35.5` and `undici@7.30.2` unchanged.
- Regenerate the lockfile and update durable dependency documentation.
- Require local checks, OSV Scan, and AI Review to pass on the final PR head.

## Out of Scope

- Broadening either override beyond the exact Miniflare parent.
- Changing unrelated dependency or release-age policy.
