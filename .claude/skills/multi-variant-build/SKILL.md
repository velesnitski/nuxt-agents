---
name: multi-variant-build
description: Three-variant (main/ru/ar) build system – resolvers, VERSION env, per-variant config
user-invocable: false
---

# Multi-Variant Build

One codebase, three production builds: `MAIN`, `RU`, `AR`. Each is a separate Docker image with its own domains, redirects, analytics configuration, locale shortlist, and API base URL. The variant is selected at build time by an env var, not at runtime.

## The VERSION Switch

```ts
// services/config/appVersion/index.ts
class AppVersion {
  private readonly currentVersion: string
  constructor() {
    this.currentVersion = process.env.NUXT_VERSION ?? ''
  }
  get isMain(): boolean { return this.currentVersion === EnvironmentVersionsEnum.MAIN }
  get isRu():   boolean { return this.currentVersion === EnvironmentVersionsEnum.RU }
  get isAr():   boolean { return this.currentVersion === EnvironmentVersionsEnum.AR }
}
export const appVersion = new AppVersion()
```

`NUXT_VERSION` is set by the Dockerfile `VERSION` build arg. The singleton is the single source of truth for "which variant am I?" throughout the config layer.

## Resolver Pattern

`services/config/<concern>/index.ts` each export a singleton resolver that reads `appVersion` and returns the variant's payload:

```
services/config/
  appVersion/        -- the switch itself
  appDomains/        -- base URL / marketing domain per variant
  appEnvironment/    -- prod/dev/staging flags
  analytics/         -- which analytics modules + IDs to enable
  locale/            -- default locale per variant
  redirects/         -- per-variant redirect rules (consumed by routeRules)
```

Example – redirects resolver:

```ts
// services/config/redirects/index.ts
class AppRedirectsResolver {
  private readonly mainRedirects: IRoutesConfig
  private readonly ruRedirects:   IRoutesConfig
  private readonly arRedirects:   IRoutesConfig
  // ...
  get getRedirects(): IRoutesConfig {
    if (appVersion.isRu) return this.ruRedirects
    if (appVersion.isAr) return this.arRedirects
    return this.mainRedirects
  }
}
export const appRedirectsResolver = new AppRedirectsResolver()
```

## Wiring in nuxt.config.ts

```ts
import { analyticsResolver } from './services/config/analytics'
import { appVersion } from './services/config/appVersion'
import { localeResolver } from './services/config/locale'
import { appRedirectsResolver } from './services/config/redirects'

export default defineNuxtConfig({
  modules: [/* ... */ ...analyticsResolver.modules],
  routeRules: appRedirectsResolver.getRedirects,
  i18n: { defaultLocale: localeResolver.locale, /* ... */ },
  runtimeConfig: {
    public: {
      apiUrl: appVersion.isRu ? process.env.NUXT_API_URL_VARIANT_A : process.env.NUXT_API_URL,
      cdnUrl: appVersion.isMain ? process.env.NUXT_CDN_URL : process.env.NUXT_CDN_FALLBACK_URL,
      // ...
    },
  },
})
```

Each resolver exposes a getter; `nuxt.config.ts` plucks what it needs. Values are frozen at build time – there's no runtime toggling between variants.

## CI Matrix

`.gitlab-ci.yml` builds three app images per branch, same codebase, different `VERSION` build arg:

| Branch  | VERSION | Image suffix       | Env file |
|---------|---------|--------------------|----------|
| main    | MAIN    | account-app-main   | prod     |
| main    | RU      | account-app-ru     | prod     |
| main    | AR      | account-app-ar     | prod     |
| dev     | MAIN    | account-dev-app-main | dev    |
| dev     | RU      | account-dev-app-ru   | dev    |
| dev     | AR      | account-dev-app-ar   | dev    |

Nginx is built per variant too (separate jobs) because each variant's `server_name` list differs. Both Dockerfiles consume build-args; no hardcoded variant logic lives in the image layers themselves.

## Adding a Per-Variant Value

1. Add the value to each variant's data file under `services/config/<concern>/data/{main,ru,ar}.ts`
2. Extend the resolver's getter to branch on `appVersion.isRu` / `isAr` / else main
3. If the value needs to be available at runtime (browser code), pipe it through `runtimeConfig.public` in `nuxt.config.ts`
4. Add an ADR when the concern itself is new – not every branch change needs one, but a new resolver does
5. Update the CI env files (`ENV_*`-style masked GitLab variables) if the value is a secret

## Variant-Aware Code in the App

`appVersion` can be imported directly in non-SSR modules (since `ssr: false`, most app code is browser-only). But prefer:

- **config-layer** branching → use a resolver in `services/config/*`
- **runtime-config** value → read `useRuntimeConfig().public.xxx`
- **per-component** branching → pull a boolean via a composable (e.g. `useVersion()`) rather than importing `appVersion` directly

## Rules

- Never add a fourth variant without an ADR – it touches CI, nginx, resolvers, env files, and Playwright baseURLs
- Never let variant logic leak into Vue components – components read locale/flags through composables, not `appVersion`
- Never embed a variant's domain list in agent prompts or tests – those live in `.gitlab-ci.yml` build args and resolver data files only
- When deleting a resolver, delete per-variant data files first, then the resolver class, then the `nuxt.config.ts` reference – keeps every commit reversible

## Testing Variants

- Unit: spy on `appVersion.isRu` via `vi.spyOn(appVersion, 'isRu', 'get').mockReturnValue(true)` when asserting resolver output
- E2E: Playwright projects use different `baseURL`s per locale (see `playwright.config.ts` → `getBaseURL`); RU and AR locales hit their respective variant's URL. Regression runs therefore exercise all three builds
