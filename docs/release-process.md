# Release Process

This repository uses protected `main` plus protected `vMAJOR.MINOR.PATCH` release tags to keep unchecked code out of releases. The expected path is:

```text
feature branch -> pull request -> required CI checks -> merge to protected main -> create v* tag -> verify and publish the release
```

## Standard Release Flow

1. Open a pull request into `main`.
2. Wait for required checks, including `validate` and `action-security`.
3. Merge only after the branch is up to date with `main` and satisfies the active `Protect main` ruleset.
4. Create the release tag with the `Create Release Tag` workflow.
5. The tag-triggered `Release` workflow verifies that the tag commit is reachable from `origin/main`, validates release metadata, builds release notes, and publishes the GitHub Release automatically.

## Creating A Release Tag

Use GitHub Actions, not a local shell:

1. Open Actions.
2. Run `Create Release Tag`.
3. Enter a version such as `v1.2.3`.
4. The workflow checks out `main`, rejects an existing tag, creates an annotated tag, and pushes it.

The version must match `vMAJOR.MINOR.PATCH`. The release workflow also validates the checked-in release metadata before publishing release assets.

The workflow checks out `main` with persisted credentials disabled, refuses to overwrite any local or remote tag, creates an annotated tag, and pushes it with the release GitHub App token. Configure `RELEASE_APP_CLIENT_ID` with the release GitHub App Client ID and `RELEASE_APP_PRIVATE_KEY`, then allow that App to create protected `v*` tags in the tag ruleset bypass list.

## Why Local Tag Pushes Are Forbidden

A local tag can be created from an unchecked feature branch. Without verification, that tag could trigger a production release without PR review, required checks, or CODEOWNERS approval. The release workflow blocks this by resolving the pushed tag and requiring the tag commit to be an ancestor of `origin/main`.

## Release Verification

The `publish-release` job runs `scripts/ci/verify-release-tag-from-main.sh` from `origin/main`. The script validates the tag and checks whether its commit is reachable from `origin/main`.

```text
tag commit reachable from origin/main -> release may continue
tag commit not reachable from origin/main -> release fails immediately
```

The job confirms that the verified tag points to the checked-out commit, validates the release metadata, and generates the notes. It then obtains a release GitHub App token to publish the release and its assets.

## Production Deployment

Run the deployment on the target host after pulling a published bundle. The command uses the host's existing `.env` file.

```bash
./scripts/deploy.sh update --env-file .env
```

## Rollback Considerations

Roll back by selecting a previously reviewed and protected release record, restoring the matching release metadata and `docker-compose.prod.yml` runtime image references, validating the deploy bundle, and creating a new reviewed release if needed. Do not move old release tags. Immutable tags are audit records; a rollback should create a new reviewed state rather than rewriting history.

## Forbidden Release Paths

- direct push to main
- manual release tag from unchecked branch
- moving existing release tag
- deleting release tag
- deploying an unreviewed bundle
- publishing before release tag and metadata validation succeed
