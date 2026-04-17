# 004 – No Ops Agent (Watchtower Auto-Deploys)

## Status
Accepted

## Context

The initial agent roster included an `ops` agent with a `Deploy Procedure` section describing backup points, migrations, cache clears, queue worker restarts, and post-deploy monitoring. That procedure was copied from the PHP backend template and does not match the real deploy model of this project.

Analysis of `docker/prod/docker-compose.yml`, `docker/dev/docker-compose.yml`, and `.gitlab-ci.yml` shows:

- **Local development**: `bun run dev` – no Docker at all
- **CI**: On every push to `main`/`dev`, GitLab builds three app images (`MAIN`/`RU`/`AR`) + three nginx images, pushes to a private registry with tags `:latest` and `:$CI_COMMIT_SHORT_SHA`
- **Production servers**: Run a `watchtower` container that polls the registry every 30 seconds and auto-pulls + restarts containers whose `:latest` tag has updated
- **Deploy step**: There isn't one. A merged MR reaches prod within ~30s–2min of CI finishing, with zero human intervention on the server side

There is no `make deploy`, no SSH step, no manual `docker compose up`. The "deploy" work that an Ops agent would narrate happens automatically and already-correctly. The only remaining concerns are:

1. **CI/build failures** – frontend code that fails the pipeline
2. **Local reproduction of a failing build** – to diagnose a pipeline error
3. **Rare infra edits** – changing a Dockerfile, nginx config, or `.gitlab-ci.yml`

None of these justify a full agent with a structured "action → verification → rollback" output. They're skill-level knowledge the frontend developer needs occasionally.

Two options were considered:

1. **Keep the Ops agent**: rewrite its workflow to drop the deploy section, narrow its scope to CI troubleshooting. Agent for a narrow concern.
2. **Delete the Ops agent**: move `docker-workflow` skill to `frontend-dev`, route CI failures through the router to Frontend Dev.

Option 1 keeps the team-topology analogy but pays the cost of an agent (model invocation, context firewall rules, routing path) for ~5% of workflows. Option 2 matches the real workload: frontend devs diagnose their own CI failures, using `docker-workflow` as reference.

## Decision

Delete the Ops agent. Attach `docker-workflow` skill to `frontend-dev`. Router CI-failure path is now "pull job log → Frontend Dev reproduces locally → fix and re-run".

`docker-workflow` skill is trimmed accordingly: Deploy procedures removed, Watchtower behavior documented explicitly, local build reproduction kept, CI stage map kept.

Infra touchpoints (Dockerfile, nginx config, `.gitlab-ci.yml`) require user confirmation and an ADR, because a merge to `main`/`dev` triggers auto-deploy for all contributors. That enforcement is now in the router's rules and `frontend-dev`'s "What you do NOT do" section.

## Consequences

- **Easier**: fewer agent hops per task; CI troubleshooting reads the same skill the frontend dev already uses for local builds; router logic shrinks; no mismatch between agent advice and reality
- **Harder**: if a team member ever does take on manual deploys (e.g. moving off Watchtower, or adding a staging push step), we'd need to re-add the agent or expand Frontend Dev's scope explicitly; the agent's "structured deploy report" format is gone (replaced by Frontend Dev's standard output)
- **Follow-up**: if Watchtower is ever removed or the deploy model becomes manual, supersede this ADR with a new one that restores the Ops agent – don't edit this one in place
