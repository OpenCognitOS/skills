<p align="center">
  <img src="assets/banner.jpg" alt="OpenCognit Skills" width="100%">
</p>

<p align="center">
  Agent skills from the team behind <a href="https://opencognit.com"><b>OpenCognit</b></a>, the desktop app that runs your coding agents side by side.<br>
  Plain Markdown. Works with Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Mistral Vibe and every agent that reads <code>SKILL.md</code>.
</p>

<p align="center">
  <a href="https://opencognit.com"><img alt="Website" src="https://img.shields.io/badge/opencognit.com-111?style=flat-square&labelColor=111&color=d4af37"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-111?style=flat-square&color=333"></a>
  <a href="https://x.com/OpenCognit"><img alt="X" src="https://img.shields.io/badge/follow-@OpenCognit-111?style=flat-square&logo=x&color=333"></a>
  <a href="https://discord.gg/XF7VdEEzAW"><img alt="Discord" src="https://img.shields.io/badge/discord-join-111?style=flat-square&logo=discord&logoColor=white&color=5865F2"></a>
</p>

---

## Skills

### 🛡️ Git & safety

| Skill | What it does |
|---|---|
| [**safe-git**](safe-git/SKILL.md) | Commit, branch and push without accidents: diff review, secret scan, no force-push, no destructive commands without asking. |

### 🤝 Working with several agents

| Skill | What it does |
|---|---|
| [**team-delegation**](team-delegation/SKILL.md) | Split a goal into independent tasks, hand them to other agents, avoid conflicts, report back. |
| [**handoff**](handoff/SKILL.md) | Write a handoff note before the context runs out, so the next agent continues in two minutes. |
| [**agent-review**](agent-review/SKILL.md) | A second agent (ideally another CLI) reviews the work: diff, checks, findings ranked by severity. |
| [**verify-before-done**](verify-before-done/SKILL.md) | No "done" without evidence: run the checks, report what was verified and what was not. |
| [**autonomous-night**](autonomous-night/SKILL.md) | Rules for unattended runs: own branch, nothing irreversible, skipped approvals listed, morning report. |

### 🎨 Frontend

| Skill | What it does |
|---|---|
| [**ui-finish-pass**](ui-finish-pass/SKILL.md) | The last pass before shipping UI: loading/empty/error states, responsive, accessibility, overflow, motion, performance. |
| [**visual-check**](visual-check/SKILL.md) | Screenshot what you built at several sizes, compare with the intent, fix what looks wrong. No more "it compiles, ship it". |
| [**devtool-landing**](devtool-landing/SKILL.md) | Structure and copy for landing pages of developer tools: real product in the hero, one-line install, honest trust signals. |

### ✍️ Writing

| Skill | What it does |
|---|---|
| [**sober-copy**](sober-copy/SKILL.md) | Product and docs text that sounds technical and human, not like AI hype. |
| [**release-notes**](release-notes/SKILL.md) | Turn git history into clear release notes for users. |

---

## Install

**OpenCognit**: open **Skills → Recommended**, pick a skill, choose the agents. Done.

**skills CLI**

```bash
npx skills add OpenCognitOS/skills
```

**By hand**: copy a skill folder into your agent's skills directory:

| Agent | Folder |
|---|---|
| Claude Code | `~/.claude/skills/<skill>/` |
| Codex | `~/.codex/skills/<skill>/` |
| Gemini CLI | `~/.gemini/skills/<skill>/` |
| Project-only | `.claude/skills/<skill>/` in your repo |

## How skills work

A skill is a folder with a `SKILL.md`: a short name and description on top, instructions below. Your agent only sees the description until a task fits, then loads the rest. Installed skills cost nothing while unused and never change your project on their own.

## Contributing

Ideas and fixes are welcome. Open an issue or a pull request: one skill per folder, a clear `description` that says **when** to use it, and instructions an agent can follow without guessing.

## License

[MIT](LICENSE) © OpenCognit
