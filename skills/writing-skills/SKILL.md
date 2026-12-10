---
name: writing-skills
description: Use when the user asks to create, write, name, edit, change, clean up, simplify, shorten, refactor, deduplicate or untangle a skill or another agent instruction file (CLAUDE.md, rules, a subagent prompt, a template the agent fills in).
---

# Writing skills

## 1. Hard rules

1. Never tie a skill to the project or the user (their files, folders, context or case), unless the user asks.
2. Write every skill file in English. Only examples, and words with no good English translation, stay in the language the user asks for.

## 2. Workflow

All paths follow [criteria.md](criteria.md).

```mermaid
flowchart TD
  A{"Create, edit or refactor a skill?"}
  A -->|Create| C0["Write the name and the description (9.1)"]
  C0 --> C1["Confirm both with the user (9.1)"]
  C1 --> C2["Confirm the hard rules with the user (9.2)"]
  C2 --> C3["Write the rules following the criteria (9.3)"]
  A -->|Edit| E1["Check the skill against the criteria (10.1)"]
  E1 --> E2["Tell the user where it breaks them (10.2)"]
  E2 --> E3["Make the edit without duplicate or conflicting rules (10.3)"]
  A -->|Refactor| R1["Check the skill against the criteria (11.2 to 11.4)"]
  R1 --> R2["Settle duplicate and conflicting rules with the user (11.5, 11.6)"]
```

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
6. Third person, at most 1,024 characters.

> [!NOTE] Example
> **User:** Plan a five-day trip to Lisbon for me
>
> **Description:** `Use when the user asks to plan a trip, or to build, change or review a travel itinerary.`

> [!NOTE] Example
> **User:** Clean up this sales spreadsheet
>
> **Description:** `Use when the user asks to clean up a spreadsheet, a .csv or .xlsx file, or to fix or review a pivot table.`

> [!NOTE] Example
> **User:** Check this rental contract before I sign it
>
> **Description:** `Use when the user asks to review a contract, or to write, edit or update one.`

## 5. Writing the hard rules section

1. Start the body with a "Hard rules" section, right after the title.
2. A hard rule is something the agent must always do or never do, with no exception. It goes there only when all hold:
   1. it holds in the whole skill, not in one step;
   2. the agent would break it without being told;
   3. it doesn't forbid something that comes up only because the skill mentions it. Delete the mention instead.
3. Confirm every hard rule with the user before writing the skill.
4. With no rule that qualifies, leave the section out.

## 6. Writing the workflow

1. Write the "Workflow" section by the shape of the skill:
   1. Linear steps: a numbered list.
   2. Branches or loops: a Mermaid flowchart.
   3. No sequence (a reference skill): no "Workflow"; the rules go in sections by topic.
2. Every rule is in "Hard rules", or hangs on a step as a sub-item, or, with no "Workflow", sits in its topic section.
3. A rule that fits no step means a step is missing or the rule is surplus.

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
4. Before adding a rule, find its step. If a similar rule is already there, change it instead of adding another.
5. When a rule contradicts another or the workflow, stop and point out the conflict instead of writing both.

## 9. Create

### 9.1 Name and description

1. Write a name following "Naming skills" and a description following "Writing skill descriptions".
2. Confirm both with the user.

### 9.2 Hard rules

1. Propose the hard rules following "Writing the hard rules section" and confirm them with the user.

### 9.3 Rules

1. Research and read the material behind the skill (book, method, documentation) and use it as the source of the content.
2. Read first Anthropic's official Agent Skills documentation and authoring best practices.
3. Don't use the repository or other skills as models.
4. Fill in [templates/skill.md](templates/skill.md), following "Writing the workflow", "Writing examples" and "Editing rules".
5. Keep it lean, following [criteria.md](criteria.md).
6. Before showing the user, check that no dependency on the project or the user is left.

## 10. Edit

### 10.1 Check

1. Check the parts of the skill the edit touches against [criteria.md](criteria.md).

### 10.2 Report

1. Tell the user where those parts break the criteria, before editing.

### 10.3 Edit

1. Make the edit following "Editing rules".

## 11. Refactor

Track progress with a checklist of 11.2 to 11.6.

### 11.1 Scope

1. Target files: the ones the user names. If none, ask which.
2. Include files the targets reference (templates, reference files, other rules).

### 11.2 Audit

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

### 11.3 Merge reports

1. Drop findings that point to the same quote more than once; keep the most specific fix.
2. When two fixes touch the same text, combine them into one change.
3. Sort every finding into:
   1. **Safe**: does not change behavior
   2. **Behavior change**: changes what the agent does
   3. **Conflict**: two rules contradict or cannot both hold
4. Every "maybe" goes to Behavior change.

### 11.4 Apply safe changes

1. Create a git worktree inside `.claude/worktrees/` and edit there.
2. Apply only Safe items.
3. If the target is not in a git repository, copy the files to a scratch folder and edit the copies.

### 11.5 Present to the user

1. One numbered list with every Behavior change and Conflict. Each item:
   1. the exact quote and location
   2. what changes
   3. your recommendation
2. Ask the user to answer by number.
3. Never resolve a conflict on your own.
4. Also list the Safe changes already applied, briefly, so the user can veto any.

### 11.6 Apply answers

1. Apply the approved items in the worktree.
2. Add no rule, example or explanation beyond what a fix requires.
3. Show the final diff and the worktree path.
