---
name: playwright-e2e
description: Playwright conventions – Application aggregator, setup project, locale matrix, data-test-id, reporters
user-invocable: false
---

# Playwright E2E

## Structure

```
tests/e2e/
  config/            -- config.ts: base URLs, storage-state paths, test accounts
  fixtures/
    index.ts         -- typed test fixture: extends base test with app + api + contexts
  setup/
    login.setup.ts   -- logs in free/premium/new users, writes storageState per role + locale
  spec/              -- *.spec.ts, one file per feature (login, order, payment, ...)
  src/
    api/             -- API helpers for test setup (createNewUser, resetAccount)
    application/     -- Application class aggregating page objects (orderPage, cabinetPage, ...)
    data/            -- locale-keyed constants (email subjects, expected messages)
    enums/           -- test-only enums
    helpers/         -- FakerHelper, cloneState, locale helpers
    models/          -- shared types
    reporter/
      slack-reporter -- custom reporter that posts per-project summary to Slack when SLACK=true
    services/        -- MailService (IMAP reader for magic-link flows)
    types/
  tsconfig.json
```

## Config Highlights

```ts
// playwright.config.ts (reference)
export default defineConfig({
  testDir: './tests/e2e/spec',
  testMatch: '/*.spec.ts',
  expect: { timeout: 10000 },
  fullyParallel: false,
  retries: 1,
  workers: 6,
  timeout: 120000,
  reporter: [
    ['html', { open: 'never' }],
    ['list'],
    ['allure-playwright', { outputFolder: 'allure-results', detail: true, suites: true }],
    ['./tests/e2e/src/reporter/slack-reporter'],
  ],
  use: {
    testIdAttribute: 'data-test-id',       // ← NOT data-testid
    trace: 'retain-on-failure',
    screenshot: { mode: 'only-on-failure', fullPage: true },
    video: 'retain-on-failure',
    actionTimeout: 10000,
    navigationTimeout: 60000,
    permissions: ['clipboard-read', 'clipboard-write'],
    headless: true,
  },
  projects: [
    { name: 'setup', testDir: './tests/e2e/setup', testMatch: '*.setup.ts' },
    ...locales.map(locale => ({ name: `Chromium-${locale}`, dependencies: ['setup'], use: { ...devices['Desktop Chrome'], baseURL: getBaseURL(locale), locale } })),
    ...locales.map(locale => ({ name: `Firefox-${locale}`,  dependencies: ['setup'], use: { ...devices['Desktop Firefox'], baseURL: getBaseURL(locale), locale } })),
  ],
})
```

Key facts:
- **`testIdAttribute` is `data-test-id`** – with the dash. Components must use this attribute, not `data-testid`
- **Every locale except AR/RU** gets a Chromium-* and Firefox-* project (so ~38 projects for 19 locales × 2 browsers) – AR/RU have variant-specific baseURLs computed by `getBaseURL`
- **`setup` project** runs `login.setup.ts` and saves storage state to disk. Every Chromium-/Firefox- project depends on it
- **`fullyParallel: false`** – tests within a file run sequentially; files across workers still parallelize (workers: 6)
- **`retries: 1`** – one automatic retry on failure; don't patch flakiness with more retries, fix the root cause
- **Slack reporter** posts summaries when `SLACK=true` env is set (used by CI)

## The Application Aggregator

`tests/e2e/src/application/index.ts` exports an `Application` class that composes all page objects. The fixture injects an instance per test:

```ts
// tests/e2e/fixtures/index.ts
export const test = base.extend<{ app: Application; api: ApiHelper }>({
  app: async ({ page }, use) => { await use(new Application(page)) },
  api: async ({ request }, use) => { await use(new ApiHelper(request)) },
  orderPage: async ({ app }, use) => { await use(app.orderPage) },  // shortcut
  // ...
})
```

Specs consume via destructured fixtures:

```ts
import { test, expect } from '@e2e/fixtures'

test.describe('Login', { tag: ['@smoke'] }, () => {
  test('valid credentials reach cabinet', async ({ orderPage, page }) => {
    await orderPage.login('user@example.com', 'password')
    await orderPage.verifyUserIsLoggedIn()
  })
})
```

Path aliases used across tests: `@app`, `@e2e`, `@src`, `~~/shared/*` – defined in `tests/e2e/tsconfig.json`.

## Page Object Convention

```ts
// tests/e2e/src/application/pages/LoginPage.ts
import { expect, type Locator, type Page } from '@playwright/test'

export class LoginPage {
  readonly emailInput: Locator
  readonly passwordInput: Locator
  readonly submitButton: Locator

  constructor(public readonly page: Page) {
    this.emailInput = page.getByTestId('login-email')
    this.passwordInput = page.getByTestId('login-password')
    this.submitButton = page.getByTestId('login-submit')
  }

  async goto(): Promise<void> {
    await this.page.goto('/login')
  }

  async login(email: string, password: string): Promise<void> {
    await this.emailInput.fill(email)
    await this.passwordInput.fill(password)
    await this.submitButton.click()
  }

  async verifyUserIsLoggedIn(): Promise<void> {
    await expect(this.page).toHaveURL(/\/cabinet/)
  }
}
```

ESLint on e2e code enforces `explicit-function-return-type` and `no-floating-promises` – always annotate returns and `await` every promise.

## Locator Priority

1. `page.getByTestId('...')` (resolves to `[data-test-id="..."]`)
2. `page.getByRole('button', { name: /.../ })` for a11y-critical interactions
3. `page.getByLabel(...)` for form fields with visible labels

Never use: generated CSS classes, XPath, or text matchers on localized strings.

## Setup Project & Storage State

`login.setup.ts` logs in three canonical users (free, premium, new) and saves storage state to paths declared in `config.ts`:
- Reuses state if file exists (`existsSync(statePath)`)
- New-user flow creates the account via `api.createNewUser()`, reads the magic-link password from email via `MailService`
- Specs opt into a role via `test.use({ storageState: config.freeUserStatePathEn })`

Never log in inside a spec; use the saved state.

## Tags

```ts
test('...', { tag: ['@smoke'] }, async () => { /* ... */ })
test('...', { tag: ['@payment', '@smoke'] }, async () => { /* ... */ })
```

Filter at runtime:
```bash
bunx playwright test --grep @smoke
bunx playwright test --grep "@smoke|@payment"
```

CI job-to-tag map (see `.gitlab-ci.yml`):
- `test:smoke:*:ci` → `--grep @smoke`
- `test:regression:*:ci` → no grep (full regression)
- `test:payment:chromium:ci` → `--project=Chromium-ru --grep @payment`
- `test:promo:chromium:ci` → `--project=Chromium-en --grep @promo`

## Reporters

- **html** – static report at `playwright-report/`
- **list** – live console output
- **allure-playwright** – `allure-results/` → `bun run report` to view
- **slack-reporter** (custom) – posts summary to Slack when `SLACK=true` env is set

Never edit `slack-reporter` without understanding its Slack channel config – it lives in masked CI variables.

## Waiting & Assertions

- `expect(locator).toBeVisible({ timeout: 10_000 })` – auto-waits
- `expect.poll(async () => ...)` for non-DOM state
- `page.waitForResponse(resp => resp.url().includes('/api/order'))` for network
- **Never** `page.waitForTimeout(ms)` – flaky; fix with proper `expect` polling

## Anti-Patterns
- Tests depending on another test's run order (within a file or across files)
- Locator based on English text (`page.getByText('Log in')`) – breaks for every other locale
- Skipping storage state, logging in manually in each test
- Hitting prod in CI without explicit approval (the prod env-file CI variable must be deliberately selected)
- Adding `--retries=3` to hide flakiness
- Leaving `test.only` / `test.describe.only` – `no-only-tests` ESLint rule catches it, but CI won't
- Page objects that carry business logic – they expose interactions, not behavior
