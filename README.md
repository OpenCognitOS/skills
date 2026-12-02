# OpenCognit Skills

Agent skills from the team behind [OpenCognit](https://opencognit.com), the desktop app for running coding agents side by side.

Each folder is a skill: a `SKILL.md` with instructions a coding agent loads when the task fits. They work with Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode and other agents that support skills.

| Skill | What it does |
|---|---|
| [safe-git](safe-git/SKILL.md) | Rules for committing, branching and pushing safely: secret checks, no force-push, no destructive commands without asking. |
| [team-delegation](team-delegation/SKILL.md) | Split a goal into tasks for several agents, avoid conflicts, report back. |
| [sober-copy](sober-copy/SKILL.md) | Product and docs text that sounds technical and human, not like AI hype. |
| [release-notes](release-notes/SKILL.md) | Turn git history into clear release notes for users. |

## Install

**In OpenCognit:** open Skills → Recommended and click install.

**With the skills CLI:**

```bash
npx skills add OpenCognitOS/skills
```

**By hand:** copy a skill folder into your agent's skills directory, for example `~/.claude/skills/safe-git/`.

## License

MIT
