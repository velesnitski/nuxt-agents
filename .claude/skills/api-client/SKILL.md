---
name: api-client
description: API client factory – fetchInstance + apiClient + {response,error} tuples + per-domain modules
user-invocable: false
---

# API Client Layer

The app's HTTP layer is a three-piece factory, not direct `$fetch` calls. Never bypass it.

```
fetchInstance(...)  →  apiClient(fetchInstance)  →  domainApi(apiClient)
   ofetch wrapper       typed verb map             business-named methods
```

## Layout

```
api/
  api-client.ts        -- apiClient(fetchInstance) → { get, post, put, patch, delete }
  fetch-instance.ts    -- fetchInstance({ baseURL, headers }) → ofetch with header hooks
  fetch-data.ts        -- fetchData(callback) → { response, error } tuple, no throw
  enums.ts             -- ApiMethodsEnum, ApiRoutesEnum
  types.ts             -- TFetchDataResponse, TFetchError, TRequestHeaders
  <domain>/
    index.ts           -- domainApi(apiClient): TDomainApi
    types.ts           -- TPayloads, TResponses, TDomainApi
```

Domains: `auth`, `user`, `order`, `service`, `affiliate`, `configuration` (add new ones here).

## The Tuple Convention

Every request returns `{ response, error }`. Consumers branch on which is non-null. There is **no throw** for HTTP errors:

```ts
const { response, error } = await $api.auth.login(payload)

if (error) {
  // error: { _data, ok: false, status, statusText }
  toast.add({ severity: 'error', detail: t('auth.error.generic') })
  return
}

// response: TLoginResponse
authStore.setSession(response)
```

Network failures (no HTTP response at all) are normalized to `{ ok: false, status: 0, statusText: 'Network Error' }` – treat these the same as HTTP errors.

## Factory Plugin

`app/plugins/api-factory.ts` constructs one authenticated `fetchInstance` (internal API) and one unauthenticated instance (`fetchExternal`) for third-party calls, then wires every domain module. Injected as `$api`.

```ts
// in a store or composable
const { $api } = useNuxtApp()
const { response, error } = await $api.order.create(payload)
```

Headers attached by the factory:
- `x-website` – current domain, from `useDomain()`
- `x-locale` – current i18n locale
- `Accept-Language` – current i18n locale
- `Authorization: Bearer <token>` – when `authStore.token` exists

Functions as header values are re-evaluated per request – tokens and locales stay fresh across navigation without reconstructing the client.

## Adding a Domain

1. Create `api/<domain>/types.ts`:

```ts
import type { TFetchDataResponse } from '~~/api/types'

export type TThingPayload = { id: string }
export type TThingResponse = { id: string; name: string }

export type TThingApi = {
  getThing: (id: string) => TFetchDataResponse<TThingResponse>
}
```

2. Create `api/<domain>/index.ts`:

```ts
import type { TApiClient } from '~~/api/api-client'
import { ApiRoutesEnum } from '~~/api/enums'
import type { TFetchDataResponse } from '~~/api/types'
import type { TThingApi, TThingResponse } from '~~/api/thing/types'

export const thingApi = (apiClient: TApiClient): TThingApi => ({
  getThing: (id): TFetchDataResponse<TThingResponse> =>
    apiClient.get<TThingResponse>(`${ApiRoutesEnum.THINGS}/${id}`),
})
```

3. Register the route in `api/enums.ts` (`ApiRoutesEnum.THINGS = '/things'`).

4. Wire into `app/plugins/api-factory.ts`:

```ts
import { thingApi } from '~~/api/thing'
// ...
const apiFactory = {
  // ...existing
  thing: thingApi(apiProvider),
}
```

5. Call from a store or component via `$api.thing.getThing(id)`.

## Per-Request Headers

Merge into the verb options:

```ts
apiClient.post<TResetResponse>(ApiRoutesEnum.RESET, {
  headers: { Authorization: `Bearer ${oneTimeToken}` },
  body: payload,
})
```

Per-request headers override factory headers. The `x-platform-key` header used by Zendesk is a per-request example.

## Rules

- **Never** call `$fetch` directly from components, stores, or composables – always go through `$api.<domain>`
- **Never** throw – every failure path is the `error` branch of the tuple
- **Never** read `response` without checking `error` first – TS will not let you, but runtime will
- **Never** mutate shared state inside an API module – they are pure transports
- Generic type `<T>` is the success body; `<U>` (second generic on `apiClient.get/post/...`) is the shape of `_data` on error for typed error handling
- Keep domain modules lean – no business logic, no derived state, no caching

## Testing

Mock `$api` via the nuxt runtime config in Vitest (see `testing-strategy` skill) or stub the specific domain module with `vi.mock('~~/api/<domain>')` when testing a store that calls it. E2E tests hit real endpoints – use the `TEST_SUITE` env + dedicated accounts set up in `tests/e2e/setup/login.setup.ts`.

## Anti-Patterns
- `const data = await $api.x.y()` expecting a thrown error – this never throws
- Wrapping `$api.x.y()` in try/catch – the try block never fails
- Adding retry logic inside a domain module – belongs in the store action if truly needed
- Calling `useRuntimeConfig()` inside a domain module – the factory already injected the base URL
- Building ad-hoc `fetch()` calls in a composable to "just get around the types" – fix the types instead
