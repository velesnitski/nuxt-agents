---
name: i18n-workflow
description: Translation workflow – key parity, placeholders, pluralization, RTL, locale routing
user-invocable: false
---

# i18n Workflow

## Configuration

- Module: `@nuxtjs/i18n` 10.x
- `langDir: app/locales`, each locale has `index.ts` exporting a nested message object
- `strategy: 'prefix_except_default'` – default (en) has no prefix, others do (`/ru/...`)
- `trailingSlash: true`
- `detectBrowserLanguage: false` – explicit user choice only
- `vueI18n: '../i18n.config.ts'` – global Vue I18n options

## Locales (21)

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

- **Nested by feature**: `auth.login.title`, `auth.login.submit`, `cabinet.header.logout`
- **Lower-camelCase for segments**: `confirmEmail`, not `confirm_email` or `ConfirmEmail`
- **Name by meaning, not position**: `nav.settings`, not `topBarLink3`
- **No duplication**: if two screens use the same phrase, share the key (`common.submit`)

## Placeholders

```ts
// en/index.ts
export default {
  order: {
    summary: 'Your order is {total} {currency}',
    itemsCount: 'no items | 1 item | {count} items',
  },
}
```

- Braces are not translated: `{total}`, `{currency}`, `{count}`
- Translators may reorder, must not drop any placeholder
- Type placeholders in `i18n.config.ts` if using the typed keys feature

## Pluralization

Vue I18n plural syntax uses `|`:

```
"no items | 1 item | {count} items"
```

Languages with more plural forms require full sets:
- **ru, ua, pl** – 3+ forms: `{count} штука | {count} штуки | {count} штук`
- **ar** – 6 forms (zero, one, two, few, many, other)
- **cs** – 3 forms
- Use ICU-style plural messages only if the `@intlify` plugin is configured for it; default is the pipe syntax

## Component Usage

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'
const { t, locale, locales } = useI18n()
</script>

<template>
  <h1>{{ t('auth.login.title') }}</h1>
  <p>{{ t('order.summary', { total: '10', currency: 'USD' }) }}</p>
  <p>{{ t('order.itemsCount', { count: itemCount }, itemCount) }}</p>
</template>
```

## Routing with Locales

```ts
import { useLocalePath } from '#imports'
const localePath = useLocalePath()

// Always wrap internal paths
navigateTo(localePath('/cabinet'))
```

Never hardcode `/en/cabinet` or `/ru/cabinet` – `localePath()` handles the prefix per `strategy`.

## RTL

- `ar` and `fa` use RTL direction
- `postcss-rtlcss` auto-mirrors logical CSS properties; authors use `margin-inline-*`, `padding-inline-*`, `inset-inline-*`, `text-align: start/end`
- Quick visual check: run `bunx playwright test --project=Chromium-ar --grep @smoke`

## Adding a Key – Checklist

1. Add to `app/locales/en/index.ts` first (nest under the right feature path)
2. Copy the same key into all other 20 locales
3. Translate (or mark as `[MT]` for machine-translated pending review, with a follow-up ticket for legal/marketing/payment copy)
4. Preserve every placeholder from the English source
5. For plural keys, fill out each language's full plural set
6. Run `bun run type-check` – breaks if typed keys are configured and a locale is missing one
7. Grep component usage to confirm the key is actually referenced

## Removing a Key – Checklist

1. Grep usage across `app/` and `tests/`: `rg -F "'<key>'" app/ tests/`
2. Confirm no dynamic construction (`t(\`foo.\${bar}\`)`) hides a match
3. Remove from all 21 locales in one commit
4. Add an ADR if the key was part of a user-facing feature removal

## Common Traps

- Calling `$t()` outside template without `useI18n()` – won't resolve
- Translating inside placeholders: `{ name: t('user.admin') }` is fine, but never put the placeholder name itself inside braces of another key
- Mixing `@intlify` linked messages (`@:other.key`) with manual interpolation – pick one approach per key
- Copy that embeds HTML – must be sanitized with `DOMPurify.sanitize()` at render, and prefer `<i18n-t>` with slots over raw `v-html`
- Locale-specific units (dates, currencies, numbers) baked into translation strings – use `Intl.*` / `useCurrency()` instead
