# Pin GitHub Actions to commit SHAs

## Functional summary

Clears the 2 Bastion SAST findings `github-actions-mutable-action-tag` (scan of
2026-11-24) on `.github/workflows/lint.yml`. SOC 2 test
`bastion-code-security-issues` (integration 7501) turns failing on 2026-12-24
while any high finding stays open in a vook-ai repo.

## Implementation details

- `actions/checkout@v4` → `@11d5960a326750d5838078e36cf38b85af677262 # v4`.
- `actions/setup-python@v5` → `@a26af69be951a213d495a4c3e4e4022e16d87065 # v5`.
- SHAs resolved 2026-12-04 with `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha`.
  Same major versions as before: no action upgrade, lint job unchanged.
- No Renovate config in this repo, so nothing bumps the SHAs. Bump by hand when
  a new major is wanted, keeping the `# vN` comment in step.

## Testing

- CI `Docs lint` runs on this PR with the pinned refs.
- After merge: `refresh-compliance-test` on config 7501, then
  `list-code-security-issues` (criticality `high`) lists no `api-docs` row.

## Behaviour change

none — CI config only; the published docs site is unchanged.
