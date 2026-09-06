# Disabled GitHub Actions workflows

CI/CD is intentionally disabled in this fork.

GitHub only picks up workflow files from `.github/workflows/`, so the workflows
that came with the upstream repository were moved here instead of being deleted.
Nothing in this directory runs: no push, pull request, schedule, or manual
`workflow_dispatch` trigger is registered for these files.

Disabled workflows:

- `deploy.yml` — image build and push to ghcr.io
- `deploy.yml.org` — upstream's older deploy workflow (kept for reference)
- `lint.yaml` — pre-commit hooks via nix
- `test_build.yaml` — test image build on pull requests
- `update-flakes.yaml` — weekly `flake.lock` update PRs

## Re-enabling

Move the file(s) back, e.g.:

```bash
mkdir -p .github/workflows
git mv .github/workflows-disabled/lint.yaml .github/workflows/
```
