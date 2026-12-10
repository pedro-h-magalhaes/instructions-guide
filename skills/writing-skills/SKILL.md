---
name: writing-skills
description: Use when the user asks to create, write or name a new skill, or another agent instruction file (CLAUDE.md, rules, a subagent prompt, a template the agent fills in). To clean up an existing one, use refactoring-skills.
---

# Writing skills

- Follow [criteria.md](../refactoring-skills/criteria.md) and [editing-rules.md](../refactoring-skills/editing-rules.md).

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

## 1. Draft

- Start a fresh subagent that doesn't inherit this conversation. Never write the first draft yourself.
- Give it:
  - what the file must do, in the user's words
  - where to save it
  - the "Drafter rules" below, copied verbatim
  - for a skill, the "Naming skills" section, copied verbatim
  - the path of [criteria.md](../refactoring-skills/criteria.md)

Drafter rules:

- The file serves anyone, in any project: it depends on no file, folder or context of the project or the user. Don't read the repository or other skills as models.
- Research and read the material behind it (book, method, documentation) and use it as the source of the content.
- For a skill, read first Anthropic's official Agent Skills documentation and authoring best practices.
- Keep it lean, and follow criteria.md as you write.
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

## 2. Adjust

- Make later adjustments in this conversation, without reintroducing dependencies on the project or the user.
- Before showing the user, check that none is left.
