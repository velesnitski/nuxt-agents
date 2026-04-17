# Nuxt Team Agent System

Multi-agent system for a Nuxt 4 / Vue 3 / TypeScript frontend (Pinia, vee-validate+zod, PrimeVue, @nuxtjs/i18n, Vitest, Playwright, Docker + GitLab CI).

This configuration is project-specific, not a generic template. Skills encode real patterns (API factory with `{response, error}` tuples, three-variant build via resolvers, Vitest `environment: 'nuxt'`, `data-test-id`, strict ESLint rules). See [ADR 003](docs/adr/003-project-specific-not-generic.md).

## Default Behavior

Always use the `router` agent to handle user tasks. Do not work on tasks directly – dispatch everything via Router. The Router will classify the task and chain the right specialist agents.

## Quick Start

Just describe your task naturally:

```
> Add a cancel-subscription button to the cabinet page
```

The Router will classify it, pick the workflow, and dispatch to the right agents.

## Agents

| Agent | Model | Role |
|-------|-------|------|
| `router` | haiku | Task dispatcher and orchestrator |
| `frontend-dev` | opus | Pages, components, composables, stores, API client, CI troubleshooting |
| `i18n` | sonnet | Locale files, translation keys, RTL, pluralization |
| `qa` | haiku | Vitest unit tests + Playwright e2e |

Deploy is automated – GitLab CI builds images, Watchtower on each server auto-pulls `:latest` every ~30s. No ops agent. CI/build troubleshooting lives in Frontend Dev via the `docker-workflow` skill. See [ADR 004](docs/adr/004-no-ops-agent-watchtower-autodeploys.md).

## Routing Paths

- **Complex** (new page/feature): Frontend Dev → i18n → QA → User review → merge → auto-deploy
- **Simple** (bug fix): Frontend Dev → QA → User review → merge → auto-deploy
- **i18n-only** (translations, RTL): i18n → User confirmation
- **CI/build failure**: Frontend Dev (with `docker-workflow` skill)
- **Infra touchpoint** (Dockerfile / nginx / `.gitlab-ci.yml`): Frontend Dev proposes + ADR, user confirms
- **Investigation**: routed to the most relevant agent, escalated if needed

## Task State Files

Each task creates `.tasks/YYMMDD-HHMM-slug.md` – agents append their sections sequentially. This preserves original outputs and avoids information loss.

## Rules

- Destructive operations require explicit user confirmation
- User reviews code before merge (merge triggers auto-deploy via Watchtower)
- Agents stay within their scope – see "What you do NOT do" in each agent
- Every architectural decision must include an ADR in `docs/adr/`
- All bash commands use `rtk` proxy when available for token savings
- Infra touchpoints (Dockerfile, nginx, `.gitlab-ci.yml`) require user confirmation and an ADR – they affect deploy behavior for everyone

## Skills

| Skill | Used by | Purpose |
|-------|---------|---------|
| `work-conventions` | all agents | Git, code style, ADR, sensitive data rules, husky |
| `nuxt-stack` | frontend-dev | Nuxt 4 / Vue 3 / TS structure, modules, middleware + plugin inventory, enums, analytics |
| `vue-components` | frontend-dev | SFC block order, strict ESLint rules, PrimeVue, SCSS/RTL, forms, `data-test-id` |
| `pinia-state` | frontend-dev | Store patterns, setup syntax, testing |
| `api-client` | frontend-dev | `fetchInstance` + `apiClient` + per-domain modules + `{response,error}` tuples |
| `multi-variant-build` | frontend-dev | Three-variant (main/ru/ar) resolver pattern, `NUXT_VERSION` switch |
| `docker-workflow` | frontend-dev | CI stage map, Watchtower auto-deploy, local build reproduction |
| `testing-strategy` | frontend-dev, qa | Vitest `environment: 'nuxt'`, `mountSuspended`, real setup mocks |
| `playwright-e2e` | qa | Rich fixture pattern, pre-navigated pages, mocks, mail flows, locale×browser matrix |
| `i18n-workflow` | i18n | JSON-per-feature layout, 21-locale parity, placeholders, plurals, RTL |
| `adr-documentation` | all agents | When and how to write ADRs |

## Build Variants

Three production app images are built from `main`: `MAIN` (English), `RU` (Russian), `AR` (Arabic), each with a matching nginx image. Dev variants build from `dev`. See `skills/docker-workflow` for details.

## Adapting to a different project

Because this config is tightly coupled (see ADR 003), adoption elsewhere requires substantive editing – see the README's "Using this as a starting point for your own Nuxt project" section. Do not expect drop-in reuse.
