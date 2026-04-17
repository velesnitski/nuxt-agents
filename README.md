# Nuxt Team Agents for Claude Code

A multi-agent system for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that simulates a Nuxt 4 / Vue 3 frontend team: frontend developer, i18n specialist, and QA. Deploy is automated (GitLab CI → Watchtower), so there is no ops agent.

## Scope

**This is a project-specific configuration, not a generic template.** The skills encode real patterns from a specific Nuxt 4 codebase – API factory with `{response, error}` tuples, three-variant build via config resolvers, Vitest `environment: 'nuxt'`, `data-test-id` Playwright attribute, a specific strict ESLint rule set, 21 locales, etc. See [ADR 003](docs/adr/003-project-specific-not-generic.md) for the reasoning.

Adopting it for a different Nuxt project will require substantive edits to most skills, not just one or two config values. Use it as a starting point, not a drop-in.

## Agents

| Agent | Model | Responsibility |
|-------|-------|----------------|
| **Router** | Haiku | Classifies tasks, dispatches to agents, narrates progress |
| **Frontend Dev** | Opus | Pages, components, composables, Pinia stores, API client, CI troubleshooting |
| **i18n** | Sonnet | Locale files (JSON-per-feature), translation keys, RTL, pluralization |
| **QA** | Haiku | Vitest unit tests + Playwright e2e (smoke / regression / payment) |

No ops agent – see [ADR 004](docs/adr/004-no-ops-agent-watchtower-autodeploys.md).

## How It Works

```
User → Router → Agent(s) → User Review → Merge → CI → Watchtower auto-deploy
```

The Router classifies your request and picks the right workflow:

- **Complex tasks** (new page, new feature): Frontend Dev → i18n → QA → User review → merge
- **Simple tasks** (bug fix, small UI change): Frontend Dev → QA → User review → merge
- **i18n-only tasks** (translations, RTL fix): i18n → User confirmation
- **CI / build failure**: Frontend Dev (with `docker-workflow` skill) pulls job log, reproduces locally, fixes
- **Infra touchpoint change** (Dockerfile / nginx / `.gitlab-ci.yml`): Frontend Dev proposes + ADR, user confirms before commit
- **Investigations** (debug, analysis): routed to the most relevant agent

Each agent produces structured output and stays within its defined scope. Agents explicitly document what they do *not* do, preventing scope creep.

## Installation

### 1. Copy into your project

```bash
# From your Nuxt project root
cp -r /path/to/nuxt-agents/.claude .claude
cp /path/to/nuxt-agents/CLAUDE.md CLAUDE.md
```

Resulting layout:

```
your-project/
├── .claude/
│   ├── agents/
│   │   ├── router.md          # task dispatcher
│   │   ├── frontend-dev.md    # Vue/Nuxt developer + CI troubleshooting
│   │   ├── i18n.md            # translations
│   │   └── qa.md              # Vitest + Playwright
│   └── skills/                         # Agent Skills
│       ├── work-conventions/SKILL.md
│       ├── nuxt-stack/SKILL.md
│       ├── vue-components/SKILL.md
│       ├── pinia-state/SKILL.md
│       ├── testing-strategy/SKILL.md
│       ├── playwright-e2e/SKILL.md
│       ├── i18n-workflow/SKILL.md
│       ├── docker-workflow/SKILL.md
│       └── adr-documentation/SKILL.md
├── CLAUDE.md
└── ... your project files
```

### 2. Customize for your project

Update these files with your project specifics:

- **`skills/nuxt-stack/SKILL.md`** – runtime config keys, modules, directory layout, Bun/npm scripts
- **`skills/i18n-workflow/SKILL.md`** – locale list (default covers 21)
- **`skills/docker-workflow/SKILL.md`** – Dockerfile paths, image names, CI stages
- **`skills/playwright-e2e/SKILL.md`** – project matrix, tag conventions

### 3. Run Claude Code

Everything goes through the **Router** agent by default. Three ways to use it:

**Automatic** – just describe the task:

```
claude
> Add a cancel-subscription button to the cabinet page
```

**Explicit** – invoke the Router directly:

```
> @router Fix the layout break in Arabic on /cabinet
```

**CLI one-liner**:

```bash
claude --agent router "Add a new /affiliate/dashboard page"
```

All three end up in the same place – the Router classifies and chains the right agents.

## Skills

| Skill | Used By | Purpose |
|-------|---------|---------|
| `work-conventions` | All agents | Git, husky pre-commit, strict ESLint rules, ADR, sensitive data scan |
| `nuxt-stack` | Frontend Dev | Nuxt 4 / Vue 3 / TS structure, middleware + plugin inventory, enums, analytics (RU skips gtag) |
| `vue-components` | Frontend Dev | SFC block order, strict TS-ESLint rules, PrimeVue, SCSS/RTL, forms, `data-test-id` |
| `pinia-state` | Frontend Dev | Setup stores, actions, cross-store access, testing |
| `api-client` | Frontend Dev | `fetchInstance` + `apiClient` + per-domain modules + `{response,error}` tuple pattern |
| `multi-variant-build` | Frontend Dev | Three-variant build (main/ru/ar) via `NUXT_VERSION` + resolver singletons |
| `docker-workflow` | Frontend Dev | CI stage map, Watchtower auto-deploy, local build reproduction |
| `testing-strategy` | Frontend Dev, QA | Vitest `environment: 'nuxt'`, `mountSuspended`, real `tests/unit/setup.ts` mocks |
| `playwright-e2e` | QA | Rich fixture pattern (20+ pre-navigated), mocks on page objects, mail flows, `data-test-id`, locale×browser matrix |
| `i18n-workflow` | i18n | JSON-per-feature layout, key parity, placeholders, plurals, RTL, routing |
| `adr-documentation` | All agents | When and how to write ADRs |

## Tech Stack (as configured)

- **Nuxt 4.2** (SPA mode, `ssr: false`, no auto-imports, no component auto-registration)
- **Vue 3.5** (Composition API, `<script setup lang="ts">`)
- **TypeScript 5.9** strict
- **Bun 1.3** + **Node 24**
- **Pinia 3** – state
- **@nuxtjs/i18n 10** – 21 locales, `prefix_except_default`, RTL via `postcss-rtlcss`
- **vee-validate 4 + zod 4** – forms
- **PrimeVue 4** – UI components
- **DOMPurify** – `v-html` sanitization
- **Vitest 4 + happy-dom** – unit tests
- **Playwright 1.58 + Allure** – e2e tests
- **Docker + GitLab CI + private container registry** – builds for three variants (main / ru / ar)

## Safety Guardrails

- **Destructive operations** (`rm -rf`, force-push, prod Playwright regressions) require explicit user confirmation
- **Deploys** require user code review before proceeding
- **Agents stay in scope** – Frontend Dev won't touch locale files, i18n won't touch component code, QA reports but doesn't fix
- **Rollback plans** are required for all production changes (use the immutable `:$CI_COMMIT_SHORT_SHA` tag, not `:latest`)
- **No hardcoded credentials or domains** – enforced via code review checklist
- **Sensitive data scan** – check for leaked tokens, IPs, domains before pushing
- **Accessibility & RTL** – QA must include at least one RTL locale in smoke runs

## Task State

Each task creates a state file in `.tasks/YYMMDD-HHMM-slug.md`. Agents append their sections sequentially, preserving original outputs and maintaining a full audit trail.

## Customization

### Adding a new agent

Create `.claude/agents/your-agent.md`:

```yaml
---
name: your-agent
description: What this agent does
model: opus  # or sonnet / haiku
tools: Read, Write, Edit, Glob, Grep, Bash
skills:
  - relevant-skill
  - work-conventions
---
```

Then add routing rules in `router.md`.

### Adding a new skill

Create `.claude/skills/your-skill/SKILL.md`:

```yaml
---
name: your-skill
description: What knowledge this provides (max 250 chars)
user-invocable: false
---

# Skill content here
```

Reference it in the agent's `skills:` frontmatter.

### Using this as a starting point for your own Nuxt project

The config is tightly coupled to a specific project (see [ADR 003](docs/adr/003-project-specific-not-generic.md)). Expect to edit substantially:

1. Rewrite `skills/nuxt-stack/SKILL.md` – your modules, middleware, plugins, enums, runtime-config keys will differ
2. Rewrite `skills/api-client/SKILL.md` if your HTTP layer doesn't use a factory + tuple pattern
3. Rewrite or remove `skills/multi-variant-build/SKILL.md` – most projects don't ship three variants from one source tree
4. Recalibrate `skills/testing-strategy/SKILL.md` for your Vitest environment (happy-dom? jsdom? nuxt?) and your actual `setup.ts` contents
5. Recalibrate `skills/playwright-e2e/SKILL.md` for your `testIdAttribute`, project matrix, and page-object layout
6. Recalibrate `skills/vue-components/SKILL.md` to match your ESLint rule set
7. Trim `skills/i18n-workflow/SKILL.md` if you have fewer locales, or drop the `i18n` agent entirely for single-locale apps
8. Adjust `skills/docker-workflow/SKILL.md` for your CI/CD platform and image naming

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- A Nuxt 4 / Vue 3 project (adaptable to Nuxt 3 and Vite SPAs)
- Bun 1.3+ (or swap for npm/pnpm in the skills)
- Docker + access to a GitLab instance + container registry (only needed when reproducing failing CI builds locally)

## License

MIT
