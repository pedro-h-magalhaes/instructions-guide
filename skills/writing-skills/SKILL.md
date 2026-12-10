---
name: writing-skills
description: Use when the user asks to create, write, name, clean up, simplify, shorten, refactor, deduplicate or untangle a skill or another agent instruction file (CLAUDE.md, rules, a subagent prompt, a template the agent fills in).
---

# Writing skills

## 1. Hard rules

1. Never tie a file to the project or the user (their files, folders, context or case), unless the user asks.

## 2. Workflow

1. Pick the mode:
   1. A new instruction file, whenever a skill is created: go to step 2.
   2. Existing files, smaller and less tangled, with the same behavior: go to step 4.
   3. Both modes follow [criteria.md](criteria.md).
2. Draft in a fresh subagent (9.1).
3. Adjust with the user (9.2). End.
4. Audit: one subagent per criterion, in parallel (10.2).
5. Merge the reports (10.3).
6. Apply the safe changes in a worktree (10.4).
7. Present behavior changes and conflicts to the user (10.5).
8. Apply the user's answers (10.6).

## 3. Naming skills

1. A gerund, with a keyword the user would say when asking for the skill. Prefer, in order:
   1. the exact word of the request, or its most direct translation

      > [!NOTE] Example
      > **User:** I want to translate this document
      >
      > **Name:** `translating-documents`

   2. an obvious synonym

      > [!NOTE] Example
      > **User:** Fix this error
      >
      > **Name:** `debugging-code`

   3. a well-known term for the concept

      > [!NOTE] Example
      > **User:** Look for weak points in my plan before I present it
      >
      > **Name:** `red-teaming`

## 4. Writing skill descriptions

1. Start with "Use when", then the trigger: what the user asks for or the situation, in the words the user would use.
2. Put the main use case first.
3. Include the other verbs that should trigger it (create, edit, review, change).
4. Include words only this skill has (file types, artifact names), when there are any.
5. Say only when to use it, never a summary of its workflow.
6. Name the sibling skill for what this one doesn't cover: "For [case], use [skill]."
7. Third person, at most 1,024 characters.

> [!NOTE] Example
> **User:** Plan a five-day trip to Lisbon for me
>
> **Description:** `Use when the user asks to plan a trip, or to build, change or review a travel itinerary. For booking flights or hotels, use booking-travel.`

> [!NOTE] Example
> **User:** Clean up this sales spreadsheet
>
> **Description:** `Use when the user asks to clean up a spreadsheet, a .csv or .xlsx file, or to fix or review a pivot table. For charts, use making-charts.`

> [!NOTE] Example
> **User:** Check this rental contract before I sign it
>
> **Description:** `Use when the user asks to review a contract, or to draft, edit or update one. For a legal dispute, use preparing-legal-cases.`

## 5. Writing the hard rules section

1. Start the body with a "Hard rules" section, right after the title.
2. A hard rule is something the agent must always do or never do. It goes there only when all hold:
   1. it holds in every step of the skill;
   2. breaking it ruins the result or can't be undone;
   3. the agent would break it without being told.
3. With no rule that qualifies, leave the section out.

## 6. Writing the workflow

1. Every skill with a sequence has a "Workflow" section: a numbered list, or a flowchart when it has branches or loops a list shows poorly.
2. Every rule hangs on a step, as a sub-item, or is in "Hard rules".
3. A rule that fits no step means a step is missing or the rule is surplus.
4. Before adding a rule, find its step. If a similar rule is already there, change it instead of adding another.
5. When a rule contradicts the workflow, stop and point out the conflict instead of writing both.

## 7. Writing examples

1. Write an example only when both hold:
   1. the rule can't be understood without one;
   2. a mold with placeholders (`[who]`, `[result]`) can't show it.
2. Every behavior an example shows is also written in a rule.
3. Every example is generic unless the user asks for a specific one, and never taken from the user's own case.
4. Between examples, vary everything that isn't the rule: area, length, structure.
5. Never write a wrong example. State what to avoid as a rule.
6. Put each example in a callout, one line per part, with a blank `>` line between them:

   ```
   > [!NOTE] Example
   > **[part]:** [content]
   >
   > **[part]:** [content]
   ```
7. Place examples:
   1. When one example can show several rules of a section, put one set of examples after all the section's rules.
   2. Otherwise, put each example under the rule it illustrates, with the rules without examples together first.

## 8. Editing rules

1. To remove an unwanted behavior:
   1. Delete the text that causes it.
   2. If that is not enough, rewrite it.
   3. Only if still needed, add one line, as short as possible.
2. Write rules as lists. Keep prose only for context the rules need.
3. Number every section and every list item, so each rule can be cited by its number (4.2).
4. Keep the source's language and voice.

## 9. Write

### 9.1 Draft

1. Start a fresh subagent that doesn't inherit this conversation. Never write the first draft yourself.
2. Give it:
   1. what the file must do, in the user's words
   2. where to save it
   3. the "Drafter rules" below, copied verbatim
   4. the "Writing examples" section, copied verbatim
   5. for a skill, the "Naming skills", "Writing skill descriptions", "Writing the hard rules section" and "Writing the workflow" sections, copied verbatim
   6. the path of [criteria.md](criteria.md)
   7. for a skill, the path of [templates/skill.md](templates/skill.md), to fill in

Drafter rules:

1. The file serves anyone, in any project: it depends on no file, folder or context of the project or the user. Don't read the repository or other skills as models.
2. Research and read the material behind it (book, method, documentation) and use it as the source of the content.
3. For a skill, read first Anthropic's official Agent Skills documentation and authoring best practices.
4. Keep it lean, and follow criteria.md as you write.
5. Reply with the paths of the files created and the sources used.

### 9.2 Adjust

1. Make later adjustments in this conversation, without reintroducing dependencies on the project or the user.
2. Before showing the user, check that none is left.

## 10. Refactor

Copy steps 4 to 8 of the Workflow as a checklist and track progress.

### 10.1 Scope

1. Target files: the ones the user names. If none, ask which.
2. Include files the targets reference (templates, reference files, other rules).

### 10.2 Audit

1. Launch one subagent per criterion in [criteria.md](criteria.md), all in parallel.
2. Give each one:
   1. the target file paths
   2. its criterion section from criteria.md, copied verbatim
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

### 10.3 Merge reports

1. Drop findings that point to the same quote more than once; keep the most specific fix.
2. When two fixes touch the same text, combine them into one change.
3. Sort every finding into:
   1. **Safe**: does not change behavior
   2. **Behavior change**: changes what the agent does
   3. **Conflict**: two rules contradict or cannot both hold
4. Every "maybe" goes to Behavior change.

### 10.4 Apply safe changes

1. Create a git worktree inside `.claude/worktrees/` and edit there.
2. Apply only Safe items.
3. If the target is not in a git repository, copy the files to a scratch folder and edit the copies.

### 10.5 Present to the user

1. One numbered list with every Behavior change and Conflict. Each item:
   1. the exact quote and location
   2. what changes
   3. your recommendation
2. Ask the user to answer by number.
3. Never resolve a conflict on your own.
4. Also list the Safe changes already applied, briefly, so the user can veto any.

### 10.6 Apply answers

1. Apply the approved items in the worktree.
2. Add no rule, example or explanation beyond what a fix requires.
3. Show the final diff and the worktree path.
