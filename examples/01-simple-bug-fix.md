# Simple Bug Fix

## User input
```
> The /cabinet page crashes with "Cannot read properties of null" when subscription is expired
```

## Router classification
```
Task type: Simple (bug fix)
Chain: Frontend Dev → QA → User review
```

## Frontend Dev output
```
## Changes
- app/pages/cabinet.vue: guard `subscription.value` with `v-if` before accessing `subscription.endsAt`
- app/stores/service.ts: normalize null response into a typed `Subscription | null` (removed implicit any)

## Quality Gates
- type-check: pass (vue-tsc)
- lint: pass
- unit tests: 68 passed, 0 failed

## New Public API
- None

## Notes
- Translation keys added: no
- Env vars needed: none
- Breaking changes: none (only fixes the null crash)
```

## QA output
```
## Unit Tests (Vitest)
- Suite: 68 passed, 0 failed
- New tests: tests/unit/stores/service.spec.ts (subscription null handling)

## E2E (Playwright)
- Project(s) run: Chromium-en, Chromium-ar
- Spec(s): tests/e2e/spec/cabinet.spec.ts
- Result: 4 passed, 0 failed

## Verification Checklist
- [x] Expired subscription now shows "subscription expired" message instead of crash
- [x] Active subscription path unchanged
- [x] RTL (ar) layout not broken
- [x] Error toast not triggered on normal render

## Verdict: PASS
```
