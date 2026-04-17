---
name: pinia-state
description: Pinia state – Options API convention, this-based getters, actions, cross-store access, request deduplication
user-invocable: false
---

# Pinia State

## Convention: Options API

This project uses Options API Pinia stores (`state`, `getters`, `actions`), not setup stores. Every store under `app/stores/` follows this shape. Don't introduce setup-store syntax unless you're intentionally migrating.

Typed state is declared as a `T<Name>State` type alias; `state()` returns it. Getters that depend on other getters or need typed returns use method syntax (`this` reference). Actions mutate via `this.x = y` directly.

## Existing Stores

Under `app/stores/`:
- `auth.ts` – token, user profile, access tier, subscription, payment methods
- `order.ts` – currency, offer slug, offer IDs, gateway, promo code, action key
- `service.ts` – platform services and downloads
- `affiliate.ts` – affiliate program state
- `platforms.ts` – supported platforms
- `localization.ts` – locale-aware data (currency sign, region)
- `geo.ts` – detected country / region

## Canonical Store Skeleton

```ts
import { useNuxtApp } from '#imports'
import { defineStore } from 'pinia'
import { SomeEnum } from '~~/shared/enums'
import type { TSomeData } from '~~/shared/types'

type TFooState = {
  id: string | null
  items: TSomeData[]
  flag: boolean
}

export const useFooStore = defineStore('foo', {
  state: (): TFooState => ({
    id: null,
    items: [],
    flag: false,
  }),
  getters: {
    // Arrow-style getters take state. Cheap, no `this`.
    hasItems: (state) => state.items.length > 0,

    // Method-style getters with explicit return types can use `this`
    // to reference other getters (still typed).
    derived(state): string {
      return state.id ?? 'anonymous'
    },
    composed(): boolean {
      return this.hasItems && this.flag
    },
  },
  actions: {
    setId(id: TFooState['id']): void {
      this.id = id
    },
    async fetchItems(): Promise<void> {
      const { $api } = useNuxtApp()
      const { response, error } = await $api.foo.getItems()

      if (error) {
        console.error(error)
        return
      }

      this.items = response?.data ?? []
    },
  },
})
```

## Rules

- **Options API only** – `state() { return {...} }`, `getters: { ... }`, `actions: { ... }`
- **State type alias** – declare `T<Name>State` and return it from `state()`; never rely on inference
- **Actions mutate directly** – `this.x = y` is idiomatic; don't wrap every write in a setter unless the setter adds side effects (e.g. auth `setToken` persists to localStorage)
- **Getters that compose** – use method syntax `foo(): ReturnType { return this.x + this.y }`; arrow syntax is fine for single-state accessors
- **Cross-store access** – call `useOtherStore()` *inside* the getter or action body, never in the store's module scope, to avoid circular-init:
  ```ts
  isPaymentActive(): boolean {
    const authStore = useAuthStore()
    return authStore.isLoggedIn || authStore.isSignupEmailSubmitted
  }
  ```
- **Side effects (localStorage, cookies, API)** are allowed in actions – not in getters
- **Return values from async actions** are fine (`async fetchItems(): Promise<TFoo | null>` returning the fetched value to the caller when useful)

## Module-Scoped Request Deduplication

For actions that may be triggered concurrently (e.g. fetching a singleton value like an action key), use a **module-scoped Promise cache** outside the store:

```ts
let actionKeyRequest: Promise<string | null> | null = null

export const useOrderStore = defineStore('order', {
  // ...
  actions: {
    async getActionKey({ force }: { force?: boolean } = {}): Promise<string | null> {
      if (force) actionKeyRequest = null
      if (this.actionKey && !force) return this.actionKey
      if (actionKeyRequest && !force) return actionKeyRequest

      const { $api } = useNuxtApp()
      actionKeyRequest = (async (): Promise<string | null> => {
        const { response, error } = await $api.order.getActionKey()
        if (error) { console.error(error); return null }
        const key = response?.data.message.key
        if (key) { this.setActionKey(key); return key }
        return null
      })()

      try {
        return await actionKeyRequest
      } finally {
        actionKeyRequest = null
      }
    },
  },
})
```

Concurrent callers all await the same in-flight Promise; only one network request fires. Clear the cache with `force: true` when you know the cached value is stale.

## Consuming Stores

```ts
import { storeToRefs } from 'pinia'
import { useAuthStore } from '~/stores/auth'

const authStore = useAuthStore()
const { email, access, isLoggedIn, hasSubscription } = storeToRefs(authStore)
const { fetchUserInfo, signOut } = authStore
```

- Use `storeToRefs` when you want reactive refs to destructured state + getters
- Destructure actions directly – they don't lose `this`
- Access nested state via the refs: `access.value?.type === UserAccessEnum.PREMIUM`

## Persistence

- Auth token is mirrored to `localStorage[StorageKeysEnum.TOKEN]` inside `setToken`
- Promo codes are mirrored to `localStorage[StorageKeysEnum.PROMO]` as a map of `{ offerSlug: code }` (see `order.ts`)
- Cookies are written via `useCookies()` composable inside actions (auth writes `USER_ACCESS`, `LOGGED_IN`, `NEEDS_REFRESH`)
- Never persist transient UI state (modal open/closed) – component refs
- GDPR-sensitive persistence (analytics) is gated by consent – see `analytics.client.ts` plugin

## API Calls from Stores

Stores call `$api.<domain>.<method>(...)` and branch on the `{ response, error }` tuple:

```ts
async fetchUserInfo(): Promise<void> {
  const { $api } = useNuxtApp()
  const { response, error } = await $api.user.getUserData()

  if (error) {
    await this.signOut()   // graceful fallback
    console.error(error)
    return
  }

  this.data = response?.data ?? null
  this.email = response?.data.email ?? null
  // ...
}
```

No try/catch – the tuple is the error channel (see `api-client` skill).

## Testing (Vitest)

```ts
import { mountSuspended } from '@nuxt/test-utils/runtime'
import { setActivePinia, createPinia } from 'pinia'
import { beforeEach, describe, test, expect, vi } from 'vitest'
import { useAuthStore } from '~/stores/auth'

vi.mock('#imports', async () => {
  const actual = await vi.importActual<typeof import('#imports')>('#imports')
  return {
    ...actual,
    useNuxtApp: () => ({
      $api: {
        user: { getUserData: vi.fn().mockResolvedValue({
          response: { data: { email: 'a@b.c', access: null, subscription: null, payments: [], allow_config_page: false } },
          error: null,
        }) },
        auth: { logout: vi.fn().mockResolvedValue({ response: null, error: null }) },
      },
    }),
  }
})

describe('auth store', () => {
  beforeEach(() => setActivePinia(createPinia()))

  test('fetchUserInfo populates email', async () => {
    const store = useAuthStore()
    store.setToken('abc')
    await store.fetchUserInfo()
    expect(store.email).toBe('a@b.c')
  })
})
```

For component tests that consume stores, use `createTestingPinia()` from `@pinia/testing` to auto-spy actions.

## Anti-Patterns

- **Setup-store syntax** (`defineStore('name', () => { ... })`) – inconsistent with every existing store, don't introduce it
- **Mutating state outside actions** (`store.user = ...` from a component) – always call an action
- **Calling `useOtherStore()` at module scope** – breaks init order when stores depend on each other
- **Try/catch around `$api.x.y()`** – the API factory returns a tuple, not throws
- **Putting derived state in `state()`** – use a getter
- **Storing raw API response shapes in state** – normalize to domain types (`shared/types`)
- **One "app" store holding unrelated concerns** – split by aggregate root
- **Using `watch` inside a store to chain actions** – call the second action directly
