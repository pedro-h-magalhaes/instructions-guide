# instructions-guide

Helps write and refactor agent instructions: skills, CLAUDE.md, rules, subagent prompts and templates the agent fills in.

- **`writing-skills`, create:** writes a new skill from its source material, with no ties to your project, confirming the name and hard rules with you. Names skills with the words you would use to ask for them.
- **`writing-skills`, edit:** points out where the skill breaks the criteria, then edits without adding duplicate or conflicting rules.
- **`writing-skills`, refactor:** audits existing files with one subagent per criterion, applies only the safe changes in a git worktree, and asks you about everything that changes behavior.
- **Criteria:** `skills/writing-skills/criteria.md`, shared by the three paths.
