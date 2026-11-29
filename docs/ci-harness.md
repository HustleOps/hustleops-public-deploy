# CI Harness

## Pull Request Checks

`.github/workflows/pr-checks.yml` runs on pull requests to `main` and pushes to `main`. GitHub requires both jobs before a pull request can merge.

- `validate` lints workflow and shell files, checks the contract updater syntax, and runs the existing Node tests. It generates the CI env and reuses `scripts/preflight.sh` to validate release metadata and render the core, migration, bootstrap, and ancillary Compose configurations. It also checks both nginx configs and runs `deploy.sh update --dry-run`.
- `action-security` runs `scripts/ci/check-actions-pinning.sh` to enforce full commit SHAs for external GitHub Actions.

## Release Contract Updates

The main app dispatches `.github/workflows/update-from-contract.yml` after publishing its signed release contract. Maintainers can also dispatch it with a `contract-ref` input. The workflow resolves the contract digest, verifies the contract signature and its issuer and workflow identity, applies the contract, and verifies the runtime image signatures. A generated update PR runs the standard branch checks.

## Release Tag Creation and Publication

`.github/workflows/create-release-tag.yml` checks out `main`, validates the `version` input, rejects an existing tag, and pushes an annotated `vMAJOR.MINOR.PATCH` tag with the release GitHub App token.

The tag push triggers `.github/workflows/release.yml`. The `publish-release` job runs the tag verification script from `origin/main`, confirms the tag points to the checked-out commit, validates metadata, builds release notes, and publishes the GitHub Release with its metadata assets.

## GitHub App Credentials

The workflow-scoped `GITHUB_TOKEN` has `contents: read`. Set `RELEASE_APP_CLIENT_ID` as a repository or organization variable and `RELEASE_APP_PRIVATE_KEY` as a secret for the release GitHub App. The App needs `contents: write` to push tags and automation branches and publish releases. It also needs `pull requests: write` to open and update the contract PRs.

## Inspecting Rulesets

Use the GitHub CLI to inspect the active repository rulesets.

```bash
gh api repos/HustleOps/hustleops-public-deploy/rulesets --jq '.[] | {name, target, enforcement}'
```
