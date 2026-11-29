# Release Runbook

## Source Of Truth

- The application source repository owns application code, image publication, and the canonical release handoff contract.
- This public repository owns the runtime deployment payload: `docker-compose.prod.yml`, mounted nginx config files, host-path directory placeholders under `data/`, and protected public release tags that follow `vMAJOR.MINOR.PATCH`.
- Release tags must be created from protected `main` through the `Create Release Tag` workflow. Older `public-deploy-vX.Y.Z` tags may exist in repository history, but the protected release harness uses `v*` tags.

## What A Release Updates

1. Runtime image references for backend, frontend, and migration services in `docker-compose.prod.yml`.
2. The deploy payload files in this repository.
3. Release metadata such as `release-manifest.json`, `deployment/release-trigger.txt`, and `releases/<tag>.json`.

After the update PR lands on `main`, create a protected `v*` tag and wait for
`Verify Release Tag` to pass. The Git tag identifies the reviewed deployment
bundle, and the checked-in `releases/<tag>.json` record identifies the app
release in that bundle.

## Validation

Validate the deploy payload before rollout:

```bash
docker compose --env-file .env -f docker-compose.prod.yml config
./scripts/validate-nginx.sh
```

HTTPS validation depends on readable nginx TLS files. For CI and local dry-runs,
generate `.hustleops/ci.env` with `scripts/make-ci-env.mjs`; it writes
deterministic test cert fixtures under `.hustleops/nginx/certs/`.

## Persistence Layout

- `data/postgres/` stores HustleOps PostgreSQL data on the host; Postgres 18 keeps the active cluster under `data/postgres/18/docker/`.
- `data/n8n/postgres/` stores n8n PostgreSQL data on the host; Postgres 18 keeps the active cluster under `data/n8n/postgres/18/docker/`.
- `data/uploads/` stores backend uploads, screenshots, and chat files on the host; `deploy.sh` prepares it for the backend container user before core services start.
- Redis, OpenSearch, n8n state, n8n PostgreSQL, and n8n Redis use host bind mounts under `data/`.
- If PostgreSQL cluster files exist directly under `data/postgres/`, `data/postgres/pgdata/`, or `data/n8n/postgres/`, stop and migrate or upgrade them before starting the Postgres 18 services.

## Rollback

- Roll back to a prior release by restoring the earlier `docker-compose.prod.yml` image references and release metadata.
- Use the previous deploy bundle's protected Git tag and the app release record under `releases/` in that checkout.
- Re-run validation before bringing the stack back up.
- Do not move or delete existing release tags. Rollbacks should create a new reviewed repository state and release tag when history needs to change.
