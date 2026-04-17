---
name: docker-workflow
description: Docker build, GitLab CI pipelines, container registry, multi-variant (main/ru/ar) deploys
user-invocable: false
---

# Docker & GitLab CI Workflow

## Images

The registry path is defined in CI via `$REGISTRY_URI`. Image names follow a per-variant convention:

| Image suffix | Purpose | Source |
|---|---|---|
| `account-app-main` | Prod app, default variant | `docker/Dockerfile.app`, VERSION=MAIN |
| `account-app-ru` | Prod app, regional variant A | `docker/Dockerfile.app`, VERSION=RU |
| `account-app-ar` | Prod app, regional variant B | `docker/Dockerfile.app`, VERSION=AR |
| `account-nginx-main` | Prod nginx, default domains | `nginx/prod/Dockerfile.nginx`, DOMAINS |
| `account-nginx-ru` | Prod nginx, variant A domains | same, DOMAINS |
| `account-nginx-ar` | Prod nginx, variant B domains | same, DOMAINS |
| `account-dev-app-*` | Dev app variants | VERSION=MAIN/RU/AR + dev env-file |
| `account-dev-nginx` | Dev nginx | `nginx/dev/Dockerfile.nginx` |

Each build also tags `:latest` and `:$CI_COMMIT_SHORT_SHA`. Rollback should target the SHA tag.

## App Dockerfile

`docker/Dockerfile.app` consumes two build args:
- `ENV_FILE` – path to a `.env` written into the image
- `VERSION` – `MAIN` | `RU` | `AR` (toggles `appVersion` resolver in `nuxt.config.ts`)

CI writes the `.env` from the appropriate masked GitLab variable (prod or dev) before building:
```yaml
- cat $ENV > .env
- docker build --build-arg ENV_FILE=.env --build-arg VERSION=$VERSION ...
```

## Nginx Dockerfile

`nginx/prod/Dockerfile.nginx` consumes:
- `DOMAINS` – space-separated list of `server_name` values (per variant, see `.gitlab-ci.yml` for exact lists)

Never edit the domain list without product owner sign-off – the RU list intentionally contains many mirror domains.

## Pipeline Stages

```
nginx        (manual)   → builds nginx image for a variant
app          (auto)     → builds app image per variant, multi-job
unit tests   (auto)     → Vitest on feature branches + MRs to main/dev
DEV tests    (manual)   → Playwright against dev env
PROD tests   (manual)   → Playwright against prod env, after app builds
```

Trigger rules:
- `main` branch → builds all three prod app images automatically; nginx is manual
- `dev` branch → builds all three dev app images automatically; dev nginx is manual
- Feature branches → only `unit-tests`
- MRs to `main`/`dev` → `unit-tests` + `test-coverage`

## Local Builds

```bash
# App
docker build \
  --build-arg ENV_FILE=.env \
  --build-arg VERSION=MAIN \
  -t account-app:local \
  -f ./docker/Dockerfile.app .

docker run -p 3000:3000 --env-file .env account-app:local

# Nginx (prod variant)
docker build \
  --build-arg DOMAINS="account.example.com account.example.net" \
  -t account-nginx:local \
  -f ./nginx/prod/Dockerfile.nginx ./nginx

# Nginx (dev)
docker build -t account-dev-nginx:local -f ./nginx/dev/Dockerfile.nginx ./nginx

# dev docker-compose
docker compose -f docker/dev/docker-compose.yml up --build
```

## Registry (manual only, CI owns pushes)

```bash
docker login "$REGISTRY_URI"
# CI logs in via $REGISTRY_PASS + $REGISTRY_USER set from masked GitLab variables
```

Never push `:latest` from a developer machine – CI owns it. Pushing a broken `:latest` causes prod to pick up the bad image on next pull.

## Post-Deploy Checks

```bash
# Health (replace host with env target)
curl -sI https://<host>/ | head -n 1

# Runtime error surface
# → check browser console via Playwright smoke run
bunx playwright test --project=Chromium-en --grep @smoke
```

## Rollback

1. Identify last known-good SHA (`mcp__gitlab__list_commits` on the target branch)
2. Re-tag the image: `docker tag <path>:<good-sha> <path>:latest && docker push <path>:latest`
3. Or, if infra uses a deploy tool, point it at the old SHA tag
4. Trigger the nginx job if nginx config changed
5. Run a smoke Playwright suite against the restored env

## Working with GitLab via MCP

Use these tools before shelling out:
- `mcp__gitlab__list_pipelines` – recent pipeline status for the branch
- `mcp__gitlab__get_pipeline` / `get_job_log` – drill into failures
- `mcp__gitlab__retry_pipeline` / `cancel_pipeline` – only after confirming cause
- `mcp__gitlab__get_file_content` – read current `.gitlab-ci.yml` or any file
- `mcp__gitlab__update_file` – land a CI change via commit (requires user confirmation)

## Common Failures

| Symptom | First check |
|---|---|
| App image build fails on `bun install` | `.nvmrc`, `bun.lock` drift, or private registry token |
| App image builds but starts 500 | Wrong `$ENV_*` variable selected, or VERSION mismatch |
| Nginx image 404s on a domain | Domain missing from `DOMAINS` build-arg |
| Playwright CI flakes randomly | Browser not installed with deps – `bunx playwright install --with-deps` |
| Allure step fails | `allurectl` download failed, or `allure-results/` empty because tests errored out before reporting |
