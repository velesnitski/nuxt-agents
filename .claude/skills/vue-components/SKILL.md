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
import { computed, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import type { Order } from '~~/shared/types'

// 2. props
interface Props {
  order: Order
  loading?: boolean
}
const props = withDefaults(defineProps<Props>(), { loading: false })

// 3. emits
const emit = defineEmits<{
  submit: [orderId: string]
  cancel: []
}>()

// 4. composables / stores
const { t } = useI18n()

// 5. state
const isHovered = ref(false)

// 6. computeds
const isDisabled = computed((): boolean => props.loading || !props.order.id)

// 7. methods
function onSubmit(): void {
  emit('submit', props.order.id)
}
</script>

<template>
  <section class="order-card" @mouseenter="isHovered = true" @mouseleave="isHovered = false">
    <h2 class="order-card__title">{{ t('order.card.title') }}</h2>
    <Button
      data-test-id="order-card-submit"
      :label="t('order.card.submit')"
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
}
</style>
```

Order: `<script>` → `<template>` → `<style>`. Do not reorder.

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

- Prefer PrimeVue components over hand-rolled ones: `Button`, `InputText`, `Dropdown`, `DataTable`, `Dialog`, `Toast`
- Import per-component: `import Button from 'primevue/button'`
- The `primevue.client.ts` plugin registers global config – don't register PrimeVue again elsewhere
- For PrimeVue-specific behavior in tests, see `MockButton` / `MockInput` / `MockBaseModal` in `tests/unit/setup.ts`

## SCSS / RTL

- Scoped SCSS per component
- **Logical properties only** (so `postcss-rtlcss` flips correctly):
  - `margin-inline-start` / `margin-inline-end` (not `margin-left` / `margin-right`)
  - `padding-inline-*`, `inset-inline-*`
  - `text-align: start` / `end` (not `left` / `right`)
- BEM-lite class naming: `.block`, `.block__element`, `.block--modifier`
- Reuse tokens from `app/assets/styles/*`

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

## Anti-Patterns
- Inline styles for reusable values → scoped SCSS
- `|| 'default'` for nullables → `?? 'default'` (rule enforced)
- `foo!.bar` → narrow with a type guard (rule enforced)
- Template logic (`{{ items.filter(...).map(...) }}`) → `computed`
- `document.querySelector` → template refs
- Hardcoded UI strings → always `t('...')`
- Fetch in `onMounted` that belongs in a store → move to the store action
- `data-testid` → must be `data-test-id` (Playwright config)
