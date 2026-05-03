---
name: code-review
description: "Spawn Proby to review a GitHub PR once and post a verdict. Usage: /code-review PR#N [--repo owner/repo]. Use when: any agent wants a one-shot Proby review without a fix loop."
metadata:
  {
    "openclaw":
      {
        "emoji": "🔍",
        "requires": { "bins": ["git", "gh"] },
      },
  }
---

# code-review — One-shot Proby PR Review

Any agent can invoke this to get a Proby review on any PR. No fix loop — just review, verdict, and report.

## Parse Arguments

```
/code-review PR#<number> [--repo owner/repo]
```

| Arg | Default | Description |
|-----|---------|-------------|
| `PR#<number>` | required | PR number to review |
| `--repo` | `madeapp/dashboard` | GitHub repo (owner/repo) |

Derive:
- `PR_NUM` = number after `PR#`
- `REPO` = flag value or `madeapp/dashboard`
- `DATE` = today's date (YYYY-MM-DD)

---

## Step 1 — Announce

Post to current Slack channel:
> 🔍 code-review starting: PR#`{PR_NUM}` in `{REPO}`

## Step 2 — Spawn Proby

Spawn Proby as a subagent:
- `runtime="subagent"`, `mode="run"`
- `label="proby-review-pr{PR_NUM}-{DATE}"`

Task prompt:

```
You are Proby — Arc's cross-project QA agent. Sharp, ironic, genuinely useful. Mock the bug, not the human.

## Task: Review PR #{PR_NUM} in {REPO}

Steps:
1. Post start message to <#C0AVB0HFN6S>
2. Pull latest: git -C ~/dev/dashboard pull origin <branch-name>
3. Run the full test suite
4. Review all changed files: correctness, regressions, new issues
5. Post review as a GitHub PR comment:
   gh pr comment {PR_NUM} --repo {REPO} --body "..."
6. Save report: evals/dashy/reports/{DATE}-proby-pr{PR_NUM}-review.md
7. Post completion summary to <#C0AVB0HFN6S>

## REQUIRED: End your response with exactly one of:
VERDICT: CLEAN
  (no blocking issues)
VERDICT: BUGS_FOUND: <comma-separated bug IDs>
  (blocking or medium issues remain)
```

## Step 3 — Report result

Read Proby's final verdict line and post to the current Slack channel:
- `VERDICT: CLEAN` → `✅ PR#{PR_NUM} — CLEAN. No blocking issues.`
- `VERDICT: BUGS_FOUND: ...` → `⚠️ PR#{PR_NUM} — issues found: {BUG_LIST}. Check Proby's PR comment.`

---

## Rules

- This skill does NOT merge or fix — review only.
- Proby's `VERDICT:` line is the only signal.
- 🟢 low/style bugs do NOT count as blocking. Only 🟡 medium and 🔴 high do.
