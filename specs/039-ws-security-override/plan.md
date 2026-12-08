# Plan 039: ws Security Override

1. Add a repository-wide pnpm override for `ws@8.23.0`.
2. Add the exact version to `minimumReleaseAgeExclude`.
3. Regenerate `pnpm-lock.yaml` and verify that `ws@8.21.0` is absent.
4. Record the exception in the durable dependency-security documentation.
5. Run the repository preflight and confirm the GitHub security and review
   gates pass on the final head SHA.
