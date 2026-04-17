# 002 – Multi-Variant Build via Config Resolvers

## Status
Accepted

## Context

The template reflects a codebase that ships three production builds from one source tree (`MAIN`, `RU`, `AR`). Each variant has its own domains, redirect rules, analytics modules, locale shortlist, and API base URL. Two shapes were considered for teaching agents about this:

1. **Runtime toggle** – a single image that reads an env at boot and branches everything in-process. Closer to the standard "one image, many configs" pattern.
2. **Build-time selection** – separate images per variant, with a `VERSION` build arg feeding config-layer resolver singletons (`appVersion`, `appRedirectsResolver`, `analyticsResolver`, `localeResolver`, `appDomainsResolver`, `appEnvironmentResolver`). This is what the real code does, and what the CI pipeline assumes.

Option 1 is simpler operationally (one artifact) but hides divergence at runtime, which makes per-variant incidents harder to diagnose and would require rewriting `.gitlab-ci.yml`. Option 2 makes every variant an immutable artifact with a traceable SHA and no runtime switch – at the cost of three image pushes per CI run and `services/config/*` being a required reading area for contributors.

## Decision

Document Option 2 as the canonical pattern. A dedicated `multi-variant-build` skill explains:

- The `NUXT_VERSION` env → `appVersion` singleton → resolver getter chain
- How `nuxt.config.ts` consumes resolvers (modules, routeRules, i18n default, runtimeConfig)
- The CI matrix (three app images + three nginx images per branch)
- Rules: per-variant values live in resolvers; variant booleans never leak into components; new variants require an ADR

Both the `frontend-dev` and `ops` agents reference this skill. The `ops` agent also owns the `docker-workflow` skill, which cross-references the variant matrix.

## Consequences

- **Easier**: contributors who change redirects / analytics / domains are pointed at the single right directory; ops agent can reason about the CI matrix without reverse-engineering `.gitlab-ci.yml` each time; tests can spy on `appVersion` getters to exercise all three branches
- **Harder**: adding a fourth variant now requires touching resolvers, CI, nginx, env files, and Playwright baseURLs – an ADR is mandatory (explicitly called out in the skill)
- **Follow-up**: if a future refactor moves to runtime variant selection, supersede this ADR; don't edit it in place
