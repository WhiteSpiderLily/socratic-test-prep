---
name: question-bank
description: Adds solved problems to a local problem bank and selects saved problems for review by file name. Use when user says question-bank, add-to-bank, save problem, good problem, worth re-solving, random question, pick a problem, choose a question, or wants a reusable practice bank.
---

# Question Bank

## Quick Start

- `$question-bank add`: add the latest problem from the current conversation.
- `$question-bank add [problem text]`: add a pasted problem.
- `$question-bank random [--path <dir>] [--topic <slug>]`: select one saved problem by file name.

Storage directory: `.test-prep/question-bank/`.

## Core Principles

- Save good problems for future re-solving.
- Do not extract problems from PDFs, OCR, or docs.
- Use only the current conversation or the user's pasted text.
- Keep the record small and confirm before writing.

## Fixed Template

Every problem file must use this exact format:

```markdown
## Topic | Subtopic

**Problem**:
...

**Answer**:
...

**Source**: (optional)
```

File name format: `YYYY-MM-DD-<short-topic-slug>.md`.
Collision file name format: `YYYY-MM-DD-<short-topic-slug>-N.md`.

## Add Workflow

Use when the user says `add`, `add-to-bank`, `save`, `add to question bank`, or asks to save a problem.

1. Prefer extracting the latest problem and final answer from the current conversation.
2. If the user pasted content after the invocation, use that content instead.
3. If no problem is available, ask: `Please paste the problem text. You may include the answer and source.`
4. Infer `Topic | Subtopic` from problem content if the user did not provide it.
5. Draft one record using the fixed template.
6. Ask: `Write this? Reply y to write, e to edit, or s to skip.`
7. If the user replies `y`:
   - If `.test-prep/question-bank/` does not exist, run `mkdir -p .test-prep/question-bank`.
   - Choose a file name using the file naming rules below.
   - Write the draft to that file.
   - Reply `Saved to question bank.`
8. If the user replies `e`, revise the draft and confirm again.
9. If the user replies `s`, do not write anything.

## Random Workflow

Use when the user says `random`, `pick a problem`, `choose a question`, or asks for a random question-bank problem.

1. Parse command as `$question-bank random [--path <dir>] [--topic <slug>]`.
2. Use `.test-prep/question-bank/` when `--path` is absent.
3. If the chosen directory does not exist, report that the question-bank directory was not found.
4. List only `.md` file names in the chosen directory. Do not read file contents.
5. Skip `README.md`, `index.md`, and `template.md` if present.
6. If no candidate `.md` files remain, report that the question-bank directory is empty.
7. If `--topic` is present, use host LLM judgment to keep only file names semantically matching the topic slug. Do not implement fixed matching rules.
8. If there are no topic matches, report that no matching question-bank files were found.
9. Choose one candidate at random. Inline shell is allowed; do not add script files.
10. Reply with exactly one line using the absolute file path: `Use socratic-problem-solving with this file path: <path>`

## Field Rules

- `Problem`: preserve the full problem text. Long interview questions are acceptable.
- `Answer`: write the final answer if known. If unknown, write `TBD`.
- `Source`: optional. Omit the line only if no source is known.
- `Topic | Subtopic`: keep short, e.g. `Probability | Conditional probability`, `Stochastic processes | Martingales`, `Algorithms | Dynamic programming`.

## File Naming Rules

- Use the current local date for `YYYY-MM-DD`.
- Build `<short-topic-slug>` from `Topic | Subtopic`.
- Keep the slug lowercase ASCII, hyphen-separated, and short.
- If no topic can be inferred, use `problem`.
- The base file name is `YYYY-MM-DD-<short-topic-slug>.md`.
- Before writing, check only file names in `.test-prep/question-bank/`.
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

- No content duplicate detection.
- No PDF/OCR extraction.
- No database.
- No complex scripts.
- Do not mix this with `mistake-log`: question bank stores problems; mistake log stores blind spots.
