# Editing a skill

The edit makes the behavior the user decided: the skill now does X, no longer does Y, or also does Z.

## 1. Workflow

1. Check the parts of the skill the edit touches against sections 3 to 7 of [SKILL.md](../SKILL.md).
2. Tell the user where those parts break them, before editing.
3. Make the edit:
   1. Before adding a rule, find its step. If a similar rule is already there, change it instead of adding another.
   2. When a rule contradicts another or the workflow, stop and point out the conflict instead of writing both.
   3. To remove a behavior:
      1. Delete the text that causes it.
      2. If that is not enough, rewrite it.
      3. Only if still needed, add one line, as short as possible.
   4. Leave none of the editing defects.

## 2. Editing defects

1. Duplicate rules: the same rule in two or more places.
2. Conflicting rules: two rules that say the opposite or cannot both hold.
3. "Don't do X" leftovers: a prohibition of something the skill no longer asks for, usually "Do Y, don't do X" where an older version said "Do X".
4. Legacy references: references to rules, steps, files, sections or names that no longer exist.
5. Case patches: details of one case (enumerations, examples, niches, names) turned into rules.
