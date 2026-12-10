# Criteria

Each section is the full brief for one audit subagent. When writing, every draft meets them all.

## 1. Contents
1. Duplicate rules
2. Conflicting rules
3. Obvious rules
4. Explanations
5. "Don't do X" leftovers
6. Legacy references
7. Long prose
8. Test-case patches
9. Shifting terms
10. Instruction and template overlap
11. Misplaced rules
12. Rules without a step
13. File splitting
14. Single responsibility

## 2. Duplicate rules

1. Flag: the same rule in two or more places, in one file or across files.
2. Fix:
   1. Keep one copy.
   2. If the copies cover every place the rule applies, move it to the general rules.
3. Changes behavior: no, if the kept copy has the same scope. Yes, if generalizing widens it.

## 3. Conflicting rules

1. Flag:
   1. one rule says the opposite of another
   2. two rules that cannot both hold at the same time
2. Fix: propose which to keep and why. Never resolve it yourself.
3. Changes behavior: always report as a conflict.

## 4. Obvious rules

1. Flag: rules stating what the agent would already do without them.
2. Fix: delete.
3. Changes behavior: usually no. Mark "maybe" if the rule could be correcting a real past failure.

## 5. Explanations

1. Flag: text saying why a rule exists or why something is not allowed.
2. Fix: delete the explanation, keep what to do, how, and when.
3. Changes behavior: no, unless the explanation is the only place that defines the rule's scope.

## 6. "Don't do X" leftovers

1. Flag: prohibitions of things the file no longer asks for anywhere. Typical pattern: "Do Y, don't do X" where an older version said "Do X".
2. Fix: keep "Do Y", drop "don't do X".
3. Changes behavior: no, if nothing else in the files mentions X. Otherwise "maybe".

## 7. Legacy references

1. Flag: references to rules, steps, files, sections, or names that no longer exist.
2. Fix: delete, or point to the current equivalent.
3. Changes behavior: no.

## 8. Long prose

1. Flag: long passages, often copied from the user's own words, that could be one direct sentence.
2. Fix: extract the intent and rewrite it as one short rule.
3. Changes behavior: no, if every condition and constraint survives. Otherwise "maybe".

## 9. Test-case patches

1. Flag: details from the case used to test the file that became rules: enumerations, specific examples, niches, names.
2. Fix: keep the general idea, remove the detail. Replace a needed example with a placeholder template (`[who]`, `[result]`).
3. Changes behavior: yes.

## 10. Shifting terms

1. Flag: the same thing called by two or more names.
2. Fix: pick one name and use it everywhere.
3. Changes behavior: no. "Maybe" if the two names could mean different things.

## 11. Instruction and template overlap

1. Flag: the instruction file repeats what a template already shows, or the template carries rules.
2. Fix:
   1. The template defines how the output is written (structure, format).
   2. The instruction defines what content is valid.
   3. Remove each from the other side.
3. Changes behavior: no.

## 12. Misplaced rules

1. Flag:
   1. rules that hold for the whole file scattered across steps instead of gathered in "Hard rules" at the top
   2. rules that apply to a single step sitting in "Hard rules"
2. Fix: move rules that hold for the whole file to "Hard rules" at the top; move single-step rules into their step.
3. Changes behavior: no, unless the move changes the rule's scope.

## 13. Rules without a step

1. Flag: a rule that hangs on no workflow step and is not a hard rule.
2. Fix: add the missing step and hang the rule on it, or delete the rule.
3. Changes behavior: yes when the rule is deleted or a step is added.

## 14. File splitting

1. Flag: content used only at certain moments (one branch, one step, one output type).
2. Fix: move it to a reference file linked one level deep from the main file, with a line saying when to read it.
3. Changes behavior: no.

## 15. Single responsibility

1. Flag: one bullet holding several rules or a rule with parts packed inline.
2. Test: mentally delete one part.
   1. If the rest still makes sense alone, they are two rules: split into sibling bullets.
   2. If the rest loses meaning, the part depends on it: make it a sub-item.
3. Fix patterns:
   1. enumeration: sub-list
   2. sequence: numbered list
   3. condition with branches: condition as parent, branches as children
   4. exception: sub-item of its rule, never standalone
   5. two rules joined by "and" or ";": sibling bullets
   6. definition inside a rule: move to where definitions live
   7. template or mold: placed under its rule
4. Limit: the condition always stays in the parent, so dependent items never read as general rules.
5. Changes behavior: no.
