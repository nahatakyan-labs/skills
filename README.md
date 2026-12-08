# nahatakyan-labs/skills

Reusable skills for AI coding agents (Claude Code, OpenCode, Codex, Cursor, Antigravity, etc.).

## Available Skills

| Skill | Purpose |
|---|---|
| [`clean-room-tuning`](skills/clean-room-tuning/SKILL.md) | Mechanical clean-room workflow for tuning prompts, rules, skills, and agent configs without overfitting to test scenarios |

---

## `clean-room-tuning`

### The problem it solves

When tuning AI instructions or agent configurations against live tests, orchestrator agents naturally fall into a **symptom-patching loop**:
- The orchestrator reads test failure logs and forwards a checklist of test symptoms to the fixer.
- Resuming the same fixer/evaluator agents drags old diffs and leaked scenarios into context.
- Instructions grow every round, passing the familiar test scenario while breaking or failing on unseen tasks.

Text rules like *"fix the root cause, don't overfit"* fail because an LLM cannot un-read holdout details already in its context.

### How it works

```mermaid
flowchart LR
    Goal["User Goal + Current Instructions"] --> Fixer["Room A: Fresh Fixer\n(never resumed)"]
    Fixer -->|"Delete/simplify first\n(word count must not grow)"| Target["Target Instructions / Config"]
    Target --> Eval["Room B: Fresh Evaluator\n(1 open dev + ≥2 new holdouts)"]
    Eval -->|"Deletes holdout logs\nbefore returning"| Trash["(Holdout transcripts deleted)"]
    Eval -->|"ONLY blinded scorecard +\nopen dev path"| Coord["Orchestrator"]
    Coord -->|"Goal + open dev + blinded scorecard\n(zero holdout details)"| Fixer
```

- **Mechanical isolation:** Room B deletes holdout transcripts before handback and returns only a blinded scorecard (`PASS/FAIL` per requirement + abstract capability gap class + `OVERFIT — REVERT` flag). Neither the orchestrator nor Room A ever sees holdout details.
- **No blind guessing:** Room A always has **one open dev scenario** so it diagnoses real failure mechanisms from evidence.
- **Fresh agents every round:** Never resumes prior fixer or evaluator agents.
- **No instruction bloat:** Delete/rewrite before adding; revert on recurrence or `OVERFIT — REVERT`.

### Installation

Via [Skills CLI](https://skills.sh/):

```bash
npx skills add nahatakyan-labs/skills@clean-room-tuning -g
```

Or copy manually into your global skills directory:

```bash
# Claude Code
cp -r skills/clean-room-tuning ~/.claude/skills/

# OpenCode
cp -r skills/clean-room-tuning ~/.config/opencode/skills/
```

## License

MIT
