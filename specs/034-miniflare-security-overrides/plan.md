# Implementation plan

1. Rebase the Dependabot branch onto current protected main.
2. Retarget both Miniflare parent-qualified overrides and regenerate the lockfile.
3. Update the exact dependency graph in durable documentation and run local preflight plus a vulnerability scan.
4. Commit and push the scoped fix, then request one native Codex review for the new full HEAD SHA.
5. Reply to and resolve the fixed P1 thread, wait two minutes after the final merge-ready verification, then merge and verify the result.

## Wrangler 4.156.1 update (PR #71)

Retarget both selectors, regenerate the lockfile, and update the current
dependency versions in the supply-chain documentation. Verify the resolved
versions with a frozen install and run preflight before requesting a new review.

## Wrangler 4.158.0 update (PR #74)

Retarget the Miniflare selectors, regenerate the lockfile, and update the exact
protected dependency graph in durable documentation. Run the full local CI,
then complete exact-head GitHub checks and native Codex review before merge.

## Wrangler 4.162.0 update (PR #77)

Rebase onto protected main, retarget the Miniflare selectors, regenerate the
lockfile, and update the exact protected dependency graph in durable
documentation. Run frozen install and full preflight, then complete exact-head
GitHub checks and native Codex review before merge.

## Wrangler 4.166.0 update (PR #81)

Merge protected main into the Dependabot branch, retarget the Miniflare
selectors, update the Undici pin and exact release-age exception, and
regenerate the lockfile. Verify the resolved dependency graph with a frozen
install and full local CI, then complete exact-head GitHub checks and native
Codex review before the required pre-merge wait.
