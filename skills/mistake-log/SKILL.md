---
name: mistake-log
description: Maintains a minimal problem-solving mistake log focused on problem text, blind spots, topics, and transfer signals. Use when user wants to add mistake notes, says mistake-log, mistake notebook, record mistake, or wants to capture a transferable blind spot from a solved problem.
---

# Mistake Log

## Quick Start

- `$mistake-log add`: draft one mistake record from the current conversation, then ask before writing.

Storage directory: `.test-prep/mistake-log/`.

## Core Principles

- Record only thinking blind spots and transferable signals.
- Do not record full solutions, formula derivations, or long interview notes.
- Keep fields few, fast to fill, and useful for pre-interview review.

## Fixed Template

Every mistake file must use this exact format:

```markdown
## YYYY-MM-DD | Level | Topic

**Problem**:
...

**Blind spot**:
...

**Breakthrough signal**:
When seeing ..., first think of ...

**Ask myself next time**:
...
```

`Level` must be one of: `Concept`, `Approach`, `Technique`.

File name format: `YYYY-MM-DD-<short-topic-slug>.md`.
Collision file name format: `YYYY-MM-DD-<short-topic-slug>-N.md`.

## Add Workflow

Use when the user says `add`, `record`, `add to mistake log`, or asks to save a mistake.

1. Prefer extracting the latest problem, stuck point, hint level, and breakthrough from current conversation.
2. If information is insufficient, ask at most 3 questions:
   - What is the problem statement?
   - Is your stuck point a `Concept`, `Approach`, or `Technique` issue?
   - What wording or structure should make you think of the right method next time?
3. Draft one record using the fixed template.
4. Ask: `Write this? Reply yes to write, edit to revise, or skip to discard.`
5. If the user replies `yes`:
   - If `.test-prep/mistake-log/` does not exist, run `mkdir -p .test-prep/mistake-log`.
   - Choose a file name using the file naming rules below.
   - Write the draft to that file.
   - Reply with the file path and written content.
6. If the user replies `edit`, revise the draft and confirm again.
7. If the user replies `skip`, do not write anything.

## Extraction Rules

- `Problem`: write the original problem or the user's restatement. Do not write source labels.
- `Blind spot`: write the root mistaken intuition, not a problem summary.
- `Topic`: use short tags, e.g. conditional expectation, martingale, OST, Bayes, PDE, Ito, symmetry, DP, absorbing Markov chain.
- `Breakthrough signal`: must come from problem wording or structure. Avoid vague summaries.
- `Ask myself next time`: must be one question usable in a live interview.

## File Naming Rules

- Use the current local date for `YYYY-MM-DD`.
- Build `<short-topic-slug>` from `Topic`.
- Keep the slug lowercase ASCII, hyphen-separated, and short.
- If no topic can be inferred, use `mistake`.
- The base file name is `YYYY-MM-DD-<short-topic-slug>.md`.
- Before writing, check only file names in `.test-prep/mistake-log/`.
- Treat only these names as collisions:
  - exact base: `YYYY-MM-DD-<short-topic-slug>.md`
  - numbered: `YYYY-MM-DD-<short-topic-slug>-N.md`, where `N` is digits only
- Do not treat longer similar prefixes as collisions, e.g. `YYYY-MM-DD-<short-topic-slug>-extra.md`.
- If there are collisions, list the matching file names before choosing the new name.
- If the base file does not exist, use the base file name.
- If the base file exists, start at `N=2` and use the first unused number.
- Reuse gaps: if `-2.md` was deleted but `-3.md` exists, use `-2.md`.
- Collision handling checks file names only. Do not compare problem content.

## Boundaries

- No random question bank.
- No review workflow yet.
- No database.
- No complex scripts.
- Do not expand this into a knowledge management system.
