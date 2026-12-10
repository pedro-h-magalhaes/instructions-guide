# instructions-guide

Helps write and refactor agent instructions: skills, CLAUDE.md, rules, subagent prompts and templates the agent fills in.

- **`writing-skills`:** drafts a new instruction file in a fresh subagent, with no ties to your project, then adjusts it with you. Names skills with the words you would use to ask for them.
- **`refactoring-skills`:** audits existing files with one subagent per criterion, applies only the safe changes in a git worktree, and asks you about everything that changes behavior.
- **Criteria:** `skills/refactoring-skills/criteria.md`, shared by both skills.
