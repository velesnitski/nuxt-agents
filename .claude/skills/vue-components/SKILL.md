---
name: vue-components
description: Vue 3 component conventions – structure, props, emits, SCSS, RTL, PrimeVue
user-invocable: false
---

# Vue Component Conventions

## File Structure

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import type { Order } from '@/shared/types'

interface Props {
  order: Order
  loading?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  loading: false,
})

const emit = defineEmits<{
  submit: [orderId: string]
  cancel: []
}>()

const { t } = useI18n()
const isDisabled = computed(() => props.loading || !props.order.id)
</script>

<template>
  <section class="order-card">
    <h2 class="order-card__title">{{ t('order.card.title') }}</h2>
    <button :disabled="isDisabled" @click="emit('submit', order.id)">
      {{ t('order.card.submit') }}
    </button>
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

## Rules

- `<script setup lang="ts">` only – no Options API
- Always type `defineProps` and `defineEmits` via generics
- `withDefaults` for props that have defaults – don't rely on undefined
- Named slots documented at top of `<template>` in a comment when non-obvious
- Events use past tense or action verbs (`submit`, `cancel`, `selected`)
- Never mutate props – `const local = ref(props.x)` then emit back

## Component Placement

| Kind | Directory |
|---|---|
| App-wide primitive (Button, Input, Modal, Toast) | `app/components/ui/` |
| Reused page chunk (Header, Footer, AuthForm) | `app/components/partials/` |
| Page-scoped sub-component | `app/components/pages/<page>/` |
| SVG icon | `app/components/icons/` |

`components.dirs: []` in `nuxt.config.ts` means nothing is auto-registered. Import explicitly:
```ts
import OrderCard from '@/components/pages/order/OrderCard.vue'
```

## PrimeVue

- Prefer PrimeVue components (`Button`, `InputText`, `Dropdown`, `DataTable`, `Dialog`) over hand-rolled equivalents
- Import per-component: `import Button from 'primevue/button'`
- Style via PrimeVue pass-through (`pt`) or scoped SCSS override – do not edit the PrimeVue theme CSS directly
- When a design diverges from PrimeVue defaults, wrap the component in `ui/` and document the deviation

## SCSS / RTL

- Scoped styles per component (`<style lang="scss" scoped>`)
- **Logical properties only**:
  - `margin-inline-start` not `margin-left`
  - `padding-inline-end` not `padding-right`
  - `inset-inline-start` not `left`
  - `text-align: start` / `end` not `left` / `right`
- `postcss-rtlcss` auto-flips logical properties for `ar` / `fa`
- BEM-lite class naming: `.block`, `.block__element`, `.block--modifier`
- Reuse tokens from `app/assets/styles/*` – don't hardcode colors or spacing

## Sanitization

- `v-html` must wrap content in `DOMPurify.sanitize(value)` – imported from `dompurify`
- Prefer `<i18n-t>` component with `<template #slot>` for rich text instead of `v-html` when possible
- Never pass user-supplied HTML without sanitization – XSS

## Forms (vee-validate + zod)

```ts
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { z } from 'zod'

const schema = toTypedSchema(
  z.object({
    email: z.string().email(),
    password: z.string().min(8),
  }),
)

const { handleSubmit, errors, defineField } = useForm({ validationSchema: schema })
const [email, emailProps] = defineField('email')
const [password, passwordProps] = defineField('password')

const onSubmit = handleSubmit(async (values) => {
  // call api/auth/login
})
```

- Error messages come from i18n keys (`auth.validation.email_invalid`), mapped via a resolver or passed into Zod `.message()`
- Never render `errors.email` as a raw English string – always through `t()`

## Anti-Patterns
- Inline styles (`style="..."`) for anything reusable – put it in scoped SCSS
- `ref<any>` – always narrow
- Logic in template (`{{ items.filter(...).map(...) }}`) – move to `computed`
- Direct `document.querySelector` – use template refs
- Hardcoded strings in templates – always `t('...')`
- Calling API modules from `onMounted` when the data belongs in a Pinia store – put it in the store action
