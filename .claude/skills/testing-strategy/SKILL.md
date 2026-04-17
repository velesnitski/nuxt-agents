---
name: testing-strategy
description: Vitest + Playwright testing conventions – unit vs e2e, structure, tools, coverage
user-invocable: false
---

# Testing Strategy

## Layout
```
tests/
  unit/
    setup.ts                       -- Vitest global setup (happy-dom, i18n stub, Pinia)
    components/                    -- component tests mirroring app/components/
    utils/                         -- pure util tests
  e2e/
    config/                        -- Playwright config fragments
    fixtures/                      -- test data, page objects, auth sessions
    setup/                         -- auth.setup.ts, global-setup.ts
    spec/                          -- specs, one file per feature/flow
    src/                           -- page objects and helpers
    tsconfig.json
```

## Unit (Vitest + happy-dom + @vue/test-utils)

**What to unit-test:**
- Pure utils (`app/utils/*`, `shared/*`)
- Composables (`app/composables/*`) – mount a minimal host component
- Components with non-trivial logic (computed branches, emit conditions, prop-driven visibility)
- Pinia stores (action effects, computed outcomes)
- Form validation schemas (Zod)

**What NOT to unit-test:**
- Nuxt internals (routing, middleware) – covered by e2e
- Simple display-only components (static markup)
- Framework integrations (PrimeVue renders its own tree)

**Example:**
```ts
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import { describe, it, expect } from 'vitest'
import OrderCard from '@/components/pages/order/OrderCard.vue'

describe('OrderCard', () => {
  it('emits submit with order id when button clicked', async () => {
    const wrapper = mount(OrderCard, {
      props: { order: { id: 'ord-1', total: 100 } },
      global: {
        plugins: [createTestingPinia({ createSpy: vi.fn })],
        mocks: { $t: (key: string) => key },
      },
    })
    await wrapper.find('button').trigger('click')
    expect(wrapper.emitted('submit')).toEqual([['ord-1']])
  })
})
```

**Running:**
```bash
bun run test:unit                              # full suite (watch=false)
bunx vitest run tests/unit/components/X.spec.ts
bunx vitest                                    # watch mode (dev)
bun run test:coverage                          # v8 coverage → tests/unit/coverage/
```

## E2E (Playwright + Allure)

**What to e2e-test:**
- Every happy-path user flow (sign-up → cabinet, login → order → payment)
- Auth gates (unauthenticated redirect, session expiry)
- Payment flows (tagged `@payment`, Chromium-ru project in CI)
- Promo flows (tagged `@promo`, Chromium-en project in CI)
- RTL rendering for at least one flow per feature (ar / fa projects)
- Text-expansion risk in de / ru on dense screens

**Tag Conventions:**
- `@smoke` – must-pass on every MR, subset of regression
- `@regression` – full flow coverage
- `@payment` / `@promo` – flow-specific
- No tag → regression-only

**Project matrix** (see `playwright.config.ts`):
- Chromium / Firefox × en / ru / ar (minimum)
- RU-only / NL (debug) variants available for targeted runs

**Running:**
```bash
bunx playwright test                           # all
bunx playwright test tests/e2e/spec/login.spec.ts
bunx playwright test --project=Chromium-en --grep @smoke
bunx playwright test --debug                  # headed with inspector
bun run debug                                  # Chromium-nl headed shortcut

# Replicate CI invocations locally:
TEST_SUITE=Smoke bun run test --project=Chromium-en --grep @smoke
TEST_SUITE=Regression SLACK=false bun run test --grep Chromium

# Allure report
rm -rf allure-results && bunx playwright test
bun run report                                 # generates and opens HTML report
```

See the `playwright-e2e` skill for page object conventions and fixture patterns.

## Coverage

- Vitest runs `@vitest/coverage-v8`
- Cobertura XML is uploaded to GitLab for MRs to `main`/`dev` via `test-coverage` CI job
- No hard coverage threshold enforced – aim for meaningful coverage on new logic, not vanity %

## Type Check & Lint (quality gates)

```bash
bun run type-check    # vue-tsc --noEmit
bun run lint          # eslint + prettier
```

Both must pass before pushing. `test-coverage` + `unit-tests` are the CI gates on MRs.

## Anti-Patterns
- Snapshot-testing full component trees – brittle, assert specific text / attrs instead
- Hitting the real API from unit tests – mock `api/*` modules with `vi.mock`
- Playwright specs that depend on each other's order – each test must be independent
- `page.waitForTimeout(…)` – use `expect(locator).toBeVisible()` etc.
- Skipping `auth.setup.ts` – reuse the saved storage state rather than logging in every test
- Testing i18n by asserting English strings – assert translation keys or data-testid instead
