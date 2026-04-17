# 003 – Project-Specific Template, Not Generic

## Status
Accepted (supersedes the implicit "generic template" framing in 001)

## Context

The initial template was written at a generic level – it described a Nuxt 4 / Vue 3 project without committing to specifics about the API layer, test mounting environment, Playwright attribute, multi-variant build, or the strict ESLint rule set. That framing mirrored `php-agents-boilerplate` and promised easy reuse across Nuxt projects.

Once we pulled real code from the target repo, the generic framing turned out to be actively misleading:

- `testing-strategy` described happy-dom; the project uses `environment: 'nuxt'` via `@nuxt/test-utils/config`
- `playwright-e2e` described `data-testid`; the project configures `testIdAttribute: 'data-test-id'`
- The API layer wasn't mentioned, but it's a factory that returns `{ response, error }` tuples and never throws – a pattern Frontend Dev must handle on every call
- The three-variant build with resolver singletons wasn't mentioned; contributors who ignore `services/config/*` will ship code that breaks the RU or AR variant without noticing
- ESLint config forbids `||` for defaults, demands explicit return types, and enforces SFC block order – the generic skill examples would fail lint

Two paths forward were considered:

1. **Fork**: keep the generic template on `main`, land project-specific changes on a branch.
2. **Replace**: accept that this repo now targets a specific project and rewrite the skills to match the real code.

Option 1 keeps reusability at the cost of maintaining two diverging configurations for the same team – and the generic version would still contain factually wrong defaults (happy-dom, `data-testid`) until someone else invested time fixing them.

## Decision

Option 2. The repo is now a project-specific Claude Code configuration, not a generic template.

- Skills describe actual patterns from the target project (API factory, resolver singletons, Vitest `environment: 'nuxt'`, `data-test-id`, specific ESLint rules)
- Examples use the project's real route shapes and translation-key namespaces
- Generic "adapt this for your project" sections are trimmed – they existed to support a reusability claim we no longer make
- Sensitive strings (domains, product names, registry URLs, specific masked-CI-variable names) stay scrubbed – the repo is public on GitHub, project-specific does not mean leak-prone

Adapters who want this for another Nuxt project can still fork and edit, but the README should not promise drop-in reuse.

## Consequences

- **Easier**: agents give accurate, load-bearing advice; contributors don't have to second-guess generic examples against the real code; QA, Ops, and i18n rules are calibrated to actual CI jobs and locale data
- **Harder**: adopting the config for a *different* Nuxt project requires editing most skills, not just one or two config values; we commit to keeping the skills in sync as the target project evolves
- **Follow-up**: the README's "Customization" and "Adapting for other Vue/Nuxt projects" sections should be reframed as "Using this as a starting point for your own project" with an explicit warning that substantive editing is required. Do not link this repo as a generic template
