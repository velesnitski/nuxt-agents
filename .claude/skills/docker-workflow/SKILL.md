---
name: docker-workflow
description: Docker + GitLab CI reference – CI stage map, image variants, local reproduction, Watchtower auto-deploy
user-invocable: false
---

# Docker & GitLab CI – Reference

Frontend devs don't deploy or run containers during normal work. Local dev is `bun run dev`, no Docker. This skill is for **troubleshooting CI failures** and **reproducing a failing build locally** when a pipeline is red.

## Deploy Model (important context)

**Watchtower auto-deploys.** Each server runs a `watchtower` container that polls every 30 seconds for new images tagged `:latest` and pulls + restarts automatically. There is no manual deploy step, no SSH, no `docker compose up`. The flow is:

```
code push → GitLab CI builds → pushes :latest to registry → Watchtower pulls → container restarts
```

Consequence: a merged MR on `main` reaches prod within ~30s–2min of the CI job completing, with no human in the loop. Rollback = revert the commit (or re-tag an older `:<sha>` as `:latest` via CI rerun).

## Image Variants

Built per branch via build args, pushed to a private registry (`$REGISTRY_URI` in CI):

| Image suffix | Purpose | Build args |
|---|---|---|
| `account-app-main` | Prod app, default variant | `VERSION=MAIN`, prod env-file |
| `account-app-ru` | Prod app, regional variant A | `VERSION=RU`, prod env-file |
| `account-app-ar` | Prod app, regional variant B | `VERSION=AR`, prod env-file |
| `account-nginx-main` / `-ru` / `-ar` | Per-variant nginx (different `server_name` list per variant) | `DOMAINS` |
| `account-dev-app-*`, `account-dev-nginx` | Dev variants | dev env-file |

Each build also tags `:$CI_COMMIT_SHORT_SHA` for traceability.

## CI Stages (see `.gitlab-ci.yml`)

```
nginx        (manual)   → rebuild nginx image for a variant
app          (auto)     → build app image per variant
unit tests   (auto)     → Vitest on feature branches + MRs to main/dev
DEV tests    (manual)   → Playwright against dev env
PROD tests   (manual)   → Playwright against prod env, after app builds
```

Trigger rules:
- **`main` branch** → auto-builds all three prod app images; nginx is manual
- **`dev` branch** → auto-builds all three dev app images; dev nginx is manual
- **Feature branches** → only `unit-tests` runs
- **MRs to `main`/`dev`** → `unit-tests` + `test-coverage`

## Dockerfile.app (how app images are built)

Two-stage build:
1. `FROM imbios/bun-node:<bun-node>-alpine AS build` – `bun install`, copy env file, `NUXT_VERSION=$VERSION bun run build` → produces `.output/`
2. `FROM node:<node>-alpine AS prod` – copies `.output/`, exposes 3000, runs `node .output/server/index.mjs`

Build args consumed:
- `VERSION` – `MAIN` | `RU` | `AR` (passed to `NUXT_VERSION` env, read by `appVersion` singleton)
- `ENV_FILE` – path to a `.env` written into the image before build

## Reproducing a Failing Build Locally

```bash
# Pull the env file CI uses (or copy .env from a known-good source)
# Then:
docker build \
  --build-arg ENV_FILE=.env \
  --build-arg VERSION=MAIN \
  -t account-app:local \
  -f ./docker/Dockerfile.app .

docker run -p 3000:3000 --env-file .env account-app:local
# → http://localhost:3000
```

If a pipeline fails at `build-*-app`:
1. Pull the job log via `mcp__gitlab__get_job_log`
2. Reproduce with the same `VERSION` + a matching env-file locally
3. Most common failures:
   - `bun install` failure → `bun.lock` drift or private registry unreachable
   - Build failure → TS / ESLint error introduced by the MR (run `bun run type-check` + `bun run lint` locally)
   - Missing env var → compare the env-file against `.env.example`

## Local Dev Compose (rarely needed)

`docker/dev/docker-compose.yml` pulls the pre-built dev images and runs all three dev variants + nginx behind a Watchtower. Only useful when you need to exercise the full three-variant layout locally, which is almost never during feature work. Regular dev stays on `bun run dev`.

## Prod Compose

`docker/prod/docker-compose.yml` runs one `nuxt-app` + one `nginx` + `watchtower`. Variant is selected by `APP_IMAGE` / `NGINX_IMAGE` / `DOMAINS` env vars. Owned by whoever set up the server; frontend devs shouldn't edit it.

## Working with GitLab via MCP

Use these tools to investigate before changing anything:
- `mcp__gitlab__list_pipelines` – recent pipelines for the branch
- `mcp__gitlab__get_pipeline` / `get_job_log` – drill into a failure
- `mcp__gitlab__retry_pipeline` / `cancel_pipeline` – only after confirming cause
- `mcp__gitlab__get_file_content` – read current CI/Dockerfile without cloning
- `mcp__gitlab__update_file` – land a CI or Dockerfile change via commit (**always confirm with the user first** – CI changes land straight on the branch)

## Common Failures & First Checks

| Symptom | First check |
|---|---|
| `build-*-app` fails on install | `bun.lock` in sync; registry reachable |
| `build-*-app` fails on build step | Run `bun run type-check` + `bun run lint` locally on the same SHA |
| `build-*-nginx` fails | `DOMAINS` build arg empty? Variant job triggered without DOMAINS? |
| Unit tests pass locally, fail in CI | Node/Bun version drift – CI uses images pinned in `.gitlab-ci.yml` |
| Playwright CI flakes randomly | Browser deps not installed – CI job runs `bunx playwright install chromium firefox --with-deps` |
| Allure step fails | `allure-results/` empty because tests errored out before reporting, or `allurectl` download failed |
| Deploy didn't happen after CI passed | Watchtower poll interval (~30s), or image wasn't tagged `:latest` (check the `.build-app` script) |

## What NOT to Do

- Never `docker push :latest` from a developer machine – CI owns that tag, and Watchtower will immediately roll it out
- Never `force-push` to `main` or `dev` – triggers prod builds
- Never edit `.gitlab-ci.yml` on a feature branch without testing on a throwaway branch first
- Never change `DOMAINS` build args or variant `VERSION` mappings without an ADR
- Never expose registry credentials, env-file contents, or Slack tokens in logs
