# Nuxt Team Agents for Claude Code

A multi-agent system for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that simulates a Nuxt 4 / Vue 3 frontend team: frontend developer, i18n specialist, QA, and Ops.

Drop this configuration into a Nuxt project and Claude Code will route tasks to the right specialist agent automatically.

## Agents

| Agent | Model | Responsibility |
|-------|-------|----------------|
| **Router** | Haiku | Classifies tasks, dispatches to agents, narrates progress |
| **Frontend Dev** | Opus | Pages, components, composables, Pinia stores, API client |
| **i18n** | Sonnet | Locale files, translation keys, RTL, pluralization |
| **QA** | Haiku | Vitest unit tests + Playwright e2e (smoke / regression / payment) |
| **Ops** | Sonnet | Docker builds, GitLab CI, container registry, nginx, deploys |

## How It Works

```
User → Router → Agent(s) → User Review → Deploy
```

The Router classifies your request and picks the right workflow:

- **Complex tasks** (new page, new feature): Frontend Dev → i18n → QA → User review → Ops
- **Simple tasks** (bug fix, small UI change): Frontend Dev → QA → User review → Ops
- **i18n-only tasks** (translations, RTL fix): i18n → User confirmation
- **Ops-only tasks** (Docker, CI, nginx): Ops → Verify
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
│   │   ├── frontend-dev.md    # Vue/Nuxt developer
│   │   ├── i18n.md            # translations
│   │   ├── qa.md              # Vitest + Playwright
│   │   └── ops.md             # Docker + GitLab CI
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
| `work-conventions` | All agents | Git, ESLint/Prettier, ADR, sensitive data scan |
| `nuxt-stack` | Frontend Dev | Nuxt 4 / Vue 3 / TS structure, modules, scripts, runtime config |
| `vue-components` | Frontend Dev | Component structure, props/emits, SCSS, RTL, PrimeVue, forms |
| `pinia-state` | Frontend Dev | Setup stores, actions, cross-store access, testing |
| `testing-strategy` | Frontend Dev, QA | Vitest + Playwright scope, coverage, quality gates |
| `playwright-e2e` | QA | Page objects, fixtures, auth reuse, tags, locators |
| `i18n-workflow` | i18n | Key parity, placeholders, plurals, RTL, routing |
| `docker-workflow` | Ops | Dockerfiles, GitLab CI, container registry, multi-variant builds |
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
- **Agents stay in scope** – Frontend Dev won't touch locale files, Ops won't touch app code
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

### Adapting for other Vue/Nuxt projects

The agent definitions are framework-agnostic enough for Nuxt 3 or Vue 3 + Vite SPAs. To adapt:

1. Replace `skills/nuxt-stack/SKILL.md` with your runtime details
2. Adjust `skills/docker-workflow/SKILL.md` for your CI/CD
3. Trim `skills/i18n-workflow/SKILL.md` if you have fewer locales (or drop the `i18n` agent if single-locale)
4. Swap `skills/testing-strategy/SKILL.md` if you use Jest/Cypress instead of Vitest/Playwright

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- A Nuxt 4 / Vue 3 project (adaptable to Nuxt 3 and Vite SPAs)
- Bun 1.3+ (or swap for npm/pnpm in the skills)
- Docker + access to a GitLab instance + container registry (for the default Ops skill)

## License

MIT
