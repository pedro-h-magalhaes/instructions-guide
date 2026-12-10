---
name: writing-skills
description: Use when the user asks to create, write, name, clean up, simplify, shorten, refactor, deduplicate or untangle a skill or another agent instruction file (CLAUDE.md, rules, a subagent prompt, a template the agent fills in).
---

# Writing skills

## Hard rules

- To remove an unwanted behavior:
  1. Delete the text that causes it.
  2. If that is not enough, rewrite it.
  3. Only if still needed, add one line, as short as possible.
- Write rules as bullets or lists. Keep prose only for context the rules need.
- Keep the source's language and voice.
- Follow [criteria.md](criteria.md).

Two modes:

- **Write**: a new instruction file. Use it whenever a skill is created.
- **Refactor**: existing files, smaller and less tangled, with the same behavior.

## Naming skills

- A gerund, with a keyword the user would say when asking for the skill. Prefer, in order:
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

## Write

### 1. Draft

- Start a fresh subagent that doesn't inherit this conversation. Never write the first draft yourself.
- Give it:
  - what the file must do, in the user's words
  - where to save it
  - the "Drafter rules" below, copied verbatim
  - for a skill, the "Naming skills" section, copied verbatim
  - the path of [criteria.md](criteria.md)

Drafter rules:

- The file serves anyone, in any project: it depends on no file, folder or context of the project or the user. Don't read the repository or other skills as models.
- Research and read the material behind it (book, method, documentation) and use it as the source of the content.
- For a skill, read first Anthropic's official Agent Skills documentation and authoring best practices.
- Keep it lean, and follow criteria.md as you write.
- Start the body with a "Hard rules" section: only the rules that hold for the whole skill. Every other rule goes in the step it governs. No overview, purpose or "when to use" in the body.
- Examples:
  - Write an example only when both hold:
    1. the rule can't be understood without one;
    2. a mold with placeholders (`[who]`, `[result]`) can't show it.
  - Every example is generic unless the user asks for a specific one, and never taken from the user's own case. Vary the area between examples.
  - Put each example in a callout under the rule it illustrates, one line per part, with a blank `>` line between them:

    ```
    > [!NOTE] Example
    > **[part]:** [content]
    >
    > **[part]:** [content]
    ```
- Reply with the paths of the files created and the sources used.

### 2. Adjust

- Make later adjustments in this conversation, without reintroducing dependencies on the project or the user.
- Before showing the user, check that none is left.

## Refactor

Copy this checklist and track progress:

```
- [ ] 1. Audit: one subagent per criterion, in parallel
- [ ] 2. Merge reports
- [ ] 3. Apply safe changes in a worktree
- [ ] 4. Present behavior changes and conflicts to the user
- [ ] 5. Apply the user's answers
```

### Scope

- Target files: the ones the user names. If none, ask which.
- Include files the targets reference (templates, reference files, other rules).

### 1. Audit

- Launch one subagent per criterion in [criteria.md](criteria.md), all in parallel.
- Give each one:
  - the target file paths
  - its criterion section from criteria.md, copied verbatim
  - the report format below
- Subagents only report. They do not edit.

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

### 2. Merge reports

- Drop findings that point to the same quote more than once; keep the most specific fix.
- When two fixes touch the same text, combine them into one change.
- Sort every finding into:
  - **Safe**: does not change behavior
  - **Behavior change**: changes what the agent does
  - **Conflict**: two rules contradict or cannot both hold
- Every "maybe" goes to Behavior change.

### 3. Apply safe changes

- Create a git worktree inside `.claude/worktrees/` and edit there.
- Apply only Safe items.
- If the target is not in a git repository, copy the files to a scratch folder and edit the copies.

### 4. Present to the user

- One numbered list with every Behavior change and Conflict. Each item:
  - the exact quote and location
  - what changes
  - your recommendation
- Ask the user to answer by number.
- Never resolve a conflict on your own.
- Also list the Safe changes already applied, briefly, so the user can veto any.

### 5. Apply answers

- Apply the approved items in the worktree.
- Add no rule, example or explanation beyond what a fix requires.
- Show the final diff and the worktree path.
