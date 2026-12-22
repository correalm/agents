---
name: qa-flow
description: Generate an interactive QA script (HTML) from a branch's changes or a feature description. Use when the user asks for a "QA", a test/validation plan, a QA flow, or manual validation of a PR/feature. It asks for environment, tone (technical or non-technical tester), and scope (app, web, or both), derives the scenarios from the actual changes, and produces a standardized HTML file with checkboxes, status, and notes. Domain-agnostic; works for any PR. Generated QA content is always in PT-BR.
---

# qa-flow — Standardized QA script

Generates an **interactive QA script in HTML** (checkboxes, pass/fail/blocked status, and
a notes field, all persisted in the browser via localStorage) from the behavior changes
of a PR/feature.

The **deliverable is the HTML file** — the user decides where to save it. The generated
QA content is **always in PT-BR** and uses the fixed `template.html` (same look and
mechanics for every QA); only the scenarios vary.

This skill is **domain-agnostic**: the scenarios come from the real changes in that PR.
Do not assume any specific behavior that is not actually present in the diff or in the
feature description.

## Step 1 — Collect context

Use **AskUserQuestion** (ask the three questions in a single call):

1. **Environment** (single choice): `Staging`, `Production`, `Local`. The user may pick
   "Other" to type an exception. The environment becomes the header note and any
   warnings.
2. **Tone** (single choice):
   - `Non-technical tester` — UI step-by-step, plain language, no jargon, no
     class/command names.
   - `Technical` — may include class/service names, payload inspection, spec commands,
     and items flagged as dev-owned (the `owner` field).
3. **Scope** (single choice): `App`, `Web`, `Both`. Indicates which surface(s) the tester
   will validate on. It implies no specific behavior — it only says where the QA happens.

## Step 2 — Get the source content

By default, **analyze the current branch's diff**:

1. Find the base branch (usually `master` or `main`):
   `git symbolic-ref --short refs/remotes/origin/HEAD`, or assume `master`/`main`.
2. Run `git log --oneline <base>..HEAD` and `git diff <base>...HEAD --stat` for an
   overview.
3. Read the diff of the **functional files** (not specs/fixtures) and identify the
   **user-observable behavior changes**: new flows, business rules, validations, side
   effects, records created/edited/deleted, API/payload contract changes, affected
   screens.

If there is **no branch/diff** (e.g. no own commits over the base), ask the user for a
**feature description** and build the scenarios from it.

Ignore pure refactors (renames, method extraction) that change nothing observable.

## Step 3 — Derive the scenarios

For each behavior change you identified, create a scenario. Scenarios must reflect **what
the PR actually does** — there is no fixed scenario list.

General guidelines:
- Cover the main (happy) path of each changed behavior plus its relevant side effects —
  both what must happen and what must not.
- Add edge/regression cases when the diff suggests risk.
- Restrict the steps to the surface(s) of the chosen **scope**. When a behavior must be
  consistent across more than one surface (scope `Both`), verify it on each.

Adjust by **tone**:
- **Non-technical tester**: `steps` as UI step-by-step and `checks` (expected results) in
  product language. No class names, no commands.
- **Technical**: may add payload inspection, spec commands (in the `code` field), and
  items that depend on the dev (the `owner` field).

Scenario object shape (JS):
- Required: `n` (sequential number), `title`, `desc`, `steps` (array), `checks` (array).
- Optional: `owner` (highlighted HTML), `code` (monospaced block).

## Step 4 — Assemble the HTML

1. Read `template.html` (in this skill's directory).
2. Replace the placeholders:
   - `__DOC_TITLE__` — QA title (goes in `<title>` and the `<h1>`).
   - `__SUBTITLE__` — e.g. `branch: <name>` or the feature reference.
   - `__LEAD__` — HTML paragraph(s) summarizing what the QA validates.
   - `__ENV_NOTE__` — environment note (HTML) derived from Step 1.
   - `__WARNINGS__` — zero or more `<div class="warn">…</div>` blocks for important
     warnings; leave empty if none.
   - `/*__SCENARIOS__*/` — replace with the **JS literal array** of scenarios; the result
     must read `const SCENARIOS = [ {…}, {…} ];`.
   - `__STORAGE_KEY__` — unique kebab-case key, e.g. `qa-<feature-slug>-v1`.
3. `desc`, `title`, `steps`, `checks`, `owner` are JS strings — escape quotes/backticks
   and use inline HTML where useful (`<code>`, `<strong>`). All this text is PT-BR.
4. **Do not change the template's CSS/JS** — that is what keeps every QA standardized.
   Only fill in the placeholders.

## Step 5 — Deliver

1. **Ask the user where to save** the file (or accept a path they already gave). Do not
   impose a directory.
2. Write the HTML to that path (suggest a name like `<SLUG>_QA.html`).
3. The HTML file **is the deliverable**. By default, also **publish it as an artifact**
   (icon: `checklist`) so the user gets a shareable link. Artifacts are created **private**;
   after publishing, tell the user to open the artifact and set it to **Public** in the
   claude.ai UI if they want to share it (a skill cannot set visibility programmatically).
4. For re-edits, reuse the same file (and, if published, republish to the same artifact to
   keep the URL).
