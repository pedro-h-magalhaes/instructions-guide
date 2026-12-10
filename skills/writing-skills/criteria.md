# Criteria

Each section is the full brief for one audit subagent. When writing, every draft meets them all.

## Contents
- Duplicate rules
- Conflicting rules
- Obvious rules
- Explanations
- "Don't do X" leftovers
- Legacy references
- Long prose
- Test-case patches
- Shifting terms
- Instruction and template overlap
- Misplaced rules
- File splitting
- Single responsibility

## Duplicate rules

- Flag: the same rule in two or more places, in one file or across files.
- Fix:
  - Keep one copy.
  - If the copies cover every place the rule applies, move it to the general rules.
- Changes behavior: no, if the kept copy has the same scope. Yes, if generalizing widens it.

## Conflicting rules

- Flag:
  - one rule says the opposite of another
  - two rules that cannot both hold at the same time
- Fix: propose which to keep and why. Never resolve it yourself.
- Changes behavior: always report as a conflict.

## Obvious rules

- Flag: rules stating what the agent would already do without them.
- Fix: delete.
- Changes behavior: usually no. Mark "maybe" if the rule could be correcting a real past failure.

## Explanations

- Flag: text saying why a rule exists or why something is not allowed.
- Fix: delete the explanation, keep what to do, how, and when.
- Changes behavior: no, unless the explanation is the only place that defines the rule's scope.

## "Don't do X" leftovers

- Flag: prohibitions of things the file no longer asks for anywhere. Typical pattern: "Do Y, don't do X" where an older version said "Do X".
- Fix: keep "Do Y", drop "don't do X".
- Changes behavior: no, if nothing else in the files mentions X. Otherwise "maybe".

## Legacy references

- Flag: references to rules, steps, files, sections, or names that no longer exist.
- Fix: delete, or point to the current equivalent.
- Changes behavior: no.

## Long prose

- Flag: long passages, often copied from the user's own words, that could be one direct sentence.
- Fix: extract the intent and rewrite it as one short rule.
- Changes behavior: no, if every condition and constraint survives. Otherwise "maybe".

## Test-case patches

- Flag: details from the case used to test the file that became rules: enumerations, specific examples, niches, names.
- Fix: keep the general idea, remove the detail. Replace a needed example with a placeholder template (`[who]`, `[result]`).
- Changes behavior: yes.

## Shifting terms

- Flag: the same thing called by two or more names.
- Fix: pick one name and use it everywhere.
- Changes behavior: no. "Maybe" if the two names could mean different things.

## Instruction and template overlap

- Flag: the instruction file repeats what a template already shows, or the template carries rules.
- Fix:
  - The template defines how the output is written (structure, format).
  - The instruction defines what content is valid.
  - Remove each from the other side.
- Changes behavior: no.

## Misplaced rules

- Flag:
  - rules that hold for the whole file scattered across steps instead of gathered in "Hard rules" at the top
  - rules that apply to a single step sitting in "Hard rules"
- Fix: move rules that hold for the whole file to "Hard rules" at the top; move single-step rules into their step.
- Changes behavior: no, unless the move changes the rule's scope.

## Rules without a step

- Flag: a rule that hangs on no workflow step and is not a hard rule.
- Fix: add the missing step and hang the rule on it, or delete the rule.
- Changes behavior: yes when the rule is deleted or a step is added.

## File splitting

- Flag: content used only at certain moments (one branch, one step, one output type).
- Fix: move it to a reference file linked one level deep from the main file, with a line saying when to read it.
- Changes behavior: no.

## Single responsibility

- Flag: one bullet holding several rules or a rule with parts packed inline.
- Test: mentally delete one part.
  - If the rest still makes sense alone, they are two rules: split into sibling bullets.
  - If the rest loses meaning, the part depends on it: make it a sub-item.
- Fix patterns:
  - enumeration: sub-list
  - sequence: numbered list
  - condition with branches: condition as parent, branches as children
  - exception: sub-item of its rule, never standalone
  - two rules joined by "and" or ";": sibling bullets
  - definition inside a rule: move to where definitions live
  - template or mold: placed under its rule
- Limit: the condition always stays in the parent, so dependent items never read as general rules.
- Changes behavior: no.
