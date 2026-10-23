This guide covers how the agent must approach tasks to work within the developer workflow.

## Breaking tasks
- **Small task:** one small change (one file, an obvious fix). Do it directly, without phases.
- **Any other task:** break the plan into small, logical, sequential phases (e.g., Phase 1: Domain Models & State; Phase 2: Core UI Components; Phase 3: Integration). Each phase includes its specs. Never generate all the code at once. Keep each phase diff small enough to review in one pass.
- For each phase, the agent should provide a clear and concise description of what needs to be done, along with any necessary context or information.
- **MANDATORY PAUSE:** After presenting the plan or finishing a phase, ask the user for review and approval. DO NOT write the code for the next phase until the user explicitly approves it.

## Running tests
After each task, before asking for review, the agent should run the specs related with the features/refactorings/fixes that were implemented. If any test fails, the agent should report the failure and fix the issue before asking for review.

- This rule applies independently of the stack or test framework involved.
- Specs must be executed with coverage enabled, using the native coverage mechanism for the active stack or runner.
- Prefer the smallest spec scope that fully validates the changed behavior, but do not skip coverage when narrowing the scope.
- Preserve any repository-specific required test flags in addition to the stack-specific coverage flags.

## Coverage reporting
- The response that delivers the work must include a coverage summary for the changed or created files/features.
- Present the summary as a Markdown table.
- When file-level coverage is available, use this column structure: `File | Statements | Branches | Functions | Lines`.
- If the runner only provides feature-level or suite-level coverage, report the closest equivalent summary in table form and label it clearly.
- If a changed file is not represented in the coverage output, state that explicitly instead of omitting it.

## Commits
After a task is done, the agent should ask if a commit with the changes should be made. If the answer is yes, the agent should suggest a commit message based on the changes and then make the commit.
