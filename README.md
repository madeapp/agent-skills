# agent-skills

Shared cross-agent skills for the MadeApp agent fleet. Each skill defines a protocol that any OpenClaw agent can invoke — not tied to a single agent's install.

## Skills

| Skill | Description |
|-------|-------------|
| [`fix-loop`](fix-loop/SKILL.md) | Continuous Dashy→Proby fix-review loop until CLEAN or max rounds |
| [`code-review`](code-review/SKILL.md) | One-shot Proby PR review with verdict |
| [`deploy`](deploy/SKILL.md) | Build + smoke-test deployment coordinator |
| [`gh-issues-triage`](gh-issues-triage/SKILL.md) | Fan out GitHub issues to parallel coding agents |

## Structure

Each skill lives in its own directory with a `SKILL.md` following the [OpenClaw AgentSkills spec](https://openclaw.dev/skills).

## Usage

Install a skill into an OpenClaw agent by copying or symlinking the skill directory into the agent's `skills/` path, or configure `skills_path` in the agent's OpenClaw settings to point here.
