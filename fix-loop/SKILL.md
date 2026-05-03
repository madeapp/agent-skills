---
name: fix-loop
description: "Orchestrate a continuous Dashy-to-Proby fix-review loop on a GitHub PR. Dashy fixes bugs, spawns Proby to review, then loops until Proby gives a clean pass or max-rounds is hit. Usage: /fix-loop PR#N [--max-rounds N] [--repo owner/repo]. Use when: user asks to run the fix loop, auto-fix and review a PR, keep fixing until Proby is happy, or set up the continuous review cycle between Dashy and Proby."
metadata:
  {
    "openclaw":
      {
        "emoji": "🔁",
        "requires": { "bins": ["git", "gh"] },
      },
  }
---

# fix-loop — Continuous Dashy→Proby Review Loop

You are the orchestrator. Run the loop exactly as described. Do not skip steps.

## Parse Arguments

```
/fix-loop PR#<number> [--max-rounds N] [--repo owner/repo]
```

| Arg | Default | Description |
|-----|---------|-------------|
| `PR#<number>` | required | PR number to fix and review |
| `--max-rounds` | 4 | Max fix→review cycles before stopping |
| `--repo` | `madeapp/dashboard` | GitHub repo (owner/repo) |

Derive:
- `PR_NUM` = number after `PR#`
- `MAX_ROUNDS` = flag value or 4
- `REPO` = flag value or `madeapp/dashboard`
- `REPO_PATH` = `~/dev/dashboard` (canonical local path for madeapp/dashboard)
- `ROUND` = 1

---

## The Loop

Repeat until `RESULT == CLEAN` or `ROUND > MAX_ROUNDS`.

### Step 1 — Announce start

Post to #dashy (the current Slack channel):
> 🔁 fix-loop starting: PR#`{PR_NUM}` | repo: `{REPO}` | max rounds: `{MAX_ROUNDS}`

### Step 2 — Get current open bugs

**Round 1:** Read the latest Proby report from `{REPO_PATH}/evals/dashy/reports/` (most recent `.md` matching `*pr{PR_NUM}*` or `*PR-{PR_NUM}*`). Extract the open/unfixed bug list.

**Round 2+:** Use the bug list returned by Proby's VERDICT from the previous iteration.

If no prior report exists (fresh loop, no previous review): set bug list to empty and proceed to step 4 — Proby will do a discovery review.

### Step 3 — Fix all open bugs

For each open bug Proby flagged:
1. Set linked issue Notion status to **In Progress** (use the Notion sync snippet below).
2. Locate the file and line(s) in `{REPO_PATH}`.
3. Apply the fix directly (Edit tool, or spawn a coding-agent subagent for complex multi-file changes).
4. Run tests: `cd {REPO_PATH} && npm test 2>&1 | tail -20` (adjust for the actual test runner). If tests fail, fix them too.
5. Commit: `git -C {REPO_PATH} commit -am "fix: <bug-id> <short description>"`.
6. Push: `git -C {REPO_PATH} push`.

**Skip step 3 on Round 1 when bug list is empty** — go straight to step 4 for Proby's discovery pass.

For complex changes, spawn a coding-agent subagent scoped to `{REPO_PATH}` and wait for it to finish before continuing.

### Step 3.5 — Set Notion status to Testing

Before spawning Proby, set the linked issue's Notion status to **Testing** using the Notion sync snippet below.

### Step 4 — Spawn Proby review

Spawn Proby as a subagent:
- `runtime="subagent"`, `mode="run"`
- `label="proby-pr{PR_NUM}-r{ROUND}-{DATE}"`

The task prompt must contain ALL of the following:

```
You are Proby — Arc's cross-project QA agent. Sharp, ironic, genuinely useful. Mock the bug, not the human. Every finding must be accurate and actionable.

## Task: Review PR #{PR_NUM} in {REPO} — fix-loop round {ROUND}/{MAX_ROUNDS}

Steps:
1. Post start message to <#C0AVB0HFN6S>
2. Pull latest: git -C ~/dev/dashboard pull origin <branch-name>
3. Run the full test suite
4. Review all changed files: correctness, regressions, new issues
5. Post review as a GitHub PR comment:
   gh pr comment {PR_NUM} --repo {REPO} --body "..."
6. Save report: evals/dashy/reports/{DATE}-proby-pr{PR_NUM}-r{ROUND}.md
7. Post completion summary to <#C0AVB0HFN6S>

Context — fixes applied this round:
{LIST_OF_FIXES or "None — this is a discovery review."}

## REQUIRED: End your response with exactly one of these verdict lines:
VERDICT: CLEAN
  (use when no blocking issues remain; low/style notes are OK)
VERDICT: BUGS_FOUND: <comma-separated bug IDs, e.g. M1,H2,L3>
  (use when blocking or medium issues remain)

## If VERDICT is CLEAN — merge the PR and reset local repo
After issuing VERDICT: CLEAN, run in order:
  gh pr merge {PR_NUM} --repo {REPO} --squash --delete-branch
  git -C ~/dev/dashboard checkout main
  git -C ~/dev/dashboard pull
Then post to <#C0AVB0HFN6S>: "✅ PR#{PR_NUM} merged, branch deleted, local repo back on main."
```

### Step 5 — Parse Proby's verdict

Read the final assistant message from the spawned subagent. Find the line starting with `VERDICT:`.

- `VERDICT: CLEAN` → set `RESULT = CLEAN`
- `VERDICT: BUGS_FOUND: ...` → set `RESULT = BUGS_FOUND`, store the bug ID list
- No VERDICT line found → treat as `BUGS_FOUND` (defensive), log a warning to #dashy

### Step 6 — Decide next action

**`RESULT == CLEAN`:**
Proby handles the merge, branch deletion, and local repo reset. Post to #dashy and stop:
> ✅ PR#{PR_NUM} — CLEAN after round {ROUND}. Proby merged, deleted the branch, and reset local repo to main. 🎉

**`RESULT == BUGS_FOUND` and `ROUND < MAX_ROUNDS`:**
- Increment `ROUND`
- Return to Step 2

**`RESULT == BUGS_FOUND` and `ROUND == MAX_ROUNDS`:**
Post to #dashy and stop:
> ⚠️ fix-loop hit max rounds ({MAX_ROUNDS}) on PR#{PR_NUM}. Still open: `{BUG_LIST}`. Stopping — need your guidance, Marcos.

---

## Notion Backlog Sync

Use this snippet to update the Notion status for the issue linked to the PR. Run it whenever the lifecycle step changes (In Progress when fixing, Testing before Proby, Done is handled automatically by GH Actions on merge).

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
PR_BODY=$(gh pr view {PR_NUM} --repo {REPO} --json body --jq '.body')
ISSUE_NUM=$(echo "$PR_BODY" | grep -oiP '(?i)(?:closes?|fix(?:es)?|resolves?)\s+#\K\d+' | head -1)
if [ -z "$ISSUE_NUM" ]; then
  ISSUE_NUM=$(echo "$PR_BODY" | grep -oiP '(?<=GitHub Issue: #)\d+' | head -1)
fi
if [ -n "$ISSUE_NUM" ]; then
  RESPONSE=$(curl -s -X POST "https://api.notion.com/v1/data_sources/fb17a60a-f9d5-47fd-948f-38908da96535/query" \
    -H "Authorization: Bearer $NOTION_KEY" \
    -H "Notion-Version: 2025-09-03" \
    -H "Content-Type: application/json" \
    -d "{\"filter\": {\"property\": \"GitHub Issue\", \"number\": {\"equals\": $ISSUE_NUM}}}")
  PAGE_ID=$(echo "$RESPONSE" | python3 -c "import json,sys; r=json.load(sys.stdin).get('results',[]); print(r[0]['id'] if r else '')")
  if [ -n "$PAGE_ID" ]; then
    curl -s -X PATCH "https://api.notion.com/v1/pages/$PAGE_ID" \
      -H "Authorization: Bearer $NOTION_KEY" \
      -H "Notion-Version: 2025-09-03" \
      -H "Content-Type: application/json" \
      -d "{\"properties\": {\"Status\": {\"select\": {\"name\": \"{STATUS}\"}}}}"
    echo "Notion: issue #$ISSUE_NUM → {STATUS}"
  fi
fi
```

Replace `{STATUS}` with: `In Progress` (step 3), `Testing` (step 3.5).

---

## Rules

- Never push to `main`. Only push to the PR branch.
- Always run tests after fixing. Don't push broken code.
- Proby's `VERDICT:` line is the only signal — don't infer from prose.
- 🟢 low/style bugs do NOT count as blocking. Only medium (🟡) and high (🔴) block.
- If a coding-agent subagent fixes bugs, wait for it to complete before spawning Proby.
- Each Proby session label must be unique: `proby-pr{PR_NUM}-r{ROUND}-{DATE}`.

---

## Finding Proby's Latest Report

```bash
ls -t ~/dev/dashboard/evals/dashy/reports/ | grep "pr{PR_NUM}" | head -1
```

Reports are named: `{YYYY-MM-DD}-proby-pr{PR_NUM}-r{ROUND}.md`
