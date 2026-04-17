# 006 – Skills Calibrated to Real Component Idioms

## Status
Accepted

## Context

After the structural calibration in ADR 003 (project-specific) and the operational trim in ADRs 004 and 005 (no ops, QA runner-only), a comparison against actual app code revealed that the component-layer skills (`pinia-state`, `vue-components`, `testing-strategy`, `playwright-e2e`) still advocated patterns that don't match the real codebase. A Frontend Dev following the skills would produce code that is locally correct but stylistically alien to the rest of the project.

Specific mismatches found in `app/stores/auth.ts`, `app/stores/order.ts`, `app/pages/login.vue`, `app/components/ui/Button.vue`, `tests/unit/components/ui/Input.test.ts`:

- **Pinia**: project uses Options API (`state`, `getters`, `actions`) exclusively. Skill recommended setup stores as preferred.
- **Props**: project uses Vue 3.5 reactive-props destructuring (`const { x = 'default' } = defineProps<{...}>()`). Skill used the older `withDefaults(defineProps<Props>(), {...})` form.
- **`data-test-id`**: project values come from per-feature enum constants under `shared/enums/locators/` (e.g. `LoginLocatorsEnum.LOGIN_ROOT`). Skills treated them as hardcoded strings.
- **Unit tests**: extension is `.test.ts`, not `.spec.ts`. Mounting uses `mountSuspended` from `@nuxt/test-utils/runtime`, not plain `mount`.
- **`useI18n` import**: from `#i18n`, not `vue-i18n`.
- **PrimeVue**: wrapped in `app/components/ui/` with SCSS passthrough – app code imports the wrapper, not `primevue/button` directly. Skills said "style via `:pt` or scoped SCSS" – real convention is SCSS-only.
- **Page SEO**: every page sets title + OG meta via `useHead`. Undocumented.
- **Auth-gated pages**: opt in via `definePageMeta({ authRequired: true })` – consumed by `auth.global.ts` middleware. Undocumented.
- **RTL**: `[dir='rtl']` manual overrides are allowed alongside logical properties for transforms (icon mirroring). Skill said "logical properties only".
- **CSS tokens**: project uses CSS custom properties (`var(--montserrat)`, `var(--green-default)`, `var(--base-bd-rs)`). Skill said "reuse tokens" without naming them.
- **Request deduplication**: `order.ts` uses a module-scoped `Promise | null` cache pattern outside the store for concurrent-safe single-flight requests. Non-trivial and undocumented.

## Decision

Rewrite `pinia-state` and recalibrate `vue-components`, `testing-strategy`, and `playwright-e2e` to match the real idioms. Keep `api-client`, `multi-variant-build`, `i18n-workflow`, `nuxt-stack`, `docker-workflow`, and `work-conventions` as-is – they were accurate.

Specifically:

- **`pinia-state`**: document Options API as the only style used in the project. Show the `T<Name>State` alias pattern, `this`-based getters for composition, cross-store access inside actions/getters, the module-scoped Promise-cache deduplication pattern. Remove setup-store recommendation.
- **`vue-components`**: replace `withDefaults` example with reactive-props destructure. Add a locator-enum section (enums live in `shared/enums/locators/`, imported by both component and test). Add the `useHead` SEO page pattern. Add `definePageMeta({ authRequired: true })`. Widen RTL section to allow `[dir='rtl']` for transforms. Name CSS tokens explicitly. Import `useI18n` from `#i18n`. Document the `ui/` wrapper pattern for PrimeVue.
- **`testing-strategy`**: standardize on `.test.ts` for unit specs. Show `mountSuspended` pattern with `describe`/`test` (not `it`). Show `vi.mock` for utility modules. Cross-reference locator enums.
- **`playwright-e2e`**: document the locator-enum pattern as the canonical selector strategy; page objects import the same enum the component uses.

## Consequences

- **Easier**: contributors write code that blends into the existing codebase; reviewers don't have to de-lint drift; Playwright and Vitest selectors are type-safe against component changes via the shared enum; SEO coverage becomes a review checklist item instead of a forgotten step
- **Harder**: the skills are now tightly coupled to Vue 3.5 + Nuxt 4 + Pinia Options API + this specific enum convention. Adopting these skills for a project that uses setup-store Pinia or doesn't have a locator-enum layer would require edits. That's fine – ADR 003 already declared the repo project-specific
- **Follow-up**: if the project ever migrates stores to setup syntax, supersede this ADR – don't edit it in place. A migration ADR should also supersede 006's Pinia section specifically
