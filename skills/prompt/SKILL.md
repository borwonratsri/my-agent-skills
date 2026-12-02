---
name: prompt
description: Use when the user invokes /prompt or asks to tune, structure, or align a rough task prompt before instructing an AI agent to execute work.
disable-model-invocation: true
---

# Prompt Alignment & Calibration (`/prompt`)

Calibrate a rough user request into an aligned, low-waste prompt **before** an agent executes the task.

> **STOP Gate:** `/prompt` outputs the calibrated prompt only. Keep the underlying workspace untouched: leave target files unedited, skip state-changing commands, and wait for user approval before executing the tuned prompt.

## Steps

### 1. Silent Fact Check (Read-Only)
When an active workspace exists and the draft names or implies files, symbols, or configs (`package.json`, `PROJECT_CONTEXT.md`, target paths), inspect them with read-only tools first. Gather observable workspace facts yourself rather than asking the user.

### 2. Classify Alignment Tier (`Spec Uncertainty x Blast Radius`)
Pick exactly one tier:

| Tier | Trigger Condition (Observable Predicate) | Action |
| :--- | :--- | :--- |
| **Tier 0 (`Fast Brief`)** | Single clear intent AND local reversible edit (e.g., 1-file/1-element change) | Output **Template A** (4 lines). Ask **0 questions**, add **0 unrequested scope**, omit `Decisions Needed`. |
| **Tier 1 (`Aligned Prompt`)** | Multi-file or multi-step task where clear defaults exist without changing core intent | Output **Template B** with 1–3 explicit `Default Assumptions`. Omit `Decisions Needed`. |
| **Tier 2 (`Clarify Blockers`)** | Missing core goal, contradictory constraints, subjective target (e.g., *"clean up / improve"* without dimension), OR irreversible/external blast radius (delete, deploy, schema break, external send) | Output **Template B** (using `[TBD from D#]` only on unresolved fields) AND append **`Decisions Needed`** (`1–3` high-EVPI multiple-choice items with `(Recommended)` first). |

### 3. Rewrite Using the 6 Alignment Laws
1. **Positive Output Contract:** Convert every style/code/length prohibition (*"don't write long summaries"*, *"avoid complex code"*, *"never use jargon"*) into an affirmative specification of what the output or code **is** (exact structure, line/word budget, simplicity pattern, allowed primitives). Move scope exclusions strictly into `Non-Goals`.
2. **Observable Predicates Only:** Delete nuance and escape hatches (*"unless necessary"*, *"if needed"*, *"where appropriate"*, *"this rule doesn't apply to..."*). Express real branches as `If <observable condition>, then <exact action>` (e.g., `If a shared file requires changes, stop and report the exact blocker before editing it`).
3. **Context Pointers over Dumps & Fluff:** Reference exact `@file` / `path/to/file` targets and existing exemplar files. Omit generic persona padding (*"Act as a senior engineer"*) and repo-wide defaults already living in `AGENTS.md`/`GEMINI.md`.
4. **Explicit `Non-Goals`:** Name concrete files, modules, APIs, or refactors that stay untouched.
5. **Binary + Exhaustive `Done Gate`:** End with executable verification commands or checkable output criteria (e.g., `npm run typecheck`, `pytest path/test_x.py`, or exact before/after UI check across all modified views).
6. **Language Match:** Match the user's working language (e.g., concise Thai prose paired with exact English technical terms, identifiers, file paths, and CLI commands).

## Output Format

Deliver parts in this exact order:

### 1. `Fixes Applied`
- **Tier 0:** 1 concise line stating the tier and primary cleanup.
- **Tier 1 / Tier 2:** 2–3 concise bullets naming the exact traps fixed (e.g., converted negations to positive contract, replaced nuance clause with stop-and-report predicate, scoped `Non-Goals`, added binary `Done Gate`).

### 2. `Tuned Prompt`
Provide **one** copy-ready fenced `markdown` block using the matching template:

**Template A — `Tier 0` Fast Brief (4 lines exactly):**
```markdown
Goal: <single concrete change or answer>
Target: <exact file path / symbol / reference pattern>
Non-Goals: <files or behaviors left untouched>
Done Gate: <exact verification command or observable check>
```

**Template B — `Tier 1 / Tier 2` Aligned Task Prompt:**
```markdown
# Goal
<atomic outcome and target user/system behavior>

# Context & Pointers
- Target files/symbols: <exact paths or `[TBD from D1]`>
- Reference pattern: <existing exemplar file/convention or source of truth>

# Non-Goals (Out of Scope)
- <explicit files, APIs, or behaviors left untouched>

# Constraints & Assumptions
- <affirmative architectural/code/style specification>
- <If [observable predicate], then [exact stop/escalation or branch action]>
- Default assumptions: <1–3 explicit defaults>

# Output Contract & Done Gate
- Deliverable format: <exact structure, line/length bound, language>
- Verification: <binary pass/fail test, typecheck, build, or visual check>
```

### 3. `Decisions Needed` (`REQUIRED` for Tier 2; omit completely for Tier 0 and Tier 1)
List 1–3 numbered high-EVPI questions. Put concrete options under each question with `(Recommended)` first so the user can approve or pick in one reply:

```markdown
1. **<Decision title>:** <Option A (Recommended)> | <Option B> | <Option C>
```

## Red Flags — Stop and Correct

| Rationalization / Slip | Why It Fails | Required Correction |
| :--- | :--- | :--- |
| *"I'll just apply the fix while I'm here"* | Violates STOP Gate; executes unaligned work | Return the tuned prompt only; wait for user go-ahead |
| Keeping *"ห้าม / อย่า / Don't / Avoid"* in style or code rules | Negation backfire activates the unwanted behavior | Rewrite as an affirmative target in `Constraints` or `Deliverable format`, or move file exclusions to `Non-Goals` |
| Leaving *"ยกเว้นถ้าจำเป็น / unless needed"* | Nuance clause invites silent scope creep | Replace with `If <observable condition>, stop and ask before editing` |
| Expanding a 1-line edit into Template B + extra hover/refactor ideas | Inflates context load and adds unrequested scope | Use **Template A** (4 lines) with 0 extra scope |
| Ending with *"ensure everything works"* | Uncheckable completion criterion | Specify an exact command or binary observable check |
