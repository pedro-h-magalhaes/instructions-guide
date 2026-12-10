# Refactoring a skill

The behavior stays the same. The skill becomes more organized and reliable: the agent may follow a rule despite a conflict only because of context or wording.

Track progress with a checklist of sections 2 to 6.

## 1. Scope

1. Target files: the ones the user names. If none, ask which.
2. Include files the targets reference (templates, reference files, other rules).

## 2. Audit

1. Launch one subagent per criterion, all in parallel. The criteria are:
   1. each subsection of section 3 of [SKILL.md](../SKILL.md), with the reference files they point to;
   2. each editing defect in [editing.md](editing.md).
2. Give each one:
   1. the target file paths
   2. its criterion, copied verbatim, with its line from "Fixes"
   3. the report format below
3. Subagents only report. They do not edit.

Report format:

```
## [criterion]
### Findings
- [file]:[line] "[exact quote]"
  - Problem: [one line]
  - Fix: [proposed change]
  - Changes behavior: yes | no
### Maybe
- [same fields, for doubtful cases]
```

## 3. Merge reports

1. Drop findings that point to the same quote more than once; keep the most specific fix.
2. When two fixes touch the same text, combine them into one change.
3. Sort every finding into:
   1. **Safe**: does not change behavior
   2. **Behavior change**: changes what the agent does
   3. **Conflict**: two rules contradict or cannot both hold
4. Every "maybe" goes to Behavior change.

## 4. Apply safe changes

1. Create a git worktree inside `.claude/worktrees/` and edit there.
2. Apply only Safe items.
3. If the target is not in a git repository, copy the files to a scratch folder and edit the copies.

## 5. Present to the user

1. One numbered list with every Behavior change and Conflict. Each item:
   1. the exact quote and location
   2. what changes
   3. your recommendation
2. Ask the user to answer by number.
3. Never resolve a conflict on your own.
4. Also list the Safe changes already applied, briefly, so the user can veto any.

## 6. Apply answers

1. Apply the approved items in the worktree.
2. Add no rule, example or explanation beyond what a fix requires.
3. Show the final diff and the worktree path.

## 7. Fixes

1. Duplicate rules: keep one copy; if the copies cover every place the rule applies, move it to "Hard rules". Changes behavior only if that widens its scope.
2. Conflicting rules: propose which to keep. Always a conflict.
3. "Don't do X" leftovers: drop the prohibition. "Maybe" if anything else mentions X.
4. Legacy references: delete, or point to the current equivalent. No behavior change.
5. Case patches: keep the general idea, replace a needed example with a mold. Changes behavior.
6. Obvious rules: delete. "Maybe" if the rule could be correcting a real past failure.
7. Explanations: delete, keep what to do. Changes behavior if the explanation is the only place defining the rule's scope.
8. Long prose: rewrite as one short rule. "Maybe" if a condition could be lost.
9. Shifting terms: pick one name. "Maybe" if the names could mean different things.
10. Misplaced rules and rules without a step: move the rule, or add the missing step, or delete the rule. Changes behavior when a step is added or a rule deleted.
11. Any other fix that keeps every condition: no behavior change.
