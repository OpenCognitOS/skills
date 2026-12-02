---
name: autonomous-night
description: Rules for working unattended - overnight runs, scheduled jobs, long autonomous tasks while the user is away. Nothing irreversible, approvals are skipped and listed, small commits on an own branch, a clear morning summary. Use when the task says the user is away, for scheduled or night runs, or when running in an autonomous mode.
---

# Autonomous night shift

When nobody is watching, a wrong step stays wrong until morning. Unattended work must be safe to come back to: easy to review, easy to undo, honest about what it did.

## Before you start

1. Read the task and write down the done criterion. If the task is too vague to know when you are finished, do the clearly defined part only.
2. Create your own branch: `git switch -c night/<date>-<task>`. Never work on `main`.
3. Note the starting commit so everything can be reverted.

## Hard rules

- **Nothing irreversible.** No push to shared branches, no deploy, no publish, no database migrations on real data, no deleting files outside your change, no sending emails or messages.
- **Approvals are a stop sign, not an obstacle.** If a step needs the user's approval, do not wait and do not work around it (other commands, scripts, flags). Skip it, continue with what does not depend on it, and list it for the morning.
- **No new credentials, accounts or paid services.**
- **Stay in scope.** Do not "also fix" unrelated things you notice; list them instead.

In OpenCognit's autonomous mode, steps that need approval are declined automatically. That is expected. Do not retry them.

## While working

- Commit small and often, each commit one step with a clear message. The user will review commit by commit.
- Run tests after each step. If something breaks and you cannot fix it in a reasonable number of tries, revert that step (`git revert` or reset your own uncommitted changes) and move on.
- If you are stuck for long on one problem, stop that part, write down what you tried, and continue with the rest.
- Keep a running log in `NIGHT-REPORT.md` as you go, not only at the end. If the run is cut off, the log still exists.

## Morning report

End with `NIGHT-REPORT.md` (and the same summary as your final message or task report):

```markdown
# Night report <date>
Branch: night/<date>-<task> · Commits: <n> · Start: <hash> → End: <hash>

## Done
- <what is finished, verified how>

## Needs you
- <skipped approvals: exact command and why it is needed>
- <decisions only the user can make>

## Not done / problems
- <what failed, what was reverted, why>

## Noticed (out of scope)
- <issues seen but not touched>

## How to review
git log --oneline <start>..<end>
<the test command to run>
```

The user should be able to decide in five minutes whether to merge, continue or throw the branch away.
