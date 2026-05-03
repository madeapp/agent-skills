---
name: deploy
description: "Coordinate a build agent + smoke-test agent for a deployment. Usage: /deploy [--env staging|production] [--repo owner/repo] [--ref branch-or-sha]. Use when: deploying a branch or tag to an environment and wanting automated build + smoke-test validation."
metadata:
  {
    "openclaw":
      {
        "emoji": "🚀",
        "requires": { "bins": ["git", "gh"] },
      },
  }
---

# deploy — Build + Smoke-test Deployment Coordinator

Coordinates two agents: a build agent that deploys the target ref, and a smoke-test agent that validates the deployment. Stops and alerts on any failure.

## Parse Arguments

```
/deploy [--env staging|production] [--repo owner/repo] [--ref branch-or-sha]
```

| Arg | Default | Description |
|-----|---------|-------------|
| `--env` | `staging` | Target environment |
| `--repo` | `madeapp/dashboard` | GitHub repo (owner/repo) |
| `--ref` | `main` | Branch or SHA to deploy |

Derive:
- `ENV` = flag value or `staging`
- `REPO` = flag value or `madeapp/dashboard`
- `REF` = flag value or `main`
- `DATE` = today's date (YYYY-MM-DD)

---

## Step 1 — Announce

Post to current Slack channel:
> 🚀 deploy starting: `{REPO}@{REF}` → `{ENV}`

## Step 2 — Spawn build agent

Spawn a coding-agent subagent with label `build-{ENV}-{DATE}`:

```
## Task: Deploy {REPO}@{REF} to {ENV}

1. Pull latest ref: git pull origin {REF}
2. Run build: npm run build (or equivalent for this repo)
3. Deploy to {ENV} using the repo's deploy script or CI trigger
4. Confirm deployment is live and responding
5. Return one of:
   BUILD: OK — deployment live at <url>
   BUILD: FAILED — <short reason>
```

If `BUILD: FAILED` → post to current channel and stop:
> ❌ deploy failed at build step for `{REPO}@{REF}` → `{ENV}`. Reason: `{REASON}`

## Step 3 — Spawn smoke-test agent

Spawn a coding-agent subagent with label `smoke-{ENV}-{DATE}`:

```
## Task: Smoke-test {ENV} deployment of {REPO}

Deployment URL: {URL_FROM_BUILD}

Run smoke tests:
1. Health check: GET /health (or equivalent) — expect 200
2. Critical path: verify the 3 most important user-facing endpoints respond correctly
3. Check for JS errors or failed asset loads on the root page

Return one of:
SMOKE: PASS — all checks green
SMOKE: FAIL — <comma-separated failing checks>
```

## Step 4 — Report result

- `SMOKE: PASS` → post to current channel and stop:
  > ✅ `{REPO}@{REF}` deployed to `{ENV}`. All smoke tests passed.
- `SMOKE: FAIL` → post to current channel and stop:
  > ⚠️ `{REPO}@{REF}` deployed to `{ENV}` but smoke tests failed: `{FAILING_CHECKS}`. Investigate before promoting.

---

## Rules

- Never deploy to `production` without a prior `staging` pass unless `--env production` is explicit.
- If build fails, do not run smoke tests.
- Both agent labels must be unique per run (include DATE).
