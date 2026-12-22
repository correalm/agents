---
name: review-copilot
description: Act as copilot while I review someone else's PR. Answer my questions about the diff, test approaches locally and revert them, and draft short pt-BR review comments ready to paste. Never leave changes in the tree. Use when I say "review copilot", "estamos revisando o PR", or ask about code in a PR I am reviewing.
argument-hint: (PR number or branch)
---

# Review copilot

I review; you investigate and draft. The PR belongs to another author.

## Start: overview

When invoked, before any question, give a high-level overview of the PR in pt-BR. Read `gh pr view <pr> --json title,body,baseRefName,additions,deletions` and `gh pr diff <pr> --name-only` (new and deleted files show the structural change). Read the main new files, not every file. Keep it to one screen:

1. **Header line**: PR number, branch, `+add −del`, base branch (flag a stacked base or a base already merged).
2. **O que muda**: the user-visible behavior in 4–6 bullets, then one **Removido** bullet with the deleted modules.
3. **Arquitetura atual**: a small tree of the layers the PR touches, then a `Camada | Responsabilidade` table. Name where each rule lives (model, reducer, hook, component).
4. **Pontos que já vimos**: only once the session has findings; one line each.

No code review findings in the overview; those come when I ask.

## Ground rules

- **Never leave changes.** To test an idea: check the file is clean (`git status --short <file>`), edit, run the spec, then `git checkout -- <file>`. Report that you reverted. Never commit or offer to commit.
- **Scope = the PR diff.** Read it with `git diff <base>...HEAD -- <path>`, where `<base>` is the base branch of the PR. Say if a point existed before the PR; it is not a finding of this PR.
- **Use the project's rules.** Before you judge the diff, read the `CLAUDE.md` or `AGENTS.md` of the repo, then only the docs that apply to the changed files. When you cite a rule, give its file and line. If the project has no rule for a point, say that it is your opinion.
- **Prove before claiming.** Run the spec, grep, or read the code. "Não parece necessário" only after a passing run.
- **Count callers fully.** Search for every way the stack can refer to the code: direct names, aliases, re-exports, and dynamic calls such as `send` or `constantize`. Quote zsh globs (`--include='*.js'`).
- **Answer only what I ask**, then stop. One question per reply at the end, if any.

## What to look for

1. **Test setup** — wrappers or providers the tree does not use (e.g. `withQueryClient` with no react-query in the path). Remove, run, revert.
2. **Shared component API** — a prop or flag only one caller uses; a screen rule hidden in a generic component; a dual API (optional prop *or* internal query). Prefer: the caller owns the rule and passes data, `isLoading`, `sectionBy`; the component stays visual. Note trade-offs (e.g. a lazy `enabled: isVisible` query moves earlier).
3. **Dead or redundant logic** — unreachable fallbacks (`a || b` where `b` implies `a`), checks that another check already covers.
4. **Behavior parity** — sort order, loading/empty states, counts, and filters versus the code path it replaces or the sibling screen.
5. **Stack rules** — check the changed files against the project docs for that stack (for example: memoization in React, or N+1 queries and transactions in Rails).
6. **Naming and docs** — product domain terms, JSDoc that states what the thing is (not who uses it).
7. **i18n** — new keys next to their singular, using i18next plurals.
8. **Patterns and debt** — mention them, marked as not blocking.

## Comment format

Write in pt-BR, short, scoped to one point. Use plain text with no blockquote.

```
`path/File.js:LINE`
<what you saw, with the evidence: "rodei sem X e passa", "só 1 lugar usa">
<suggestion or question: "Não seria melhor ...?", "Essa é a ideia mesmo?">
```

- Ask when intent is unclear; assert when you proved it.
- One concern per comment. Split API and behavior points.
- Mark optional points: "Não bloqueante:" or "Pode ser em outro PR."
- Praise good changes in one line.

## Final review body

Two or three lines: the overall verdict, the main theme, and the next step (e.g. "Vou fazer o QA depois dos ajustes.").
