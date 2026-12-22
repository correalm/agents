---
name: semantic-commits
description: Analyze uncommitted changes, group them into logical semantic commits, and execute them one by one after user approval
argument-hint: (no arguments)
---

# Semantic Commits

Split all uncommitted changes into a series of focused, semantically meaningful commits.

**Exception:** phase commits of an approved plan (`task-workflow.md`) do not use this skill. The plan approval covers them.

## Step 1 — Inspect the working tree

Run:

```bash
git status --short
git diff --stat HEAD
git log --oneline -5
```

Gather:
- All modified tracked files and their diffs
- All untracked files (shown with `??`)
- Recent commit message style to match tone and prefix conventions

## Step 2 — Identify what to exclude

Before grouping, flag anything that should **not** be committed in this session:

- **Dev leftovers**: hardcoded IDs, `console.log`, debug flags — ask the user if they should be reverted before proceeding
- **Unrelated housekeeping**: `Podfile.lock`, `.gitignore` changes, lock files — note them and ask if they should be committed separately or skipped
- **Untracked unrelated files**: tooling configs (`mise.toml`), IDE folders, docs unrelated to this feature — note and skip

## Step 3 — Propose commit groups

Group the remaining changes by **semantic responsibility**. Each group becomes one commit. Typical layers (adapt to what's actually changed):

| Layer | What belongs here |
|---|---|
| Model / domain | Model class changes + their tests |
| State / store | Atom, reducer, or store functions + exports |
| Hook | Hook wrapping the store actions |
| Components | New or modified UI components + their tests + barrel export update |
| i18n | Translation files only |
| Integration | Screen/form wiring everything together |
| Config / infra | Jest configs, navigation registration, subscription registration |

Rules for grouping:
- Keep model + model test in the **same** commit (spec lives with the unit it tests)
- Keep component + component test in the **same** commit
- If a store and its hook are trivially small, they may be merged — otherwise keep separate
- i18n keys are always their own commit
- The "integration" commit (the screen that wires everything) comes **last**

Present the proposed groups as a numbered list, each showing:
- Proposed commit message
- Files to be staged

**Wait for the user to approve or adjust the grouping before proceeding.**

## Step 4 — Execute commits one by one

For each approved group, in order:

### 4a. Stage the files

```bash
git add <file1> <file2> ...
```

For new untracked files/directories, use `git add <path>/` to stage the whole directory.

### 4b. Commit

```bash
git commit -m "<type>(<scope>): <short description>"
```

Match the `type` and `scope` to the existing log style (check `git log --oneline`). Common types: `feat`, `fix`, `refac`, `spec`, `chore`.

### 4c. Confirm and move on

Show the resulting commit hash and message, then proceed to the next group without pausing.

## Step 5 — Summary

After all commits, show:
- `git log --oneline` for the range of new commits
- Any files intentionally left uncommitted and why

## Rules

- **Never commit without the user approving the proposed grouping first.**
- **Never batch unrelated changes into a feature commit** — housekeeping belongs in its own commit or not at all.
- **Never amend existing commits** — always create new ones.
- A commit must compile and pass its relevant tests in isolation — if a group depends on another, order them so dependencies come first.
- Do not run tests unless the user asks — this skill is about commit organization, not CI.
- If a dev leftover is found, always propose reverting it before grouping. Do not silently include it in a commit.