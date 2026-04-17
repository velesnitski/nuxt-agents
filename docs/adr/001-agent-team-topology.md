# 001 – Agent Team Topology

## Status
Accepted

## Context

The template targets a Nuxt 4 / Vue 3 / TypeScript SPA with heavy i18n (21 locales, RTL), Pinia state, vee-validate + Zod forms, PrimeVue, Vitest + Playwright, and a Docker / GitLab CI / container-registry delivery pipeline with three production build variants.

Two topology options were considered:

1. **Single "frontend-dev" agent** that also handles translations, tests, and ops.
2. **Split roster**: Router → Frontend Dev, i18n, QA, Ops.

Option 1 keeps the config minimal but collapses distinct responsibilities into one prompt, making context firewalls impossible and letting scope creep (e.g. a component edit that silently touches locale files) land without review.

Option 2 mirrors how a real team is organized in this codebase: Vue work, translation parity, test coverage, and deploy are owned by different people with different review checklists.

## Decision

Adopt Option 2. Five agents:

- `router` (haiku) – classifies and dispatches
- `frontend-dev` (opus) – pages, components, composables, stores, API client
- `i18n` (sonnet) – owns `app/locales/**`, key parity, RTL, pluralization
- `qa` (haiku) – Vitest + Playwright, across locale / browser matrix
- `ops` (sonnet) – Dockerfiles, `.gitlab-ci.yml`, nginx, registry pushes

Each agent's "What you do NOT do" section prevents scope creep. The Router enforces a context firewall so each agent receives only the payload it needs.

## Consequences

- **Easier**: onboarding maps one-to-one to real team roles; reviewers can predict which agent will be invoked for a given task; i18n parity is enforced every time UI copy changes.
- **Harder**: more agent files to keep in sync when conventions evolve; single-locale or non-Dockerized projects must delete or adapt agents they don't need.
- **Follow-up**: `CONTRIBUTING.md` documents how to add or adapt agents; `skills/*` are versioned separately so a skill update doesn't require touching agent prompts.
