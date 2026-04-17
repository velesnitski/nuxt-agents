# 005 – QA Runs Tests, Does Not Write Them

## Status
Accepted

## Context

The initial QA agent inherited its shape from the PHP backend template: run tests, identify what to test, **write targeted tests for the changes**, and report PASS/FAIL. For a multi-role team where QA engineers have their own test-authoring expertise, that shape makes sense.

For this project – solo contributor, husky pre-commit gating, CI auto-running unit tests on MRs, Playwright jobs all `when: manual` – the "write tests" responsibility sits awkwardly in a separate agent:

- The person writing the feature already has the test context (props, edge cases, which error branches matter). Asking a separate agent to re-derive that context from a change report is worse than asking Frontend Dev to write the spec as part of the change
- Handing spec-writing to QA means another round-trip before the suite even runs
- Spec style and data-test-id additions have to stay in lockstep with the component code – easier to keep them together
- The `explicit-function-return-type` / `no-floating-promises` ESLint rules apply to e2e code, so a frontend dev writing specs gets the same type-safety enforcement as their component code

But the QA agent still earns its keep in one specific way: **the forcing function of picking the right locale / browser / role matrix and signing off PASS/FAIL**. Playwright has ~40 projects across locales × browsers; knowing which slice to run for a given change isn't obvious, and running the full regression for every feature is prohibitively slow. A specialized agent that's primed to think "you touched a form → run Chromium-en + Chromium-ar + Chromium-ru smoke, with free + premium storage state" is genuinely valuable.

Three options were considered:

1. **Drop QA entirely**: fold test-running into Frontend Dev's "Quality Gates" output section. Minimal hops.
2. **Narrow QA to run + report**: QA executes existing tests, reports structured verdict, identifies coverage gaps. Does not write specs.
3. **Keep QA as-is**: QA continues to write targeted specs in addition to running.

Option 1 removes the forcing function entirely. Solo devs skip locale coverage when they're rushed – the PASS/FAIL verdict is a useful gate. Option 3 duplicates context (feature context lives with Frontend Dev) and adds a handoff before anything runs. Option 2 keeps the gate while aligning responsibilities with where the context actually lives.

## Decision

Option 2. QA's new scope:

- **Runs** the Vitest + Playwright slice the change warrants
- **Picks** the locale / browser / role matrix based on the change type (form → RTL + ru; payment → Chromium-ru `@payment`; auth → add Firefox-en; etc. – documented in the agent)
- **Reports** structured verdict: command run, pass/fail, coverage assessment, gaps, reproductions
- **Does not write** new specs – that's Frontend Dev's scope, integrated with the feature change
- **Does not fix** anything – gaps come back to Frontend Dev

Frontend Dev's "What you do NOT do" section gains an explicit "You DO write tests" reminder. Router's "What to pass to QA" drops the full code diff (QA doesn't need it; they run the suite, not read the code).

## Consequences

- **Easier**: feature + spec stay together in Frontend Dev's diff; no round-trip before tests run; QA prompt can focus entirely on execution strategy and verdict format; spec and component evolve in one commit
- **Harder**: Frontend Dev's prompt now explicitly owns testing (already listed in skills, but now explicit in the agent); risk that Frontend Dev skimps on tests and QA's "coverage gap" report becomes the de-facto catch – that's accepted, gaps are reported and round-tripped
- **Follow-up**: if a dedicated QA role ever joins the team, this ADR should be superseded – the new QA can reclaim spec-writing authority, and Frontend Dev should relinquish it rather than duplicate
