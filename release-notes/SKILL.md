---
name: release-notes
description: Turn git history into clear release notes and changelog entries for users. Use when preparing a release, writing a changelog, a "what's new" section or a release post from commits, tags or merged pull requests.
---

# Release notes

Commits are written for developers; release notes are written for users. This skill turns one into the other.

## 1. Collect the changes

```bash
git describe --tags --abbrev=0          # last tag
git log <last-tag>..HEAD --oneline --no-merges
```

Also look at merged pull request titles and descriptions if available (`gh pr list --state merged --search "merged:>YYYY-MM-DD"`).

## 2. Sort and filter

Group every user-visible change into:

- **New**: features the user can now do
- **Improved**: existing features that work better or faster
- **Fixed**: bugs the user could have noticed

Drop internal changes (refactors, CI, dependency bumps, tests) unless they change behaviour, performance or security. Merge related commits into one entry.

## 3. Write each entry

- Start with what the user notices, not with what the code does. "Sessions now survive an app restart" not "Persist PTY state in session-store".
- One or two sentences. Mention where to find it (menu, setting, shortcut) if not obvious.
- Use the product's terms, not internal module names.
- Credit contributors if the project does that.
- Flag breaking changes and required actions at the top, clearly.

## 4. Format

```markdown
## <version> — <date>

<One-sentence summary of the release.>

### New
- **<Feature name>**: <what the user can do now>.

### Improved
- ...

### Fixed
- ...
```

Keep the language sober (no hype words). Every claim must match what was actually shipped: if unsure whether a change is in this release, check the tag, do not guess.
