# test-prep

Problem practice — Socratic guidance, mistake capture, and a reusable question bank, all as plain Markdown on local disk.

## Skills

| Skill | Purpose |
|-------|---------|
| `socratic-problem-solving` | Step-by-step coaching through one problem. Never reveals the answer early. Four progressive hint levels, ending in a full derivation only after the user says `I give up`. |
| `mistake-log` | Captures thinking blind spots and transferable breakthrough signals from solved problems. Minimal fields, fast to fill, useful for pre-interview review. |
| `question-bank` | Saves good problems worth re-solving. Picks a random saved problem by file name and hands the path to `socratic-problem-solving` for another round. |

All data lives under `.test-prep/` in your current working directory:

```
.test-prep/
├── mistake-log/      # YYYY-MM-DD-<topic-slug>.md
└── question-bank/    # YYYY-MM-DD-<topic-slug>.md
```

No database, no scripts, no network calls. Just Markdown files you fully own.

## Install

Copy this `test-prep` directory (the folder containing `skills/`) into your project's skills folder:

```bash
# Claude Code
cp -r /path/to/test-prep/skills/* /path/to/project/.claude/skills/

# Or any agent harness that reads .agents/skills/
cp -r /path/to/test-prep/skills/* /path/to/project/.agents/skills/
```

After install, verify the three skills are discovered by your harness (e.g. in Claude Code they appear in the skills list).

## Scenarios and Usage

### 1. Practice one problem with hints, no early answers

Paste a problem (or point at a question-bank file) and ask for Socratic coaching.

```
$socratic-problem-solving
[Paste your problem here]
```

Or hand it a saved file:

```
$socratic-problem-solving
/Users/you/project/.test-prep/question-bank/2026-06-14-conditional-expectation.md
```

Flow:
1. The skill restates only the problem (ignores any embedded answer).
2. You attempt. It replies one guiding question at a time.
3. Hint levels escalate only when you are stuck: **Direction Hint → Concrete Clue → First Operation → Give-Up Mode**.
4. Say `I give up` only when you want the full derivation.

### 2. Record a blind spot from a problem you just solved

Right after solving (or getting unstuck) in a conversation:

```
$mistake-log add
```

The skill drafts one record using the fixed template:

```markdown
## 2026-06-14 | Approach | Conditional expectation

**Problem**:
...

**Blind spot**:
...

**Breakthrough signal**:
When seeing ..., first think of ...

**Ask myself next time**:
...
```

Confirm with `yes` to write, `edit` to revise, or `skip` to discard.

### 3. Save a good problem for re-solving

```
$question-bank add
```

Pulls the latest problem and answer from the current conversation and drafts:

```markdown
## Probability | Conditional probability

**Problem**:
...

**Answer**:
...

**Source**: (optional)
```

Confirm with `y` to write, `e` to edit, or `s` to skip.

### 4. Pull a random problem from the bank

```
$question-bank random
```

Optional filters:

```
$question-bank random --path ./other-bank
$question-bank random --topic martingales
```

Returns one line pointing at a saved file, e.g.:

```
Use socratic-problem-solving with this file path: /abs/path/.test-prep/question-bank/2026-06-14-ost-stopping.md
```

Feed that path back to `$socratic-problem-solving` for a fresh attempt.