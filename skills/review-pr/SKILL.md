---
name: review-pr
description: List and address PR review comments one at a time — show file, propose fix, wait for approval, run specs, commit
argument-hint: [pr-number]
---

# Review PR

Address all open review comments on the current branch's PR.

- If `$ARGUMENTS[0]` is provided, use it as the PR number.
- Otherwise, find the PR automatically via `gh pr list --head <current-branch>`.

## Step 1 — List all comments

Fetch inline review comments and review body using:

```bash
gh api repos/{owner}/{repo}/pulls/{pr}/comments
gh api repos/{owner}/{repo}/pulls/{pr}/reviews
```

Present all comments to the user in a numbered list with:
- File path and line number (as a clickable markdown link)
- Reviewer name
- Comment body (translated to English if needed)
- Whether it is a required change or a suggestion

Ask the user if they want to skip any before starting.

## Step 2 — Tackle one comment at a time

For each comment, in order:

### 2a. Show context

Read the referenced file around the flagged line. Display the relevant code and a clear explanation of what the reviewer is asking.

### 2b. Propose the fix

Show a before/after diff of the proposed change. Do NOT apply anything yet.

If the fix affects other files (callers, tests), list all files that will need to change and describe how.

**Wait for the user to approve before proceeding.**

### 2c. Apply the fix

After approval, apply all changes across every affected file.

### 2d. Run specs

Identify the relevant Jest project(s) for the changed files and run only those:

```bash
npm test -- --selectProjects <project> --testPathPattern "<pattern>" --no-coverage
```

- If tests fail, diagnose and fix before moving on. Do not retry the same failing command blindly.
- If tests pass, proceed to commit.

### 2e. Commit

Stage only the files changed for this comment and commit with a descriptive message:

```bash
git add <files>
git commit -m "refac: <short description>

<optional body>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>"
```

Then move to the next comment.

## Rules

- **Never apply a change without explicit user approval.**
- **Never commit without running specs first.**
- **Never batch multiple comments into one step** — one comment = one approval cycle = one commit.
- Suggestions (non-blocking comments) must still be shown and approved before acting on them.
- If a comment requires changes to callers or tests, include them in the same approval cycle and commit.
- Identify the correct Jest project by checking `jest.config.json` projects and the relevant screen/hook directory.
- All commit messages use `refac:` prefix and follow the existing style in `git log`.
- After all comments are addressed, remind the user to push if they haven't yet.
