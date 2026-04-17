---
name: playwright-e2e
description: Playwright conventions – rich fixture pattern, pre-navigated pages, mocks, mail flows, locale×browser matrix
user-invocable: false
---

# Playwright E2E

## Structure

```
tests/e2e/
  config/            -- config.ts: base URLs, storage-state paths, test accounts
  fixtures/
    index.ts         -- typed test extends base with 20+ named fixtures, each pre-navigated
  setup/
    login.setup.ts   -- logs in free/premium/new users, writes storage state per role × locale
  spec/              -- *.spec.ts, one file per feature
  src/
    api/             -- ApiClient used by tests (create account, forgot password, send verify)
    application/     -- Application class aggregating page objects, takes (page, baseUrl, locale)
    data/
      subjects       -- per-locale email subject strings (confirmationRegistration, passwordReset, accountVerification)
    enums/           -- test-only enums
    helpers/         -- FakerHelper, cloneState, locale helpers
    models/          -- shared types
    reporter/
      slack-reporter -- custom reporter (SLACK=true env enables posting to Slack)
    services/
      mail.service   -- IMAP reader: getPasswordFromEmail, getRestorePasswordLinkFromEmail, getConfirmLinkFromEmail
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
- **`testIdAttribute` is `data-test-id`** – with dashes. Components must use this attribute, not `data-testid`
- **Chromium-/Firefox- project per locale** (excluding AR/RU which get variant-specific baseURLs via `getBaseURL`) – roughly 40 projects total
- **`setup` project** runs `login.setup.ts` to save storage state for free/premium/new users in all 3 locale variants (en/ar/ru); all Chromium-/Firefox- projects depend on it
- **`fullyParallel: false`** – tests within a file run sequentially; files parallelize across 6 workers
- **`retries: 1`** – one automatic retry; don't patch flakiness with more retries, fix the root cause
- **Slack reporter** posts per-project summaries when `SLACK=true` (used by CI)

## The Fixture File (the heart of the suite)

`tests/e2e/fixtures/index.ts` extends the base Playwright test with **~20 named fixtures**, each pre-navigated to a target page (often with saved storage state for a specific role × locale). Specs consume the fixture they need and start already at the target state – no manual setup in the test body.

### Foundational fixtures

```ts
// Every spec gets these implicitly:
projectConfig: { baseUrl, locale }        // pulled from testInfo.project.use
app: Application                          // new Application(page, baseUrl, locale)
api: ApiClient                            // new ApiClient(request, baseApiUrl-for-locale)
```

`Application` takes `(page, baseUrl, locale)` – it's locale-aware. The ApiClient picks a different base URL for RU (different variant's API) vs en/ar.

### Pre-navigation fixtures (use these in specs)

Each does its own setup before `use`, so specs start at the target state:

| Fixture | Pre-navigation |
|---|---|
| `loginPage` | opens `/login` |
| `forgotPasswordPage` | opens `/forgot-password` |
| `forgotPasswordSuccessPage` | submits forgot flow, lands on success |
| `orderPage` | opens `/order` |
| `orderForgotPage` | on `/order`, enters email, clicks Next, clicks Forgot |
| `orderForgotSuccessModal` | submits forgot modal, expects success |
| `loginAttemptsModal` | mocks login 429, triggers login, expects modal |
| `attemptsModal` | mocks forgot 429, triggers forgot, expects modal |
| `orderErrorModal` | on `/order` with free user, mocks payment 404, expects error modal |

### Storage-state fixtures (role × locale)

These open a fresh `browser.newContext({ storageState })` with the right role's saved login, then navigate:

| Fixture | Role | Landing page |
|---|---|---|
| `freeOrderPage` | free user | `/order` |
| `newUserOrderPage` | newly registered user | `/order` |
| `freeProfilePage` | free user | `/cabinet` profile |
| `freeDownloadPage` | free user | `/cabinet/download` |
| `freeConfigurationsPage` | free user | cabinet configurations |
| `premiumProfilePage` | premium user | `/cabinet` profile |
| `premiumConfigurationsPage` | premium user | cabinet configurations |

Storage-state path is picked per locale: `freeUserStatePathEn` / `freeUserStatePathRu` / `freeUserStatePathAr`. Same for premium/new. Context closes automatically at end of test.

### Email-flow fixtures (real IMAP + API)

For flows that require a real email, fixtures chain API + mail service:

| Fixture | What it does |
|---|---|
| `registerNewUser` | `api.createNewUser(locale, {email})` with Faker-generated email; returns `{email, token}` |
| `newUser` | reads registration email via `MailService`, extracts password from body; returns `{email, password}` |
| `newUserProfilePage` | logs in with `newUser` creds, verifies cabinet loaded |
| `newUserChangePasswordPage` | triggers forgot-password, reads reset email, opens reset link |
| `verifyAccountLink` | `api.user.sendVerifyAccount(token)`, reads verification email, returns the link |

Email subjects are locale-keyed in `tests/e2e/src/data/subjects`: `confirmationRegistration[locale]`, `passwordReset[locale]`, `accountVerification[locale]`.

## Spec Pattern

Import from the fixture file, not `@playwright/test` directly:

```ts
import { test, expect } from '@e2e/fixtures'

test.describe('Login', { tag: ['@smoke'] }, () => {
  test('valid credentials reach cabinet', async ({ loginPage: app, newUser }) => {
    await app.loginPage.login(newUser.email, newUser.password)
    await app.cabinetProfilePage.verifyUserLoggedIn(newUser.email)
  })

  test('429 attempts modal', async ({ loginAttemptsModal: app }) => {
    // Fixture already mocked 429, attempted login, confirmed modal appeared.
    // Spec body just asserts modal contents.
    await expect(app.loginPage.loginAttemptsModal.title).toBeVisible()
  })
})
```

Alias `: app` renames any Application-returning fixture to `app` locally. Use it to keep spec bodies readable.

Path aliases: `@app`, `@e2e`, `@src`, `~~/shared/*` – defined in `tests/e2e/tsconfig.json`.

## Page Object Pattern

Page objects live under `tests/e2e/src/application/` and compose into the `Application` aggregator. Each exposes:
- Locators (`data-test-id`-driven)
- Actions (`login(email, password)`, `openOrderPage()`, `clickRestoreButton()`)
- Expectations (`expectLoaded()`, `verifyUserLoggedIn(email)`)
- **Mock methods** that intercept network for the test: `mockLoginResponse(status)`, `mockForgotPasswordResponse(status)`, `mockPaymentResponse(status)`

Mocks live on the page object so error-state fixtures can call them before navigation:

```ts
async mockLoginResponse(status: number): Promise<void> {
  await this.page.route('**/api/auth/login', (route) => route.fulfill({ status }))
}
```

ESLint on e2e code enforces `explicit-function-return-type`, `no-floating-promises`, `consistent-type-imports`, `no-only-tests` – always annotate returns, `await` every promise, use `import type`, never leave `test.only`.

## Locator Priority

1. `page.getByTestId(SomeLocatorsEnum.SOMETHING)` – value comes from the **same enum** the component uses (see below)
2. `page.getByRole('button', { name: /.../ })` – a11y-critical
3. `page.getByLabel(...)` – form fields with visible labels

Never: generated CSS classes, XPath, text matchers on localized strings.

### Locator Enums – Shared Across App and Tests

`data-test-id` values live in enums under `shared/enums/locators/` (e.g. `LoginLocatorsEnum`, `OrderLocatorsEnum`, `CabinetLocatorsEnum`). The same enum is imported by:
- The Vue component that sets `:data-test-id="LoginLocatorsEnum.EMAIL_INPUT"`
- The Playwright page object that calls `page.getByTestId(LoginLocatorsEnum.EMAIL_INPUT)`

Why it matters:
- Renames propagate through TypeScript – no drift between component attribute and test selector
- Typos are caught at compile time
- Adding a new interactive element → add the enum entry once, use it on both sides

```ts
// tests/e2e/src/application/login/LoginPage.ts
import { LoginLocatorsEnum } from '~~/shared/enums'

export class LoginPage {
  readonly emailInput = this.page.getByTestId(LoginLocatorsEnum.EMAIL_INPUT)
  readonly passwordInput = this.page.getByTestId(LoginLocatorsEnum.PASSWORD_INPUT)
  readonly submitButton = this.page.getByTestId(LoginLocatorsEnum.SUBMIT_BUTTON)
  // ...
}
```

Never hardcode a string in a page object – if the enum entry doesn't exist, add it to `shared/enums/locators/<feature>.ts` first.

## Tags & CI Jobs

```ts
test('...', { tag: ['@smoke'] }, async () => { /* ... */ })
test('...', { tag: ['@payment', '@smoke'] }, async () => { /* ... */ })
```

CI job-to-tag map (see `.gitlab-ci.yml`):
- `test:smoke:*:ci` → `--grep @smoke`
- `test:regression:*:ci` → no grep (full regression)
- `test:payment:chromium:ci` → `--project=Chromium-ru --grep @payment`
- `test:promo:chromium:ci` → `--project=Chromium-en --grep @promo`

Payment flows are locked to `Chromium-ru` in CI because payment provider responses differ per variant – don't `@payment`-tag a spec without confirming the RU variant covers the case.

## Reporters

- **html** – static report at `playwright-report/`
- **list** – live console output
- **allure-playwright** – `allure-results/` → `bun run report` to view
- **slack-reporter** (custom) – posts summary to Slack when `SLACK=true`

Never edit `slack-reporter` without understanding its Slack channel config – lives in masked CI variables.

## Waiting & Assertions

- `expect(locator).toBeVisible({ timeout: 10_000 })` – auto-waits
- `expect.poll(async () => ...)` for non-DOM state
- `page.waitForResponse(resp => resp.url().includes('/api/order'))` for network
- **Never** `page.waitForTimeout(ms)` – flaky; fix with proper `expect` polling

## Anti-Patterns

- Tests depending on another test's run order (within a file or across files)
- Locator based on English text – breaks for every other locale
- Skipping storage state, logging in manually in each test – slow, defeats the setup project
- Logging in in the spec body when a pre-navigated fixture already exists – extend the fixture instead
- Mock setup inside the spec body when it belongs on the page object as a reusable method
- Hitting prod in CI without explicit approval (the prod env-file variable must be deliberately selected)
- Adding `--retries=3` to hide flakiness
- Leaving `test.only` – `no-only-tests` ESLint rule catches it, but keep it clean
- Page objects carrying business logic – they expose interactions and assertions, not behavior

## Adding a New Flow

1. Add any new page objects under `tests/e2e/src/application/<area>/` and register on `Application`
2. Add `data-test-id` attributes to the components being tested (coordinate with Frontend Dev)
3. If the flow needs a specific starting state, add a fixture in `tests/e2e/fixtures/index.ts` that pre-navigates – don't repeat navigation in each spec
4. If the flow involves email, add subject keys to `tests/e2e/src/data/subjects` for every locale the flow runs in
5. Write the spec, tag appropriately (`@smoke` if it must pass on every MR)
6. Run locally on at least: `Chromium-en` (default), `Chromium-ar` (RTL), `Chromium-ru` (Cyrillic / variant API)
