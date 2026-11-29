# Release Process

This repository uses protected `main` plus protected `vMAJOR.MINOR.PATCH` release tags to keep unchecked code out of releases. The expected path is:

```text
feature branch -> pull request -> required CI checks -> merge to protected main -> create v* tag -> verify the tag and deployment metadata
```

## Standard Release Flow

1. Open a pull request into `main`.
2. Wait for required checks, including `validate` and `action-security`.
3. Merge only after the branch is up to date with `main` and satisfies the active `Protect main` ruleset.
4. Create the release tag with the `Create Release Tag` workflow.
5. Wait for the tag-triggered `Verify Release Tag` workflow to pass before deploying the bundle.

## Creating A Release Tag

Use GitHub Actions, not a local shell:

1. Open Actions.
2. Run `Create Release Tag`.
3. Enter a version such as `v1.2.3`.
4. The workflow checks out `main`, rejects an existing tag, creates an annotated tag, and pushes it.

The deploy tag must match `vMAJOR.MINOR.PATCH` and identifies the exact bundle revision. The app version in `release-manifest.json` identifies the images in that bundle.

The workflow checks out `main` with persisted credentials disabled, refuses to overwrite any local or remote tag, creates an annotated tag, and pushes it with the release GitHub App token. Configure `RELEASE_APP_CLIENT_ID` with the release GitHub App Client ID and `RELEASE_APP_PRIVATE_KEY`, then allow that App to create protected `v*` tags in the tag ruleset bypass list.

## Why Local Tag Pushes Are Forbidden

A local tag can point to an unchecked feature branch. The tag ruleset restricts who can create deploy tags, and verification requires the tagged commit to be reachable from `origin/main`.

## Release Verification

The `verify-release-tag` job runs `scripts/ci/verify-release-tag-from-main.sh` from `origin/main`. It checks whether the tag commit is reachable from `origin/main`, confirms it matches the checked-out commit, and validates the checked-in deployment metadata.

## Production Deployment

In your existing clone on the target host, fetch tags and check out the verified bundle. Replace `v1.2.3` with your chosen deploy tag. The update uses the host's existing `.env` file.

```bash
git fetch --tags origin
git switch --detach v1.2.3
./scripts/deploy.sh update --env-file .env
```

## Rollback Considerations

Select a previously verified deploy tag and confirm database compatibility before rolling back. The tagged checkout contains the matching deployment metadata and `docker-compose.prod.yml` image references. Run preflight checks before restarting services. If the rollback requires a different bundle, review the change on `main` and create a new deploy tag. Existing tags serve as audit records.

## Forbidden Release Paths

- direct push to main
- manual release tag from unchecked branch
- moving existing release tag
- deleting release tag
- deploying an unreviewed bundle
- deploying before tag and metadata validation succeed
