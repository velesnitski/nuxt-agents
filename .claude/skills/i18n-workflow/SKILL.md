---
name: i18n-workflow
description: Translation workflow – JSON-per-feature layout, key parity, placeholders, pluralization, RTL, locale routing
user-invocable: false
---

# i18n Workflow

## Configuration

- Module: `@nuxtjs/i18n` 10.x
- `langDir: app/locales`, each locale has an `index.ts` that imports and merges per-feature JSON files
- `strategy: 'prefix_except_default'` – default (en) has no prefix, others do (`/ru/...`)
- `trailingSlash: true`
- `detectBrowserLanguage: false` – explicit user choice only
- `vueI18n: '../i18n.config.ts'` – sets `legacy: false`, `lazy: true`, `fallbackLocale: ENGLISH`

Implications:
- **`legacy: false`** – Composition API only. Components use `const { t } = useI18n(); ... t('key')`. No `$t()` in `<script>`; `$t()` in templates still works since vue-i18n exposes it as a global runtime.
- **`lazy: true`** – locale files are code-split; adding a new locale has near-zero bundle cost for users on other locales
- **`fallbackLocale: ENGLISH`** – missing keys fall back to English at runtime, but still file as a bug (breaks the parity rule)

## Locale File Layout (important – not a single nested TS file)

Each locale is a directory of **JSON files per feature**, merged in `index.ts`:

```
app/locales/en/
  cabinet-configuration.json
  cabinet-download-index-page.json
  cabinet-index-page.json
  cabinet.json
  configuration.json
  confirm.json
  download.json
  feedback.json
  general.json
  index.json
  install.json
  login.json
  order.json
  pay-failed.json
  pay-pending.json
  pay-success.json
  reset.json
  uninstall.json
  index.ts                  -- imports + spread-merges all above into a default export
```

`app/locales/<locale>/index.ts`:

```ts
import cabinetIndex from './cabinet.json'
import cabinetConfiguration from './configuration.json'
import confirm from './confirm.json'
// ...
import login from './login.json'
import order from './order.json'
// ...

export default {
  ...cabinetConfiguration,
  ...cabinetDownload,
  ...cabinetIndex,
  ...confirm,
  ...general,
  ...login,
  ...order,
  // ...
}
```

**Translators edit the `.json` files**, not the `.ts`. The `.ts` is just plumbing.

## Supported Locales (21)

| Code | Language | RTL |
|---|---|---|
| ar | Arabic | yes |
| cs | Czech | |
| de | German | |
| en | English (default) | |
| es | Spanish | |
| fa | Persian | yes |
| fr | French | |
| id | Indonesian | |
| it | Italian | |
| ja | Japanese | |
| ko | Korean | |
| nl | Dutch | |
| ph | Filipino | |
| pl | Polish | |
| pt | Portuguese | |
| ro | Romanian | |
| ru | Russian | |
| sv | Swedish | |
| th | Thai | |
| tr | Turkish | |
| ua | Ukrainian | |

## Key Conventions

- **Flat key namespaces**, one per feature file: `login.json` holds `loginTitle`, `loginEmailLabel`, etc. (or nested objects if the feature file groups them – read the file first)
- **Name by meaning, not position**: prefer `navSettings` over `topBarLink3`
- **No duplication across features**: shared strings go in `general.json` (`submit`, `cancel`, `close`)

## Placeholders

```json
// en/order.json
{
  "orderSummaryTotal": "Your order is {total} {currency}",
  "orderItemsCount": "no items | 1 item | {count} items"
}
```

- Braces are not translated: `{total}`, `{currency}`, `{count}`
- Translators may reorder placeholders per grammar, never drop any
- JSON does not allow comments – translator notes live in a sibling `.md` file (if needed) or a leading `_note` key that's unused at runtime

## Pluralization

Vue I18n plural syntax uses `|`:

```json
{ "itemsCount": "no items | 1 item | {count} items" }
```

Languages with more plural forms require full sets:
- **ru, ua, pl, cs** – 3+ forms each
- **ar** – 6 forms (zero, one, two, few, many, other)

Use ICU-style plural messages only if the `@intlify` plugin is configured for it; default is the pipe syntax.

## Component Usage

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'
const { t, locale, locales } = useI18n()
</script>

<template>
  <h1>{{ t('loginTitle') }}</h1>
  <p>{{ t('orderSummaryTotal', { total: '10', currency: 'USD' }) }}</p>
  <p>{{ t('orderItemsCount', { count: itemCount }, itemCount) }}</p>
</template>
```

Prefer `const { t } = useI18n()` + `t(...)` in templates over the global `$t`. Consistency with `legacy: false` and better typing.

## Routing with Locales

```ts
import { useLocalePath } from '#imports'
const localePath = useLocalePath()

// Always wrap internal paths
navigateTo(localePath('/cabinet'))
```

Never hardcode `/en/cabinet` or `/ru/cabinet`.

## RTL

- `ar` and `fa` use RTL direction
- `postcss-rtlcss` auto-mirrors logical CSS properties; authors use `margin-inline-*`, `padding-inline-*`, `inset-inline-*`, `text-align: start/end`
- Quick visual check: `bunx playwright test --project=Chromium-ar --grep @smoke`

## Adding a Key – Checklist

1. Pick the right feature file (e.g. `login.json`, `order.json`). If the key doesn't fit an existing file, prefer adding it to an existing file over creating a new one; new feature files require updating every locale's `index.ts` import list
2. Add to `app/locales/en/<feature>.json` first (source of truth)
3. Copy the same key into every other locale's matching `.json`
4. Translate (or mark `[MT]` for machine-translated pending review; legal / marketing / payment copy must be human-reviewed before landing)
5. Preserve every placeholder from the English source
6. For plural keys, fill out each language's full plural set
7. Grep the app: `rg "'<key>'" app/` – confirm the key is actually referenced (since `fallbackLocale: ENGLISH` hides missing keys in non-en locales at runtime, a typo may ship silently)

## Adding a New Feature File

1. Add `<feature>.json` to all 21 locale directories (use the same filename)
2. Add the import + spread to every `app/locales/<locale>/index.ts`
3. Commit as a single PR – partial rollout silently breaks other locales

## Removing a Key – Checklist

1. Grep usage: `rg "'<key>'" app/ tests/` (also check dynamic construction: ``t(`foo.${bar}`)``)
2. Confirm no consumer remains
3. Remove from all 21 locales in one commit
4. Add an ADR if the key was part of a user-facing feature removal

## Common Traps

- Forgetting that `fallbackLocale: ENGLISH` hides missing keys at runtime – always diff parity explicitly
- Calling `$t()` inside `<script>` (works, but inconsistent with `legacy: false`) – use `useI18n()` / `t()`
- Translating inside placeholders – placeholder names stay English, only the surrounding text changes per locale
- Mixing `@intlify` linked messages (`@:other.key`) with manual interpolation – pick one approach per key
- Copy that embeds HTML – must be sanitized with `DOMPurify.sanitize()`, prefer `<i18n-t>` with slots over raw `v-html`
- Locale-specific units (dates, currencies, numbers) baked into translation strings – use `Intl.*` / `useCurrency()` instead
- Creating a new feature JSON file without updating all 21 `index.ts` imports – some locales will silently fall back to English only
