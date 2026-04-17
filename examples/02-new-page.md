# New Page (Complex Task)

## User input
```
> Add /affiliate/dashboard showing earnings for the last 30 days with a CSV export button
```

## Router classification
```
Task type: Complex (new page, new translations, new API usage)
Chain: Frontend Dev → i18n → QA → User review → merge (CI auto-builds, Watchtower auto-deploys)
```

## Frontend Dev output
```
## Changes
- app/pages/affiliate/dashboard.vue: new page, fetches from `api/affiliate/earnings`
- app/components/pages/affiliate/EarningsTable.vue: tabular view, PrimeVue DataTable
- app/components/pages/affiliate/ExportButton.vue: triggers CSV download via blob
- app/stores/affiliate.ts: added `fetchEarnings(range)` action, `earnings` state
- api/affiliate/earnings.ts: new typed request `getEarnings(days: number)`
- api/affiliate/index.ts: wired `getEarnings` into the affiliate domain module

## Quality Gates
- type-check: pass
- lint: pass
- unit tests: 72 passed, 0 failed (4 new)

## New Public API
- Route: /affiliate/dashboard (locale-prefixed per `prefix_except_default`)
- Store action: affiliate.fetchEarnings(days)
- API: GET /api/affiliate/earnings?days=30

## Notes
- Translation keys added: yes – 14 keys in `affiliate.json` (hand off to i18n)
- Tuple handling: both response and error branches covered in store action and page
- data-test-id attributes added for: affiliate-dashboard-table, affiliate-dashboard-export
- Breaking changes: none
```

## i18n output
```
## Keys Changed
- added: 14 keys in `affiliate.json` (`affiliateDashboardTitle`, `affiliateDashboardRange`, `affiliateDashboardExport`, `affiliateDashboardEmpty`, `affiliateColumnDate`, `affiliateColumnSource`, `affiliateColumnAmount`, ...) – 21 locales

## Parity Check
- en: 614 keys | ru: 614 | ar: 614 | fa: 614 | (all 21 match: yes)
- Method: per-feature JSON file diff (`jq 'keys' app/locales/<L>/affiliate.json`)

## RTL Review
- New keys with directional text: `affiliateDashboardEmpty` ends with "." – OK in ar/fa
- Placeholder order preserved: `{count}` in `affiliateDashboardRangeSummary` preserved in all locales

## Notes
- Long-translation risk: `affiliateDashboardExport` in de ("CSV herunterladen") may not fit narrow button – flagged to Frontend Dev
- Machine-translated copy for marketing-adjacent strings – flagged for human review before prod
```

## QA output
```
## Unit Tests (Vitest)
- Suite: 76 passed, 0 failed

## E2E (Playwright)
- Project(s) run: Chromium-en, Chromium-ar, Chromium-ru
- New fixture: `affiliateDashboardPage` (pre-navigated, requires premium user state)
- Spec(s): tests/e2e/spec/affiliate-dashboard.spec.ts (new, @smoke)
- Result: 6 passed, 0 failed

## Verification Checklist
- [x] Dashboard loads, shows last 30 days
- [x] Empty state renders correctly
- [x] Export button downloads CSV with expected headers
- [x] Unauthenticated redirect to /login
- [x] Mock 500 from /api/affiliate/earnings shows error toast (error tuple branch)
- [x] RTL (ar) layout not broken
- [x] ru long column headers wrap without overflow

## Verdict: PASS
```

## User review
```
> Looks good, merge to dev
```

## Auto-deploy (no agent needed)
```
After merge to dev:
- GitLab CI triggers `build-dev-app-main` / `-ru` / `-ar` automatically
- Images push to registry with tags `:<sha>` + `:latest`
- Watchtower on the dev server pulls `:latest` within ~30s and restarts containers
- Total time from merge to live on dev: ~3–5 min
- No manual intervention; no SSH; no `docker compose up`

## Rollback (if needed)
- Revert the commit on dev → CI rebuilds the previous state → Watchtower redeploys
- Or re-tag the previous `:<sha>` as `:latest` via a CI rerun
```
