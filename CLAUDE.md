# Nuxt Team Agent System

Multi-agent system for a Nuxt 4 / Vue 3 / TypeScript frontend (Pinia, vee-validate+zod, PrimeVue, @nuxtjs/i18n, Vitest, Playwright, Docker + GitLab CI).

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
| `frontend-dev` | opus | Pages, components, composables, stores, API client |
| `i18n` | sonnet | Locale files, translation keys, RTL, pluralization |
| `qa` | haiku | Vitest unit tests + Playwright e2e |
| `ops` | sonnet | Docker builds, GitLab CI, container registry, nginx, deploy |

## Routing Paths

- **Complex** (new page/feature): Frontend Dev → i18n → QA → User review → Ops (build/deploy)
- **Simple** (bug fix): Frontend Dev → QA → User review → Ops
- **i18n-only** (translations, RTL): i18n → User confirmation
- **Ops-only** (CI, Docker, nginx): Ops → Verify
- **Investigation**: routed to the most relevant agent, escalated if needed

## Task State Files

Each task creates `.tasks/YYMMDD-HHMM-slug.md` – agents append their sections sequentially. This preserves original outputs and avoids information loss.

## Rules

- Destructive operations require explicit user confirmation
- User reviews code before deploy
- Agents stay within their scope – see "What you do NOT do" in each agent
- Every architectural decision must include an ADR in `docs/adr/`
- All bash commands use `rtk` proxy when available for token savings
- Frontend code, locale files, and Ops configs are edited by their owners only

## Skills

| Skill | Used by | Purpose |
|-------|---------|---------|
| `work-conventions` | all agents | Git, code style, ADR, sensitive data rules |
| `nuxt-stack` | frontend-dev | Nuxt 4 / Vue 3 / TS project structure, modules, scripts |
| `vue-components` | frontend-dev | Component conventions, SCSS, RTL, PrimeVue, forms |
| `pinia-state` | frontend-dev | Store patterns, setup syntax, testing |
| `testing-strategy` | frontend-dev, qa | Vitest + Playwright conventions, coverage |
| `playwright-e2e` | qa | Page objects, fixtures, auth reuse, tags, locators |
| `i18n-workflow` | i18n | 21-locale parity, placeholders, plurals, RTL |
| `docker-workflow` | ops | Dockerfiles, GitLab CI stages, container registry pushes, multi-variant builds |
| `adr-documentation` | all agents | When and how to write ADRs |

## Build Variants

Three production app images are built from `main`: `MAIN` (English), `RU` (Russian), `AR` (Arabic), each with a matching nginx image. Dev variants build from `dev`. See `skills/docker-workflow` for details.

## Customization

To adapt for a different Nuxt project:
1. Update `skills/nuxt-stack/SKILL.md` with your runtime config keys, modules, and dir layout
2. Update `skills/i18n-workflow/SKILL.md` with your locale list (the default is 21 locales)
3. Update `skills/docker-workflow/SKILL.md` with your Dockerfile paths, image names, and CI stages
4. Update `skills/playwright-e2e/SKILL.md` with your project matrix and tag conventions
5. Remove or rename agents if your team topology differs (e.g. drop `i18n` for single-locale apps)
