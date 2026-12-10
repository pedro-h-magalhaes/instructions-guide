---
name: writing-skills
description: Use when the user asks to create, write, name, edit, change, clean up, simplify, shorten, refactor, deduplicate or untangle a skill or another agent instruction file (CLAUDE.md, rules, a subagent prompt, a template the agent fills in).
---

# Writing skills

## 1. Hard rules

1. Never tie a skill to the project or the user (their files, folders, context or case).

   > Except: when the user asks.

2. Always write every skill file in English.

   > Except: examples, and words with no good English translation. They stay in the language the user asks for.

3. Always write what to do and the information needed to do it, never why.

## 2. Workflow

All paths follow section 3.

```mermaid
flowchart TD
  S(["Skill is called"]) --> A{"Create, edit or refactor a skill?"}
  A -->|Create| C0["Write the name and the description (4.1)"]
  C0 --> C1["Confirm both with the user (4.1)"]
  C1 --> C2["Confirm the hard rules with the user (4.2)"]
  C2 --> C3["Write the rules (4.3)"]
  A -->|Edit| E1["Check the parts the edit touches against the criteria (editing.md 1.1)"]
  E1 --> E2["Tell the user where they break them (editing.md 1.2)"]
  E2 --> E3["Make the edit without editing defects (editing.md 1.3)"]
  A -->|Refactor| R1["Audit: one subagent per criterion (refactoring.md 2)"]
  R1 --> R2["Merge the reports (refactoring.md 3)"]
  R2 --> R3["Apply the safe changes in a worktree (refactoring.md 4)"]
  R3 --> R4["Present behavior changes and conflicts to the user (refactoring.md 5)"]
  R4 --> R5["Apply the user's answers (refactoring.md 6)"]
  click E1 href "references/editing.md"
  click E2 href "references/editing.md"
  click E3 href "references/editing.md"
  click R1 href "references/refactoring.md"
  click R2 href "references/refactoring.md"
  click R3 href "references/refactoring.md"
  click R4 href "references/refactoring.md"
  click R5 href "references/refactoring.md"
```

## 3. Criteria

### 3.1 Naming skills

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

### 3.2 Writing skill descriptions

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

### 3.3 Writing the hard rules section

1. Start the body with a "Hard rules" section, right after the title.
2. A hard rule is something the agent must always do or never do, with no exception. It goes there only when all hold:
   1. it holds in the whole skill, not in one step;
   2. the agent would break it without being told;
   3. it doesn't forbid something that comes up only because the skill mentions it. Delete the mention instead.
3. Start every hard rule with "Always" or "Never".
4. Confirm every hard rule with the user before writing the skill.
5. With no rule that qualifies, leave the section out.

### 3.4 Writing the workflow

1. Write the "Workflow" section by the shape of the skill:
   1. Linear steps: a numbered list.
   2. Branches or loops: a Mermaid flowchart that starts at a "Skill is called" node.
   3. No sequence (a reference skill): no "Workflow"; the rules go in sections by topic.
2. Show every step of every path, also those detailed in a reference file, with the file next to the step.
3. Every rule is in "Hard rules", or hangs on a step as a sub-item, or, with no "Workflow", sits in its topic section.
4. A rule that fits no step means a step is missing or the rule is surplus.

### 3.5 Writing rules

#### 3.5.1 Format

1. Write rules as lists.

   > Except: prose for information the rules need.

2. Number every section and every list item, so each rule can be cited by its number (4.2).
3. One rule per item. Mentally delete one part:
   1. If the rest still makes sense alone, they are two rules: split them into sibling items.
   2. If the rest loses meaning, the part depends on it: make it a sub-item, with the condition in the parent.
4. Keep each rule to one direct sentence.
5. Start each rule with a verb in the imperative.
6. Write each exception under its rule, in this mold:

   ```
   1. [rule]

      > Except: [case]
   ```

7. When a part is used only at certain moments, split it out following [splitting-files.md](references/splitting-files.md).
8. When the skill has a template, follow [writing-templates.md](references/writing-templates.md).

#### 3.5.2 Content

1. Don't write a rule for what the agent already does on its own, even when the user asks for it.
2. Information is what the agent needs to act (where a file is, what a term means). Explanation is why.
3. Write the rule that makes the behavior happen, not the user's exact words.
4. When the user corrects a misunderstanding (they meant X, you understood Y), write only X.
5. Call each thing by one name everywhere.
6. When writing an example, follow [writing-examples.md](references/writing-examples.md).

## 4. Create

### 4.1 Name and description

1. Write a name following "Naming skills" and a description following "Writing skill descriptions".
2. Confirm both with the user.

### 4.2 Hard rules

1. Propose the hard rules following "Writing the hard rules section" and confirm them with the user.

### 4.3 Rules

1. Research and read the material behind the skill (book, method, documentation) and use it as the source of the content.
2. Read first Anthropic's official Agent Skills documentation and authoring best practices.
3. Don't use the repository or other skills as models.
4. Fill in [templates/skill.md](templates/skill.md), following section 3.
5. Before showing the user, check that no dependency on the project or the user is left.
