---
name: testing-strategy
description: Vitest (environment: nuxt) + Playwright testing conventions – unit vs e2e, structure, tools
user-invocable: false
---

# Testing Strategy

## Layout
```
tests/
  unit/
    setup.ts                       -- global mocks: NuxtLinkLocale, NuxtImg, v-click-outside, ResizeObserver
    components/
      partials/                    -- component tests for partials
      ui/                          -- component tests for UI primitives
    utils/                         -- pure util tests
  e2e/
    config/                        -- Playwright config + test-data constants
    fixtures/
      index.ts                     -- typed test fixtures (test = base.extend<...>)
    setup/
      login.setup.ts               -- logs in free/premium/new users, saves storage state
    spec/                          -- *.spec.ts (one per feature)
    src/
      api/                         -- helpers that call real API (account creation, mail fetch)
      application/                 -- Application aggregator (orderPage, cabinetPage, ...)
      data/                        -- email subjects, expected strings per locale
      enums/                       -- test-only enums
      helpers/                     -- FakerHelper, cloneState, etc.
      models/                      -- domain types shared with tests
      reporter/                    -- custom reporters (slack-reporter)
      services/                    -- MailService (reads magic-link emails)
      types/
    tsconfig.json
```

## Unit – Vitest with `environment: 'nuxt'`

The project uses `@nuxt/test-utils/config` + `defineVitestConfig`. Tests run inside a **real Nuxt context** (Pinia, router, i18n, runtime config available), not plain happy-dom. The implication: you can call Nuxt composables in tests, but you must also mock project-specific globals that aren't part of Nuxt core.

```ts
// vitest.config.ts (reference – do not edit without ADR)
import { defineVitestConfig } from '@nuxt/test-utils/config'
export default defineVitestConfig({
  test: {
    include: ['/tests/unit//*.{test,spec}.?(c|m)[jt]s?(x)'],
    environment: 'nuxt',
    setupFiles: ['./tests/unit/setup.ts'],
    coverage: { provider: 'v8', reporter: ['text','html','json','cobertura'], /* ... */ },
  },
})
```

### What `tests/unit/setup.ts` provides

- `v-click-outside` directive stubbed (`mounted: vi.fn()`, `unmounted: vi.fn()`) – do not register again per test
- `#components` mocked to export a minimal `NuxtLinkLocale`
- Exported stubs you compose into `global.stubs`:
  - `MockButton`, `MockInput`, `MockBaseModal`, `MockNuxtImg`, `MockNuxtLink`
- `ResizeObserverMock` stubbed onto `globalThis` with `.lastInstance` and `.trigger(entries)` for size-observer-driven components
- `afterEach` clears all mocks and resets `ResizeObserverMock.lastInstance`

### Mounting a Component

```ts
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import { describe, it, expect, vi } from 'vitest'
import { MockButton, MockInput } from '../setup'
import LoginForm from '@/components/partials/LoginForm.vue'

describe('LoginForm', () => {
  it('emits submit with credentials', async () => {
    const wrapper = mount(LoginForm, {
      global: {
        plugins: [createTestingPinia({ createSpy: vi.fn })],
        stubs: { Button: MockButton, Input: MockInput },
        mocks: { $t: (key: string) => key },
      },
    })
    await wrapper.find('[data-test-id="login-email"]').setValue('a@b.c')
    await wrapper.find('[data-test-id="login-password"]').setValue('password123')
    await wrapper.find('[data-test-id="login-submit"]').trigger('submit')
    expect(wrapper.emitted('submit')?.[0]).toEqual([{ email: 'a@b.c', password: 'password123' }])
  })
})
```

For components that use `useAsyncData`/`await`-in-setup, use `mountSuspended` from `@nuxt/test-utils/runtime` instead of `mount`.

### What to Unit-Test
- Pure utils (`app/utils/*`, `shared/*`)
- Composables (`app/composables/*`) – mount a host component that calls the composable
- Components with logic: computed branches, emit conditions, conditional rendering
- Pinia stores (setup-syntax): mount with `createTestingPinia`, assert state after actions
- Zod schemas used in vee-validate (`.parse(valid)` / `.safeParse(invalid)` → error shape)

### What NOT to Unit-Test
- Global middleware – covered by e2e
- Resolver singletons (`appVersion`, `appRedirectsResolver`) unless the branching logic itself changes
- Nuxt internals (routing, `<NuxtLink>`, `useRuntimeConfig`)
- PrimeVue rendering (assert prop wiring / event handling instead)

### Running Vitest

```bash
bun run test:unit                                 # full suite (watch=false)
bunx vitest run tests/unit/components/...spec.ts  # single file
bunx vitest                                       # watch mode
bun run test:coverage                             # v8 coverage → tests/unit/coverage/
```

## E2E – Playwright

See the `playwright-e2e` skill for conventions. Commands:

```bash
# Full run (clears allure-results first)
bun run test

# Targeted
bunx playwright test tests/e2e/spec/login.spec.ts
bunx playwright test --project=Chromium-en --grep @smoke

# CI equivalents (match .gitlab-ci.yml jobs)
TEST_SUITE=Smoke bun run test --project=Chromium-en --grep @smoke
TEST_SUITE=Regression SLACK=false bun run test --grep Chromium

# Debug
bun run debug              # Chromium-nl headed shortcut
bunx playwright test --debug

# Reports
bun run report             # generate + open Allure HTML
```

## Coverage

`@vitest/coverage-v8`, cobertura XML uploaded to GitLab on MRs to `main`/`dev` (see `.gitlab-ci.yml` → `test-coverage` job). No hard threshold – prioritize meaningful coverage on new logic.

## Quality Gates

The pre-commit hook (`.husky/pre-commit`) runs:
```
bun run type-check
bun run lintfix
git add .
```

So type-check + lint is enforced locally. CI adds `test-coverage` on MRs. Playwright smoke/regression are manual CI jobs after approved MRs land.

## Anti-Patterns
- Snapshot-testing full component trees – brittle, assert specific attrs/text
- Hitting the real API in unit tests – mock `~~/api/<domain>` with `vi.mock`
- Asserting on localized English strings – use `data-test-id` or stub `$t` to return keys
- Skipping `login.setup.ts` and logging in inside every spec – slow and flaky
- Assuming happy-dom – the env is `'nuxt'` with Nuxt-aware test utils; don't add happy-dom-specific polyfills
- Re-registering directives/components already stubbed globally in `setup.ts`
