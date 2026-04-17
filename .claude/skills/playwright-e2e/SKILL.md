---
name: playwright-e2e
description: Playwright conventions – page objects, fixtures, auth reuse, tags, locators
user-invocable: false
---

# Playwright E2E

## Structure

```
tests/e2e/
  config/          -- project configs (locale, viewport, baseURL overrides)
  fixtures/        -- typed test data, user accounts, card mocks
  setup/
    auth.setup.ts  -- logs in once, saves storage state per locale
    global-setup.ts
  spec/            -- one file per feature / flow (login.spec.ts, payment.spec.ts, ...)
  src/
    pages/         -- page objects (LoginPage, CabinetPage, PaymentPage)
    helpers/       -- small test-only utilities
```

## Page Object Pattern

```ts
// tests/e2e/src/pages/LoginPage.ts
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

  async goto(locale = 'en') {
    const prefix = locale === 'en' ? '' : `/${locale}`
    await this.page.goto(`${prefix}/login`)
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email)
    await this.passwordInput.fill(password)
    await this.submitButton.click()
  }

  async expectAuthenticated() {
    await expect(this.page).toHaveURL(/\/cabinet/)
  }
}
```

## Spec Pattern

```ts
// tests/e2e/spec/login.spec.ts
import { test, expect } from '@playwright/test'
import { LoginPage } from '../src/pages/LoginPage'
import { testUsers } from '../fixtures/users'

test.describe('Login', { tag: ['@smoke'] }, () => {
  test('valid credentials reach cabinet', async ({ page }) => {
    const login = new LoginPage(page)
    await login.goto()
    await login.login(testUsers.basic.email, testUsers.basic.password)
    await login.expectAuthenticated()
  })

  test('invalid password shows error', async ({ page }) => {
    const login = new LoginPage(page)
    await login.goto()
    await login.login(testUsers.basic.email, 'wrong-password')
    await expect(page.getByTestId('login-error')).toBeVisible()
  })
})
```

## Locator Rules

Priority order:
1. `page.getByTestId('...')` – add `data-testid` to components when missing
2. `page.getByRole('button', { name: /.../ })` – for accessibility-critical elements
3. `page.getByLabel(...)` – for form fields with visible labels

Never use:
- CSS selectors with generated class names (`.css-a1b2c3`)
- XPath
- `locator('text=English string')` – breaks per-locale

## Auth Reuse

`tests/e2e/setup/auth.setup.ts` logs in and saves `storageState` to a file per role. Specs declare a dependency:

```ts
test.use({ storageState: 'tests/e2e/.auth/basic-user.json' })
```

Never log in inside every test – slow and fragile.

## Locale Coverage

- Default project `Chromium-en` – happy path
- `Chromium-ar` / `Firefox-ar` – RTL regression (mirrored layout, punctuation)
- `Chromium-ru` – Cyrillic + long-word wrapping
- Payment and Promo flows are locked to specific projects (see `.gitlab-ci.yml`)

## Tags

```ts
test('...', { tag: ['@smoke'] }, async ({ page }) => { /* ... */ })
test('...', { tag: ['@payment', '@smoke'] }, async ({ page }) => { /* ... */ })
```

Filter at runtime:
```bash
bunx playwright test --grep @smoke
bunx playwright test --grep "@smoke|@payment"
```

## Allure Reporting

- Already configured via `allure-playwright`
- Allure results in `allure-results/` are cleared on every `bun run test`
- View: `bun run report` (generates `allure-report/` and opens it)
- CI uploads to Allure TestOps via `allurectl` – see `.gitlab-ci.yml` DEV/PROD tests jobs

## Waiting

- Use `expect(locator).toBeVisible({ timeout: 10_000 })` – auto-waits
- Never `page.waitForTimeout(...)` – flaky
- For network: `page.waitForResponse(resp => resp.url().includes('/api/order'))`
- For Pinia state: check DOM evidence of the state change, not the store itself

## Anti-Patterns
- Shared mutable state across tests
- Tests that depend on each other's run order
- Asserting on locale-specific strings (`expect(page).toContainText('Log in')`) – use testids
- Hitting production endpoints from CI without explicit opt-in (the prod env-file CI variable must be deliberately selected)
- Page objects with business logic – they expose interactions, not behavior
