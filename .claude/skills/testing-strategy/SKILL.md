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
      ui/                          -- component tests for UI primitives (Input.test.ts, Accordion.test.ts, ...)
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

### File Naming

Unit test files use the **`.test.ts` extension** (Vitest `include` pattern accepts both, but the project convention is `.test.ts` for unit specs). Example: `Input.test.ts`, `Accordion.test.ts`. Playwright specs use `.spec.ts` under `tests/e2e/spec/`.

### Test Block Structure

```ts
describe('ComponentName', () => {
  describe('Props', () => {
    test('Should do X when Y prop is set', async () => { /* ... */ })
  })
  describe('Emits', () => {
    test('Should emit update:modelValue when input changes', async () => { /* ... */ })
  })
  describe('Interactions', () => {
    test('Should toggle state on click', async () => { /* ... */ })
  })
  describe('Rendering', () => {
    test('Should render label with matching id', async () => { /* ... */ })
  })
})
```

Use `test(...)`, not `it(...)` – project consistency. Group by concern (`Props`, `Emits`, `Interactions`, `Rendering`).

### Mounting a Component

Use `mountSuspended` from `@nuxt/test-utils/runtime` – the project convention. It handles the Nuxt context (composables like `useRuntimeConfig`, `#imports`, `#i18n`) automatically, so plain `mount` from `@vue/test-utils` is not needed for most components.

```ts
import { mountSuspended } from '@nuxt/test-utils/runtime'
import { describe, test, expect, vi } from 'vitest'
import Input from '~/components/ui/Input.vue'

const mockedRandomId = 'mocked-id'
const dataTestId = 'input-test'

vi.mock('~/utils/generate-random-id', () => ({
  generateRandomId: vi.fn(() => mockedRandomId),
}))

describe('Input', () => {
  describe('Props', () => {
    test('Should use model value', async () => {
      const modelValue = 'test value'
      const component = await mountSuspended(Input, {
        props: { modelValue, dataTestId },
      })
      expect(component.get('input').element.value).toBe(modelValue)
    })

    test('Should show error message', async () => {
      const errorMessage = 'Test error message'
      const component = await mountSuspended(Input, {
        props: { invalid: true, errorMessage, dataTestId },
      })
      expect(component.get(`[data-test-id="${dataTestId}-error"]`).text()).toBe(errorMessage)
    })
  })

  describe('Emits', () => {
    test('Should emit update:modelValue as user types', async () => {
      const component = await mountSuspended(Input, {
        props: { modelValue: '', dataTestId },
      })
      component.get('input').setValue('Test')
      expect(component.emitted('update:modelValue')?.[0]).toEqual(['Test'])
    })
  })
})
```

Key points:
- `mountSuspended` is async – always `await`
- Pass `attachTo: document.body` when testing visibility / focus / portals
- `component.get('[data-test-id="..."]')` – prefer the attribute selector with enum-derived values (see `vue-components` skill on locator enums) over raw CSS selectors
- Mock utility modules with `vi.mock('~/utils/...', () => ({ ... }))` – top of file, before the test block
- For stores consumed by the component, use `createTestingPinia({ createSpy: vi.fn })` in `global.plugins`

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
