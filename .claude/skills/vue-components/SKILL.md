---
name: vue-components
description: Vue 3 component conventions – SFC structure, strict ESLint, PrimeVue, SCSS/RTL, forms
user-invocable: false
---

# Vue Component Conventions

## SFC Block Order (enforced by `vue/block-order`)

```vue
<script setup lang="ts">
// 1. imports (explicit – no auto-imports)
import { useI18n } from '#i18n'                 // ← from '#i18n', not 'vue-i18n'
import { useHead } from '#imports'
import { computed, ref } from 'vue'
import Button from '~/components/ui/Button.vue'
import { OrderLocatorsEnum } from '~~/shared/enums'
import type { Order } from '~~/shared/types'

// 2. props – Vue 3.5 reactive props destructure with defaults
const {
  loading = false,
  order,
} = defineProps<{
  order: Order
  loading?: boolean
}>()

// 3. emits
const emit = defineEmits<{
  submit: [orderId: string]
  cancel: []
}>()

// 4. composables / stores
const { t } = useI18n()

// 5. state
const isHovered = ref(false)

// 6. computeds – explicit return types (ESLint)
const isDisabled = computed((): boolean => loading || !order.id)

// 7. methods
function onSubmit(): void {
  emit('submit', order.id)
}
</script>

<template>
  <section
    :data-test-id="OrderLocatorsEnum.ORDER_CARD_ROOT"
    class="order-card"
    @mouseenter="isHovered = true"
    @mouseleave="isHovered = false"
  >
    <h2 class="order-card__title">{{ t('orderCardTitle') }}</h2>
    <Button
      :data-test-id="OrderLocatorsEnum.ORDER_CARD_SUBMIT"
      :label="t('orderCardSubmit')"
      :disabled="isDisabled"
      @click="onSubmit"
    />
  </section>
</template>

<style lang="scss" scoped>
.order-card {
  padding-inline: 16px;
  padding-block: 12px;

  &__title {
    margin-block-end: 8px;
  }

  // Manual RTL flip when a logical property won't do the job (e.g. icon rotation)
  [dir='rtl'] &__arrow {
    transform: scaleX(-1);
  }
}
</style>
```

Order: `<script>` → `<template>` → `<style>`. Do not reorder.

### Props convention – reactive destructure

Use **Vue 3.5 reactive-props destructuring with defaults** (the real project convention):

```ts
const { label, icon, size = 'large', variant, disabled } = defineProps<{
  label?: string
  icon?: string
  size?: 'small' | 'large'
  variant?: 'outlined' | 'text'
  disabled?: boolean
}>()
```

Not `withDefaults(defineProps<Props>(), {...})`. The destructured values remain reactive in Vue 3.5+.

If you need a reference to the props object as a whole, call `defineProps` again assigned to a const:
```ts
const props = defineProps<{ /* ... */ }>()
```
But prefer the destructure pattern unless you specifically need the whole object.

## Locator Enums (`data-test-id`)

**Every `data-test-id` value comes from an enum constant, not a hardcoded string.** Enums live under `shared/enums/locators/` and are organized per feature:

```
shared/enums/locators/
  login.ts          -- LoginLocatorsEnum
  order.ts          -- OrderLocatorsEnum
  cabinet.ts        -- CabinetLocatorsEnum
  index.ts          -- re-exports
```

```ts
// shared/enums/locators/login.ts
export enum LoginLocatorsEnum {
  LOGIN_ROOT = 'login-root',
  LOGO_LINK = 'login-logo-link',
  LOGO_IMAGE = 'login-logo-image',
  EMAIL_INPUT = 'login-email',
  PASSWORD_INPUT = 'login-password',
  SUBMIT_BUTTON = 'login-submit',
  ERROR_TOAST = 'login-error',
}
```

```vue
<script setup lang="ts">
import { LoginLocatorsEnum } from '~~/shared/enums'
</script>
<template>
  <form :data-test-id="LoginLocatorsEnum.LOGIN_ROOT">
    <Input :data-test-id="LoginLocatorsEnum.EMAIL_INPUT" />
  </form>
</template>
```

Why it matters:
- Playwright specs and page objects **import the same enum** – locators are type-safe across app code and tests
- Renames propagate through TS – no drift between component attribute and test expectation
- Typos are caught at compile time

When adding a new interactive element: add the enum entry first, then reference it in both the component and any page-object locators. See `playwright-e2e` skill for the test side.

## ESLint Rules That Bite (from `eslint.config.mjs`)

| Rule | What it forces |
|---|---|
| `@typescript-eslint/explicit-function-return-type` | Every function needs `: ReturnType` |
| `@typescript-eslint/explicit-module-boundary-types` | Every exported function's args + return typed |
| `@typescript-eslint/prefer-nullish-coalescing` | Use `??`, not `\|\|`, for defaults |
| `@typescript-eslint/prefer-optional-chain` | Use `a?.b?.c`, not `a && a.b && a.b.c` |
| `@typescript-eslint/no-non-null-assertion` | No `foo!.bar` – narrow the type instead |
| `@typescript-eslint/prefer-readonly` | `private readonly` for fields that don't reassign |
| `@typescript-eslint/member-ordering` | Class members in canonical order |
| `@typescript-eslint/no-unused-vars` | Unused vars error; `_prefix` exempts |
| `@typescript-eslint/prefer-for-of` | `for (const x of arr)` over index loops |
| `eqeqeq` (always) | `===` / `!==` only |
| `no-implicit-coercion` | No `!!x`, `+x`, `'' + x` tricks |
| `no-debugger`, `no-empty-function` | Obvious |
| `vue/block-order: script → template → style` | Fixed block order |
| `vue/multi-word-component-names` | Disabled (allows `Button.vue` etc.) |
| `vue/require-default-prop` | Disabled (use TS `withDefaults` instead) |
| `@typescript-eslint/no-explicit-any` | **Disabled in app code**, enforced in `tests/e2e/**` |

In e2e code only, additionally enforced:
- `@typescript-eslint/no-floating-promises` – always `await`
- `@typescript-eslint/consistent-type-imports` – `import type { X }`
- `no-only-tests/no-only-tests` – no `test.only` in committed code

## Component Placement

| Kind | Directory |
|---|---|
| App-wide primitive (Button, Input, Modal, Toast) | `app/components/ui/` |
| Reused page chunk (Header, Footer, LoginForm) | `app/components/partials/` |
| Page-scoped sub-component | `app/components/pages/<page>/` |
| SVG icon | `app/components/icons/` |

`components.dirs: []` in `nuxt.config.ts` – nothing is auto-registered. Always import:
```ts
import OrderCard from '@/components/pages/order/OrderCard.vue'
```

## `data-test-id` Attribute

Playwright resolves `getByTestId('x')` to `[data-test-id="x"]` (see `playwright-e2e` skill). Add `data-test-id` to every interactive element the e2e suite will touch – buttons, inputs, error toasts, navigation items. Pass through PrimeVue components via `:pt` if the underlying DOM needs it.

## PrimeVue

- PrimeVue components are **wrapped** in `app/components/ui/*` (`Button.vue`, `Input.vue`, `BaseModal.vue`, `Accordion.vue`, `Checkbox.vue`, `Container.vue`, `DataTable.vue`, `Select.vue`, `Toast.vue`). These wrappers:
  - Narrow the prop surface (typed props, fewer options than PrimeVue's full API)
  - Apply the project design tokens via scoped SCSS targeting PrimeVue class names (`.p-button-success`, `.p-inputtext--static`)
  - Re-emit events transparently
- **Import the wrapper**, not PrimeVue directly, from app code:
  ```ts
  import Button from '~/components/ui/Button.vue'   // yes
  import Button from 'primevue/button'              // only inside ui/ wrappers
  ```
- The `primevue.client.ts` plugin registers global config – don't register PrimeVue again elsewhere
- For theme overrides, edit the SCSS of the wrapper component – don't use the `:pt` pass-through prop (project convention is SCSS, to keep behavior and styles co-located)
- For PrimeVue-specific stubs in tests, see `MockButton` / `MockInput` / `MockBaseModal` in `tests/unit/setup.ts`

## SCSS / RTL

- Scoped SCSS per component
- **Logical properties are the default** (so `postcss-rtlcss` flips correctly):
  - `margin-inline-start` / `margin-inline-end` (not `margin-left` / `margin-right`)
  - `padding-inline-*`, `inset-inline-*`
  - `text-align: start` / `end` (not `left` / `right`)
- **Manual `[dir='rtl']` override** is allowed when a logical property won't express the transform – e.g. icon mirroring:
  ```scss
  .my-button {
    [dir='rtl'] &__icon {
      transform: scaleX(-1);
    }
  }
  ```
  Use it sparingly; prefer logical properties when possible
- BEM-lite class naming: `.block`, `.block__element`, `.block--modifier`
- **Design tokens are CSS custom properties** defined in `app/assets/styles/*`. Examples: `var(--montserrat)` (font family), `var(--base-bd-rs)` (border radius), `var(--green-default)`, `var(--red-default)`, `var(--dark-blue-9)`, `var(--white)`, `var(--base-ease)` (transition). Never hardcode colors or typography – always reference tokens

## Sanitization

- `v-html` only with `DOMPurify.sanitize(value)`
- Prefer `<i18n-t>` with named slots over `v-html` when rich text comes from translations

## Forms (vee-validate + zod)

```ts
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { z } from 'zod'

const schema = toTypedSchema(
  z.object({
    email: z.string().email('auth.validation.emailInvalid'),
    password: z.string().min(8, 'auth.validation.passwordTooShort'),
  }),
)

const { handleSubmit, errors, defineField } = useForm({ validationSchema: schema })
const [email, emailProps] = defineField('email')
const [password, passwordProps] = defineField('password')

const onSubmit = handleSubmit(async (values): Promise<void> => {
  const { error } = await $api.auth.login(values)
  if (error) { toast.add({ severity: 'error', detail: t('auth.error.generic') }); return }
  navigateTo(localePath(RoutesEnum.PROFILE))
})
```

- Zod `.message()` carries **i18n keys**, not English text – resolve via a central translator when rendering errors
- Error rendering always goes through `t(errors.email)` – never the raw message

## Common Patterns

### Using the API factory
```ts
const { $api } = useNuxtApp()
const { response, error } = await $api.order.create(payload)
if (error) { /* toast, stop */; return }
orderStore.set(response)
```

### Typed composables
All composables return explicit types:
```ts
export function useScrollTo(): { scrollToId: (id: string) => void } { /* ... */ }
```

### Route navigation with i18n
```ts
const localePath = useLocalePath()
navigateTo(localePath(RoutesEnum.PROFILE))
```

### Page-level SEO via `useHead`

Every page sets title + meta via `useHead`. Meta values are locale-keyed translations; OG URL is built from `useDomain().baseLink + route.path`:

```ts
<script setup lang="ts">
import { useI18n } from '#i18n'
import { useHead, useRoute } from '#imports'
import { useDomain } from '~/composables/useDomain'

const { t } = useI18n()
const route = useRoute()
const { baseLink } = useDomain()

useHead({
  title: t('loginSeoTitle'),
  meta: [
    { name: 'description', content: t('loginSeoDescription') },
    { property: 'og:title', content: t('loginSeoTitle') },
    { property: 'og:description', content: t('loginSeoDescription') },
    { property: 'og:url', content: `${baseLink}${route.path}` },
  ],
})
</script>
```

Add SEO keys for every new page to every locale's `index.json` (or a per-feature JSON file). Missing SEO meta is a review blocker.

### Auth-gated pages

Mark the route as requiring auth via `definePageMeta({ authRequired: true })` – the `auth.global.ts` middleware redirects unauthenticated users to `/login`:

```ts
<script setup lang="ts">
import { definePageMeta } from '#imports'
definePageMeta({ authRequired: true })
</script>
```

## Anti-Patterns
- Inline styles for reusable values → scoped SCSS
- `|| 'default'` for nullables → `?? 'default'` (rule enforced)
- `foo!.bar` → narrow with a type guard (rule enforced)
- Template logic (`{{ items.filter(...).map(...) }}`) → `computed`
- `document.querySelector` → template refs
- Hardcoded UI strings → always `t('...')`
- Fetch in `onMounted` that belongs in a store → move to the store action
- `data-testid` → must be `data-test-id` (Playwright config)
