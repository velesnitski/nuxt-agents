---
name: adr-documentation
description: Architecture Decision Records – format, conventions, when to write
user-invocable: false
---

# Architecture Decision Records (ADR)

## Location
```
docs/adr/
  001-short-descriptive-title.md
  002-another-decision.md
  ...
```

## When to Write an ADR
- Choosing between two or more viable approaches (e.g. fetch layer: raw `$fetch` vs. dedicated API module)
- Deviating from standard patterns (e.g. disabling Nuxt auto-imports project-wide)
- Removing significant functionality or simplifying architecture
- Introducing new dependencies or external services (new analytics vendor, new UI kit)
- Changing data models, API contracts, or translation-key structure
- Locale additions / removals (adds operational burden)
- CI/CD topology changes (new build variant, new registry, new pipeline stage)
- Any decision that future developers might question "why?"

## Format

```markdown
# NNN – Title

## Status
Accepted | Superseded by NNN | Deprecated

## Context
What is the problem? What constraints exist? What alternatives were considered?

## Decision
What was decided and why this option over others.

## Consequences
What are the trade-offs? What becomes easier? What becomes harder?
What follow-up work is needed?
```

## Conventions
- Sequential numbering: `001`, `002`, `003`...
- Title is a short noun phrase describing the decision, not the problem
- Context section must list alternatives that were rejected and why
- Every commit that introduces architectural changes must include the ADR
- ADRs are immutable once accepted – create a new one to supersede
- Keep them short – 1 page is ideal, 2 pages max

## Examples of Good ADR Titles (Nuxt context)
- `001-ssr-disabled-rationale.md`
- `002-explicit-imports-over-auto-imports.md`
- `003-api-client-layer.md`
- `004-three-variant-build-main-ru-ar.md`
- `005-postcss-rtlcss-over-manual-rtl.md`
- `006-vee-validate-zod-over-vuelidate.md`

## Anti-Patterns
- Writing ADRs for trivial decisions (variable naming, formatting)
- Omitting rejected alternatives – the "why not" is as valuable as "why"
- Updating old ADRs instead of superseding them
- Skipping ADRs for "obvious" decisions – what's obvious now won't be in 6 months
