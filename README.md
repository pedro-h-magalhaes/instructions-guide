# instructions-guide

Helps write and refactor agent instructions: skills, CLAUDE.md, rules, subagent prompts and templates the agent fills in.

- **`writing-skills`, write mode:** writes a new instruction file from its source material, with no ties to your project. Names skills with the words you would use to ask for them.
- **`writing-skills`, refactor mode:** audits existing files with one subagent per criterion, applies only the safe changes in a git worktree, and asks you about everything that changes behavior.
- **Criteria:** `skills/writing-skills/criteria.md`, shared by both modes.
