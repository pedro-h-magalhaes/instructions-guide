---
name: refactoring-skills
description: Use when the user asks to clean up, simplify, shorten, refactor, deduplicate or untangle an existing skill or other agent instruction file (CLAUDE.md, rules, subagent prompts, templates the agent fills in). To create a new one, use writing-skills.
---

# Refactoring skills

- Follow [editing-rules.md](editing-rules.md).

Copy this checklist and track progress:

```
- [ ] 1. Audit: one subagent per criterion, in parallel
- [ ] 2. Merge reports
- [ ] 3. Apply safe changes in a worktree
- [ ] 4. Present behavior changes and conflicts to the user
- [ ] 5. Apply the user's answers
```

## Scope

- Target files: the ones the user names. If none, ask which.
- Include files the targets reference (templates, reference files, other rules).

## 1. Audit

- Launch one subagent per criterion in [criteria.md](criteria.md), all in parallel.
- Give each one:
  - the target file paths
  - its criterion section from criteria.md, copied verbatim
  - the report format below
- Subagents only report. They do not edit.

Report format:

```
## [criterion]
## Findings
- [file]:[line] "[exact quote]"
  - Problem: [one line]
  - Fix: [proposed change]
  - Changes behavior: yes | no
## Maybe
- [same fields, for doubtful cases]
```

## 2. Merge reports

- Drop findings that point to the same quote more than once; keep the most specific fix.
- When two fixes touch the same text, combine them into one change.
- Sort every finding into:
  - **Safe**: does not change behavior
  - **Behavior change**: changes what the agent does
  - **Conflict**: two rules contradict or cannot both hold
- Every "maybe" goes to Behavior change.

## 3. Apply safe changes

- Create a git worktree inside `.claude/worktrees/` and edit there.
- Apply only Safe items.
- If the target is not in a git repository, copy the files to a scratch folder and edit the copies.

## 4. Present to the user

- One numbered list with every Behavior change and Conflict. Each item:
  - the exact quote and location
  - what changes
  - your recommendation
- Ask the user to answer by number.
- Never resolve a conflict on your own.
- Also list the Safe changes already applied, briefly, so the user can veto any.

## 5. Apply answers

- Apply the approved items in the worktree.
- Add no rule, example or explanation beyond what a fix requires.
- Show the final diff and the worktree path.
