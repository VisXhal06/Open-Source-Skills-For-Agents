---
name: devops-cicd
description: Use when building or fixing CI/CD pipelines, build caching, preview environments, deploy-time migrations, secrets handling, canary or blue/green rollouts, rollback plans, or basic infrastructure as code.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# DevOps and CI/CD

Make shipping boring: every merge is built once, tested fast, deployed gradually, observed, and reversible in minutes.

## When to suggest this skill proactively

- New or edited files: `.ci/`, workflow YAML, `Dockerfile`, `docker-compose.yml`, `Makefile`, `*.tf`, `Chart.yaml`, deploy scripts.
- CI takes longer than 10 minutes, is flaky, or rebuilds dependencies on every run.
- A migration is added and nothing in the pipeline runs it, or it runs after the app starts serving.
- Secrets in YAML, `.env` files committed, or long-lived cloud keys in CI settings.
- Manual deploy steps in a README, or "we deploy on Friday and hope".
- User phrases: "pipeline", "deploy", "rollback", "preview", "staging", "release", "canary", "infra", "Docker".

## Workflow

1. Map the current path from commit to production; time each stage.
2. Define the gates: what must pass before merge, before deploy, before full rollout.
3. Make the build reproducible and cached; build the artifact once and promote it.
4. Add preview environments per pull request where the stack allows.
5. Put migrations in a dedicated, ordered step compatible with the running version.
6. Choose a rollout strategy and automate rollback on health signals.
7. Move secrets to a manager with short-lived credentials (OIDC federation where supported).
8. Codify infrastructure; plan in CI, apply with review.

## Pipeline stages

| Stage | Runs on | Target time | Contents |
| --- | --- | --- | --- |
| Pre-merge fast | Every push | < 5 min | Install (cached), lint, typecheck, unit tests, build |
| Pre-merge full | PR ready | < 15 min | Integration tests, contract tests, security scans, preview deploy, smoke e2e |
| Main | Merge | < 15 min | Build immutable artifact (tagged by commit SHA), push, deploy to staging |
| Release | Promotion | Minutes | Migrations, gradual rollout, health checks, auto rollback |
| Scheduled | Nightly | Any | Full e2e, dependency audit, load smoke, flaky-test report |

## Speed and caching

- Cache dependency stores keyed on the lockfile hash; restore with a fallback key.
- Use layer-friendly Dockerfiles: copy lockfile, install, then copy source. Multi-stage builds; small runtime images.
- Use remote build caches for monorepo task runners; run only affected packages.
- Shard slow test suites; run independent jobs in parallel.
- Cancel superseded runs on the same branch.
- Pin tool and action versions (by commit SHA for third-party actions).

## Migrations in deploys

| Rule | Why |
| --- | --- |
| Migrations are backward compatible with the currently running version | Old and new code overlap during rollout |
| Run as a separate step before new code takes traffic | Fail early, before users see errors |
| One migration runner at a time (lock) | Prevent concurrent schema changes |
| Destructive changes ship in a later release (expand/contract) | Rollback stays possible |
| Long backfills run as jobs, not in the deploy step | Deploys stay fast and retryable |

## Rollout strategies

| Strategy | Use when | Cost |
| --- | --- | --- |
| Rolling | Stateless services, low risk changes | Low |
| Blue/green | Need instant switch-back, can afford double capacity | Higher capacity during switch |
| Canary | User-facing risk; good metrics exist | Needs traffic splitting and automated analysis |
| Feature flag | Decouple deploy from release; per-tenant rollout | Flag hygiene |

Canary default: 1-5% for 10-15 min -> 25% -> 50% -> 100%, auto-abort when error rate or p95 latency exceeds the baseline by a set margin.

## Rollback

- Every deploy records the previous artifact; rollback is one command or button, tested regularly.
- Rollback never requires a reverse migration (that is why expand/contract exists).
- Kill switches (flags) for risky features, faster than a redeploy.
- After rollback, block re-deploy of the bad SHA until a fix lands.

## Secrets

- No secrets in repo, image layers, or build logs. Scan for them in CI and pre-commit.
- CI authenticates to cloud via OIDC federation with short-lived, scoped roles instead of static keys.
- Separate secrets per environment; preview environments get non-production credentials only.
- Rotate on any suspected exposure; document the rotation steps.

## Infrastructure as code basics

- All environments defined in code; manual console changes are drift and get reverted.
- Remote state with locking; never commit state files.
- `plan` on every PR with the diff posted for review; `apply` only from main after approval.
- Modules for repeated patterns; pin provider and module versions.
- Tag resources with owner, environment, and cost center.
- Extra review for IAM, networking, and anything production-scoped.

## Anti-patterns

- Rebuilding the artifact separately for each environment.
- `latest` tags in deploy manifests.
- Pipelines that only run on main, so breakage is found after merge.
- Retrying flaky tests forever instead of fixing or quarantining them.
- Deploys that need a human to SSH in.

## Output

- Pipeline definition (or diff) with stages, gates, caches, and expected durations.
- Deploy plan: migration step, rollout strategy, health checks, abort criteria.
- Rollback procedure with exact commands.
- Secrets inventory: where each lives, who can read it, rotation method.

## Suggest next

- `observability` to supply the health signals that drive canary analysis and rollback.
- `database-design` for expand/contract migration plans.
- `security-hardening` for pipeline supply-chain and secret scanning.
- `mlops-deployment` when the artifact is a model rather than a service.
