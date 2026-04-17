---
name: pinia-state
description: Pinia store patterns – setup stores, actions, persistence, cross-store access
user-invocable: false
---

# Pinia State

## Existing Stores

Located in `app/stores/`:
- `auth.ts` – login state, tokens, current user
- `order.ts` – order draft, checkout flow, payment state
- `service.ts` – plans, subscription info
- `affiliate.ts` – affiliate program state
- `platforms.ts` – supported platform list / downloads
- `localization.ts` – locale-aware data (currency, region)
- `geo.ts` – detected country / region

## Setup Store Convention (preferred)

```ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { User } from '@/shared/types'
import { loginRequest, logoutRequest } from '@/api/auth'

export const useAuthStore = defineStore('auth', () => {
  const user = ref<User | null>(null)
  const token = ref<string | null>(null)

  const isAuthenticated = computed(() => token.value !== null)

  async function login(email: string, password: string) {
    const response = await loginRequest({ email, password })
    user.value = response.user
    token.value = response.token
  }

  async function logout() {
    await logoutRequest()
    user.value = null
    token.value = null
  }

  return { user, token, isAuthenticated, login, logout }
})
```

## Rules

- **Setup syntax** (`defineStore('name', () => { ... })`) – consistent with Composition API
- **Store id** matches file name: `auth.ts` → `'auth'`
- **Single responsibility** – one store per aggregate (auth, order, service). Don't create per-endpoint stores
- **No fetch in components** – components call store actions; actions call `api/*` modules
- **Return everything** exposed to consumers in the final object (state refs, computeds, actions)
- **No cross-store imports inside state init** – import and call `useOtherStore()` inside actions when needed, never at the top level, to avoid circular init
- **Reset** – expose a `reset()` action for flows that need it (logout clears auth + order + geo)

## Consuming Stores

```ts
import { storeToRefs } from 'pinia'
import { useAuthStore } from '@/stores/auth'

const authStore = useAuthStore()
const { user, isAuthenticated } = storeToRefs(authStore)
const { login, logout } = authStore
```

- Use `storeToRefs` to keep reactivity when destructuring state and computeds
- Actions can be destructured directly – they don't lose reactivity

## Persistence

- Auth token lives in a cookie via `useCookies()` composable – the store reads on init and writes on login/logout
- Never persist non-essential UI state (modal open/closed) – use component refs
- GDPR: confirm consent before persisting anything analytics-related (see `useAnalytics` composable)

## Testing (Vitest)

```ts
import { setActivePinia, createPinia } from 'pinia'
import { beforeEach, describe, it, expect, vi } from 'vitest'
import { useAuthStore } from '@/stores/auth'

vi.mock('@/api/auth', () => ({
  loginRequest: vi.fn().mockResolvedValue({ user: { id: 1 }, token: 'abc' }),
  logoutRequest: vi.fn().mockResolvedValue(undefined),
}))

describe('auth store', () => {
  beforeEach(() => setActivePinia(createPinia()))

  it('logs user in', async () => {
    const store = useAuthStore()
    await store.login('a@b.c', 'password')
    expect(store.isAuthenticated).toBe(true)
    expect(store.user?.id).toBe(1)
  })
})
```

For components that consume stores, use `createTestingPinia()` from `@pinia/testing` to auto-spy actions.

## Anti-Patterns
- Mutating state from outside via `store.user = ...` – always go through an action
- Putting derived state in `state()` – use `computed`
- Storing API response shape directly – normalize to domain types (`shared/types`)
- One big "app" store holding unrelated concerns – split by aggregate
- Using `watch` inside a store to chain actions – call the second action directly
