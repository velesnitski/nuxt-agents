---
name: nuxt-stack
description: Nuxt 4 / Vue 3 / TypeScript stack reference – project structure, modules, conventions
user-invocable: false
---

# Nuxt Stack Reference

## Framework
- **Nuxt 4.2** (SPA mode, `ssr: false`)
- **Vue 3.5** (Composition API, `<script setup lang="ts">` only)
- **TypeScript 5.9** strict
- **Bun 1.3** as package manager and script runner
- **Node 24** runtime

## Key Modules
- `@nuxtjs/i18n` 10.x – 21 locales, `prefix_except_default`, `langDir: app/locales`
- `@pinia/nuxt` 3.x – state management
- `@nuxt/image` – responsive images
- `vee-validate` + `@vee-validate/zod` + `zod` – form validation
- `primevue` 4.x – UI components
- `nuxt-gtag`, `nuxt-yandex-metrika` – analytics
- `dompurify` – sanitize `v-html` content

## Project Structure
```
app/                          -- Nuxt app (srcDir)
  pages/                      -- file-routed pages (index, login, sign-up, cabinet, payment, order, ...)
  layouts/                    -- layout shells
  components/
    icons/                    -- SVG icon components
    pages/                    -- page-scoped components
    partials/                 -- shared page chunks (header, footer, modals)
    ui/                       -- leaf UI primitives
  composables/                -- useX.ts helpers (analytics, cookies, currency, domain, environment, links, scrollTo, toast, validation, version, windowSize)
  stores/                     -- Pinia stores (affiliate, auth, geo, localization, order, platforms, service)
  middleware/                 -- route middleware
  plugins/                    -- Nuxt plugins
  locales/<lang>/index.ts     -- i18n messages (21 locales)
  utils/                      -- pure helpers
  assets/styles/              -- global SCSS
  app.vue / error.vue
api/                          -- API client layer
  api-client.ts
  fetch-instance.ts
  fetch-data.ts
  enums.ts
  types.ts
  auth/ user/ order/ service/ affiliate/ configuration/
services/config/              -- analytics, appVersion, locale, redirects resolvers used by nuxt.config
shared/                       -- types, enums, constants shared across app + api
  types/ enums/ constants/
tests/
  unit/                       -- Vitest (happy-dom)
  e2e/                        -- Playwright (spec/, fixtures/, setup/, config/, src/)
docker/                       -- Dockerfile.app, dev/, prod/ compose files
nginx/                        -- dev + prod nginx configs / Dockerfiles
docs/
  adr/                        -- architecture decision records
  new-order-flow.md           -- example flow doc
.gitlab-ci.yml                -- pipelines (nginx, app, unit tests, DEV tests, PROD tests)
nuxt.config.ts
i18n.config.ts
vitest.config.ts
playwright.config.ts
eslint.config.mjs
```

## Key Bun Scripts
```bash
bun install                      # install deps
bun run dev                      # dev server (localhost:3000)
bun run build                    # prod build
bun run generate                 # static prerender
bun run preview                  # preview prod build
bun run lint                     # eslint + prettier check
bun run lintfix                  # eslint --fix + prettier --write
bun run type-check               # vue-tsc --noEmit
bun run test:unit                # Vitest
bun run test:coverage            # Vitest + v8 coverage
bun run test                     # Playwright (clean allure-results first)
bun run debug                    # Playwright Chromium-nl headed
bun run report                   # open Allure report
```

## Runtime Config
Set via env vars prefixed `NUXT_*`, consumed through `useRuntimeConfig().public`. Typical keys:
- Base / variant domains (`NUXT_BASE_DOMAIN`, plus one per regional variant)
- API URLs (default + per variant)
- CDN URL + fallback CDN URL (per variant)
- `NUXT_VERSION`, `NUXT_UUID`, `NUXT_ENVIRONMENT`
- Analytics flags (e.g. `NUXT_GTAG_DEBUG`)

Three build variants (`MAIN` / `RU` / `AR`) are selected by the `VERSION` build arg, and an `appVersion` resolver branches `apiUrl` / `cdnUrl` from it. Exact variable names live in `.env.example`; don't hardcode them in agent prompts.

## Critical Nuxt Config Flags
- `ssr: false` – SPA mode; do not use `useAsyncData` with server-only assumptions
- `imports.autoImport: false` – import everything explicitly, including `ref`, `computed`, `useRouter`, etc.
- `components.dirs: []` – components are NOT auto-registered; import where used
- `compatibilityDate: '2025-02-24'`
- `postcss-rtlcss` is enabled – use logical CSS properties to stay RTL-safe

## Patterns
- **Feature-sliced** by concern: `pages/` orchestrates, `components/pages/` holds page-scoped pieces, `ui/` is reusable primitives
- **API client** is a factory chain: `fetchInstance` → `apiClient` → per-domain modules (`auth`, `user`, `order`, `service`, `affiliate`, `configuration`). Injected as `$api` via `plugins/api-factory.ts`. All calls return `{ response, error }` tuples (no throw). See `api-client` skill for details
- **Multi-variant build**: three production builds (`MAIN`/`RU`/`AR`) selected by `NUXT_VERSION`; per-variant config lives under `services/config/*` singletons. See `multi-variant-build` skill
- **Stores** are thin – hold state + actions that call `$api.<domain>`; no fetch inside components
- **Composables** encapsulate cross-cutting concerns (toasts, domain detection, cookies, currency, window size) – prefer over utility files when Vue reactivity is involved
- **Form validation** – Zod schema + `useForm` from vee-validate; never validate inline in templates
- **Routing** – always `localePath()` for internal navigation; never hardcode `/en/...`

## Global Middleware (`app/middleware/*.global.ts`)

All run on every navigation, client-only (SPA). Order matters – they run in alphabetical order by filename:

| File | Responsibility |
|---|---|
| `affiliate.global.ts` | Captures affiliate query params into store/cookie |
| `auth.global.ts` | Restores session from `localStorage`; redirects from auth routes when logged in; redirects to login when `to.meta.authRequired` and no session |
| `query.global.ts` | Normalizes query params (promo, utm, …) |
| `trailing-slash.global.ts` | Enforces trailing-slash policy (matches `i18n.trailingSlash: true`) |

Route metadata used:
- `to.meta.authRequired: true` – auth guard will redirect to `RoutesEnum.LOGIN` if no session

## Plugins (`app/plugins/*.ts`)

| File | Purpose |
|---|---|
| `api-factory.ts` | Builds `$api` with headers (x-website, x-locale, Authorization) and wires every domain module |
| `analytics.client.ts` | Bootstraps analytics trackers selected by `analyticsResolver` |
| `polyfills.client.ts` | Loads `extraPolyfills.js` when `globalThis` is missing (old browsers) |
| `primevue.client.ts` | Registers PrimeVue global config |
| `query.client.ts` | Client-side query param handling helpers |
| `v-click-outside.ts` | Registers the `v-click-outside` directive |
| `zendesk.client.ts` | Zendesk widget bootstrap |

`.client.ts` suffix means browser-only. Never add SSR-only logic to these – `ssr: false` in `nuxt.config.ts`.

## Key Enums

- `LocalesEnum` (`shared/enums`) – all 21 locale codes; used by i18n config + Playwright
- `RoutesEnum` – canonical route paths; use instead of string literals
- `ApiRoutesEnum` – API endpoints; used in `api/<domain>/index.ts`
- `ApiMethodsEnum` – HTTP verbs
- `StorageKeysEnum` – localStorage keys (auth token, promo, etc.)
- `EnvironmentVersionsEnum` – MAIN / RU / AR
- `AnalyticsEventsEnum`, `AnalyticsCtaNamesEnum` – typed analytics events (see Analytics below)

## Analytics

Two trackers are loaded conditionally per variant by `analyticsResolver.modules` (in `services/config/analytics/`):

| Variant | Gtag (`nuxt-gtag`) | Yandex Metrika (`nuxt-yandex-metrika`) |
|---|---|---|
| MAIN | enabled | disabled |
| AR | enabled (with a variant-specific gtag id) | disabled |
| RU | **disabled** | **enabled** |

`useAnalytics()` composable (`app/composables/useAnalytics.ts`) wraps gtag event calls. Key rules it enforces:

- **RU variant returns early** – `if (isRu) return` at the top of `sendEvent`. Gtag isn't loaded on RU, so firing events would be a no-op / error. RU users are tracked via Yandex Metrika via its own pipeline
- All event-sender functions are **throttled** – `throttle(async (...) => ...)` wraps every exported sender
- Events use typed enums: `AnalyticsEventsEnum.PAYMENT`, `AnalyticsEventsEnum.ORDER_CTA_CLICK`, `AnalyticsEventsEnum.PROMO_APPLY`; CTAs use `AnalyticsCtaNamesEnum`
- `initMode: 'manual'` on gtag config – the `analytics.client.ts` plugin fires init manually, typically after consent

### Adding a Tracked Event

1. Add the event name to `AnalyticsEventsEnum` in `shared/enums`
2. Add a sender in `useAnalytics.ts`, wrapped in `throttle`, with an explicit return type (ESLint enforces)
3. Confirm the RU early-return path is acceptable – if RU needs parallel tracking, add the equivalent Yandex Metrika call inside the same branch
4. Call the sender from the relevant component or composable
5. If the event is part of a funnel (payment, signup, promo), coordinate with QA to extend the `@payment` / `@promo` Playwright suites

### Anti-Patterns
- Calling `gtag('event', ...)` directly from a component – bypasses the RU guard, the throttle, and typed enums
- Adding a new event without an enum entry – strings-as-events rot silently
- Assuming RU has gtag events – it doesn't; use Yandex Metrika instead
