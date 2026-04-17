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
- Husky runs lint-staged on commit

## Code Review Checklist
- [ ] `bun run lint` clean
- [ ] `bun run type-check` clean
- [ ] `bun run test:unit` passes
- [ ] Playwright smoke passes locally for affected flow (if UI change)
- [ ] No `any`, no disabled rules without a why-comment
- [ ] No hardcoded copy in templates – all strings in locale files
- [ ] New translation keys added for all 21 locales (en, ar, cs, de, es, fa, fr, id, it, ja, ko, nl, ph, pl, pt, ro, ru, sv, th, tr, ua)
- [ ] RTL safe (logical CSS properties, no hardcoded LTR assumptions)
- [ ] No hardcoded credentials, IPs, or internal hostnames
- [ ] No raw `$fetch` in components – API modules used
- [ ] `v-html` only with `DOMPurify.sanitize()`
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
