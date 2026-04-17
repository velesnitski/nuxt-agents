# New Page (Complex Task)

## User input
```
> Add /affiliate/dashboard showing earnings for the last 30 days with a CSV export button
```

## Router classification
```
Task type: Complex (new page, new translations, new API usage)
Chain: Frontend Dev → i18n → QA → User review → Ops
```

## Frontend Dev output
```
## Changes
- app/pages/affiliate/dashboard.vue: new page, fetches from `api/affiliate/earnings`
- app/components/pages/affiliate/EarningsTable.vue: tabular view, PrimeVue DataTable
- app/components/pages/affiliate/ExportButton.vue: triggers CSV download via blob
- app/stores/affiliate.ts: added `fetchEarnings(range)` action, `earnings` state
- api/affiliate/earnings.ts: new typed request `getEarnings(days: number)`

## Quality Gates
- type-check: pass
- lint: pass
- unit tests: 72 passed, 0 failed (4 new)

## New Public API
- Route: /affiliate/dashboard (locale-prefixed per `prefix_except_default`)
- Store action: affiliate.fetchEarnings(days)
- API: GET /api/affiliate/earnings?days=30

## Notes
- Translation keys added: yes – 14 keys under `affiliate.dashboard.*` (hand off to i18n)
- Env vars needed: none
- Breaking changes: none
```

## i18n output
```
## Keys Changed
- added: 14 keys under `affiliate.dashboard.*` ("title", "range", "export", "empty", "columns.date", "columns.source", "columns.amount", ...) – 21 locales

## Parity Check
- en: 614 keys | ru: 614 | ar: 614 | fa: 614 | cs: 614 | de: 614 | es: 614 | fr: 614 | id: 614 | it: 614 | ja: 614 | ko: 614 | nl: 614 | ph: 614 | pl: 614 | pt: 614 | ro: 614 | sv: 614 | th: 614 | tr: 614 | ua: 614 (all match: yes)

## RTL Review
- New keys with directional text: `affiliate.dashboard.empty` ends with "." – OK in ar/fa
- Placeholder order preserved: `{count}` in `affiliate.dashboard.rangeSummary` preserved in all locales

## Notes
- Long-translation risk: `affiliate.dashboard.export` in de ("CSV herunterladen") may not fit narrow button – flagged to Frontend Dev
- Machine-translated copy for marketing-adjacent strings – flagged for human review before prod
```

## QA output
```
## Unit Tests (Vitest)
- Suite: 76 passed, 0 failed

## E2E (Playwright)
- Project(s) run: Chromium-en, Chromium-ar, Chromium-ru
- Spec(s): tests/e2e/spec/affiliate-dashboard.spec.ts (new, @smoke)
- Result: 6 passed, 0 failed

## Verification Checklist
- [x] Dashboard loads, shows last 30 days
- [x] Empty state renders correctly
- [x] Export button downloads CSV with expected headers
- [x] Unauthenticated redirect to /login
- [x] RTL (ar) layout not broken
- [x] ru long column headers wrap without overflow

## Verdict: PASS
```

## User review
```
> Looks good, deploy to dev first
```

## Ops output
```
## Action
- Triggered `build-dev-app-main` / `-ru` / `-ar` on branch `dev`
- Manual trigger on `build-dev-nginx` (no nginx changes, skipped)

## Pipeline / Images
- Pipeline: passed
- Image tags: account-dev-app-main:a1b2c3d, -ru:a1b2c3d, -ar:a1b2c3d, :latest
- Environments affected: dev

## Verification
- Pipeline: green
- Health check: 200 on dev host
- Logs: clean
- Post-deploy smoke: PASS (QA re-ran Chromium-en @smoke against dev)

## Rollback
- Re-tag previous dev SHA `:9f8e7d6` as `:latest` and redeploy
```
