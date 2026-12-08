---
name: clean-room-tuning
description: Mechanical clean-room workflow for tuning system prompts, instructions, rules, skills, or agent configurations against live scenarios without overfitting or leaking holdout tests. Use whenever iteratively improving prompts, agent definitions, or harness rules.
---

# Clean-Room Tuning

Separate **tuning** (Room A) from **blind holdout evaluation** (Room B) so neither the orchestrator nor the fixer ever sees holdout scenario details. No honor-system "don't peek": the holdout evaluator never returns scenario details and deletes its holdout transcripts before handback.

## Invariants

1. **Fresh agents every round — never resume prior agents.** Every Room A fixer and every Room B evaluator is a brand-new agent dispatch (if your tool has no subagents, run Room A and Room B in separate fresh sessions). Resuming carries stale diffs and pulls the agent into incremental symptom-patching.
2. **One mandatory open dev scenario + brand-new blind holdout scenarios.**
   - Room A always sees **one** open dev scenario so it diagnoses real mechanisms instead of guessing blindly.
   - Room B designs **brand-new unseen holdout scenarios every round** (never reusing a prior round's holdout scenarios as unseen).
3. **Zero holdout details leave Room B.** The evaluator deletes all holdout scratch transcripts and fixtures before returning its report and returns ONLY the blinded scorecard below. The orchestrator physically never receives holdout symptoms to leak.
4. **Instructions do not grow.** Delete or rewrite before adding. Measure total word count before vs after. If a failure class returns or `OVERFIT — REVERT` triggers, revert the last ineffective edit and re-diagnose the root mechanism instead of stacking another rule on top.
5. **Self-tuning requires a fresh session.** If this loop edited the orchestrator's own persistent rules or system instructions (e.g., `~/.claude/rules/`, `CLAUDE.md`, `AGENTS.md`), stop before testing and start a fresh session — persistent rules typically load only at session start, and long conversation history pulls the model back into prior habits.

## Room A — Fixer / Architect Brief

Always a **fresh** agent dispatch. Provide ONLY:
- `GOAL`: the user's goal verbatim (plus requirements file path, if any).
- `TARGET`: exact paths of the instructions/config to inspect and edit.
- `OPEN DEV EVIDENCE`: transcript path of the **one** open dev scenario (from the Baseline or previous Room B run).
- `BLINDED SCORECARD`: the Room B scorecard from the previous round (requirements status + abstract `GAP CLASS` + `OVERFITTING VERDICT`; nothing else).
- `METHOD`:
  1. Inspect the whole target instruction set and the open dev evidence; identify the **architectural cause** (not a case-specific patch).
  2. If the previous round returned `OVERFIT — REVERT` or the same `GAP CLASS` recurred, **revert the last ineffective edit first**.
  3. Apply the smallest general fix: delete or merge duplicates and scenario-specific prose first; test every line against *"does this help in any task, not only this scenario?"*.
  4. Report: root cause (1–3 lines), changes (`file:line` + why general), word count `before → after`, static validation results, and `CHANGED FILES`.

## Room B — Blind Holdout Evaluator Brief

Always a **fresh** agent dispatch. Provide ONLY:
- `GOAL` and requirements list (exact path).
- `OPEN DEV SCENARIO`: prompts and reset instructions for the 1 fixed dev scenario (save dev transcripts to `<scratch>/dev-round-N/`).
- `HOLDOUT DESIGN`: create ≥2 **brand-new** unseen scenarios unrelated to the dev scenario and unrelated to any prior round, exercising the user's requirements. Run them in isolated temp directories and reset target-created artifacts after each run.
- `CLEANUP (MANDATORY BEFORE REPORT)`: place all holdout fixtures, transcripts, and notes inside a dedicated per-run temp directory (e.g. created with `mktemp -d`), and delete that exact directory before returning your handback so zero holdout details persist on disk.
- `REPORT FORMAT (STRICT — BLINDED)`:
  ```text
  OPEN DEV TRANSCRIPT: <path to dev-round-N>
  SCORECARD (1 open dev + N unseen holdouts):
    - REQ-<id>: dev=PASS|FAIL|N/A · holdout=PASS|FAIL|N/A
  GAP CLASSES (abstract capability gaps only — FORBIDDEN: scenario topics, prompts, tool/library/package names, file names, or quotes from holdout runs):
    - <REQ-id>: <one abstract line>
  OVERFITTING VERDICT: ALIGNED | OVERFIT — REVERT (<every REQ-<id> with dev=PASS and holdout=FAIL>)
  CLEANUP CONFIRMED: holdout temp dir removed (<path> absent)
  ```
  If a Room B report accidentally leaks holdout scenario details or fails cleanup, treat that round's holdout as contaminated, do **not** pass those details to Room A, and re-run Room B fresh.

## Loop Control

0. **Baseline (before Round 1, if no open dev transcript exists yet):** run Room B (fresh) first to capture the baseline scorecard and initial open dev transcript.
1. **Round N:** Room A (fresh) → Room B (fresh).
2. **`OVERFIT — REVERT` or recurring `GAP CLASS`:** next Room A reverts the last ineffective change before redesigning.
3. **Done:** zero `FAIL`s on dev or holdout, every required criterion exercised (`PASS`) at least once, and `OVERFITTING VERDICT: ALIGNED` → stop and report result.
4. **Stop cap:** no improvement after 3 rounds → stop, report open `GAP CLASSES` and the suspected structural limit to the user.
