---
name: work-conventions
description: Shared team conventions for code, commits, documentation, and communication
user-invocable: false
---

# Work Conventions

## Git
- Branch naming: `feature/TICKET-123-short-desc`, `fix/TICKET-456-short-desc`, `hotfix/...`
- Commit messages: imperative mood, reference ticket ID (e.g. `ACC-178: add subscription check to order page`)
- One logical change per commit – don't mix refactoring with features
- Never force-push to shared branches (`main`, `dev`)
- `main` branch builds the three prod variants (main/ru/ar); `dev` branches build dev variants

## Code Style
- **ESLint 9** (with `@nuxt/eslint` + `prettier` plugin) – `bun run lint:eslint`
- **Prettier 3** – `bun run lint:prettier`
- Fix all auto-fixable issues – `bun run lintfix`
- TypeScript strict – `bun run type-check` before pushing
- Husky pre-commit runs `bun run type-check && bun run lintfix && git add .` – commits that fail type-check or lint don't land. Don't bypass with `--no-verify`
- Strict TS-ESLint rules are active: `explicit-function-return-type`, `explicit-module-boundary-types`, `prefer-nullish-coalescing`, `prefer-optional-chain`, `no-non-null-assertion`, `prefer-readonly`, `member-ordering`, `eqeqeq: always`, `no-implicit-coercion`. See `vue-components` skill for the full list
- Vue block order enforced: `<script>` → `<template>` → `<style>`
- `no-explicit-any` is **off in app code**, **on in `tests/e2e/**`** – never introduce `any` in e2e

## Code Review Checklist
- [ ] `bun run lint` clean
- [ ] `bun run type-check` clean
- [ ] `bun run test:unit` passes
- [ ] Playwright smoke passes locally for affected flow (if UI change)
- [ ] No `any` in `tests/e2e/**`; no disabled rules without a why-comment
- [ ] No hardcoded copy in templates – all strings in locale files
- [ ] New translation keys added for all 21 locales (en, ar, cs, de, es, fa, fr, id, it, ja, ko, nl, ph, pl, pt, ro, ru, sv, th, tr, ua)
- [ ] RTL safe (logical CSS properties, no hardcoded LTR assumptions)
- [ ] No hardcoded credentials, IPs, or internal hostnames
- [ ] No raw `$fetch` in components – always via `$api.<domain>` (see `api-client` skill)
- [ ] `{ response, error }` tuple branches both handled where API is called
- [ ] Interactive elements have `data-test-id` (not `data-testid`)
- [ ] `v-html` only with `DOMPurify.sanitize()`
- [ ] Per-variant values live in `services/config/*` resolvers, not inline in components
- [ ] ADR added for architectural changes

## Architecture Decision Records (ADR)
- Every significant decision gets an ADR in `docs/adr/`
- Format: `NNN-short-title.md` (e.g. `001-ssr-disabled-rationale.md`)
- Every commit that introduces architectural changes must include the ADR
- ADR should explain: context, decision, consequences

## Communication
- Agent output must be structured (use the defined output format)
- Flag blockers immediately – don't silently skip steps
- Destructive actions require explicit user confirmation
- Always include a rollback plan for production changes

## Sensitive Data
- Never commit credentials, tokens, API keys, passwords, or Slack webhooks
- Never hardcode IPs, domains, or internal hostnames outside `.env` / `nuxt.config.ts` runtime config
- `.env.example` is the only committed env file; real `.env` values come from masked GitLab CI variables
- Scan for leaks before pushing to remote
