# Plan 040: Miniflare Security Overrides

1. Update the two pnpm override selectors to Miniflare 5.20261129.0-beta.
2. Regenerate `pnpm-lock.yaml` while preserving the patched `sharp`, `undici`,
   and `ws` resolutions.
3. Synchronize the durable dependency-security documentation.
4. Run the repository preflight and confirm the GitHub security and review
   gates pass on the final head SHA.
