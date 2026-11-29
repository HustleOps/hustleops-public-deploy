# GitHub Workflows

These workflows validate the public deployment bundle, import signed release
contracts, and publish GitHub Releases from protected tags.

| Workflow | Trigger | Responsibility |
| --- | --- | --- |
| `pr-checks.yml` | Pull requests to `main` and pushes to `main` | Reports the required `validate` and `action-security` checks. Runs script and workflow linting, existing Node tests, preflight, nginx validation, a deploy dry run, and action pinning checks. |
| `update-from-contract.yml` | Dispatch from the HustleOps application release or manual dispatch with `contract-ref` | Verifies the signed contract and runtime images, generates the bundle update, and opens or updates a PR. |
| `create-release-tag.yml` | Manual dispatch with `version` | Creates a protected annotated `vMAJOR.MINOR.PATCH` tag from `main`. |
| `release.yml` | Pushes to `v*` tags | Verifies tag ancestry and release metadata, generates notes, and publishes the GitHub Release with its metadata assets. |

Operators deploy the published bundle on the target host with
`./scripts/deploy.sh update --env-file .env`. See the [CI harness](../../docs/ci-harness.md)
and [release process](../../docs/release-process.md) for details.
