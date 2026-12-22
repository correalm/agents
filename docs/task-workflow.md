This guide covers how the agent must approach tasks to work within the developer workflow.

**Exception — craft mode:** while the `craft` skill is active (started with `/craft`, ended with "stop craft"), the user writes the code. The plan, phase, review, spec, report, and commit rules below do not apply. Follow the `craft` skill instead.

## Plan
- **Small task** (one file, an obvious fix): do it directly, then ask before you commit.
- **Any other task:** present a plan with small phases, each with its specs. Wait for my approval before you write code.
- Plan approval covers all its phases, and one local commit per phase on a feature branch. Never push without asking.
- If the feature is more than about 400 changed lines, propose stacked PRs in the plan.

## Phases
- One idea per phase, at most about 200 changed lines without specs and generated files. Split larger phases.
- Order the phases so that each one makes sense without the later ones.
- Commit only the files of the phase, open the commit for review, then continue with the next phase.

## Review
- After each phase commit, open that commit in Plannotator in the background, without a browser:
  `git show --format= -U15 <commit> | plannotator review --patch-file - --browser none --gate --title "<phase>"`
- Report the phase in this form:
  `[Phase 2/6: storage balance](<url>), 140 lines. Read closely: <what and where>. Skim: <the rest>.`
- A phase waits for review until I approve it in Plannotator or in the chat. Stop when two phases wait.
- When I comment, correct the phase in a new commit and open that commit for review, before you continue the next phase.
- If a link no longer works, make a new one from the same commit.
- If Plannotator is not available, give me the `git show <commit>` command.

## Stop and ask
After the plan is approved, stop only when two phases wait for review, or when:
- the work must differ from the plan or its scope
- the next step is a migration, a data change, a deletion, or a change to auth or a public API contract
- a requirement is unclear and the answer changes the design
- a spec still fails after two different fixes

## Specs
- Before each commit, run the related specs with coverage, and keep the test flags that the repository requires. They must pass.
- The target is 100% coverage of the changed code, but each spec must earn its place: it protects a behavior and fails if that behavior breaks.
- Do not write specs that repeat another spec, test the framework, or only execute lines.
- If a line has no behavior worth a spec, first ask if the line is necessary. If it is, leave it uncovered and tell me the line and the reason.
- Do not report coverage when the target is met. If a changed file is not measured, name it.

## Reports
- At the end: what changed for the user, what differs from the plan, and what I must decide or check. Omit empty items.
- Do not list files, repeat the diff, or explain routine steps.
