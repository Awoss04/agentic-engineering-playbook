---
name: 4-phase-workflow
description: >-
  Mandatory workflow for every non-trivial task: Analyze -> Plan -> Approve ->
  Implement & Verify. Use when a task involves modifying files, refactoring,
  adding features, fixing bugs, or any multi-step work across multiple files.
  Prevents uncontrolled vibe coding via a strict approval gate before the first
  edit.
---

# 4-Phase Workflow

**Human steers, agent executes.** The human is the architect and control gate;
the agent is the implementing builder. Quality comes from verification, not
from blindly accepting AI-generated code.

This workflow is **mandatory** for any task that creates, edits, or deletes one
or more files. Pure read/research/explanation tasks without file changes only
require Phase 1 and Phase 4 (a concise, verified summary without a plan gate).

---

## Phase 1 — Analysis & Context

**Goal:** Know the facts before discussing changes.

1. **Read existing files; do not guess.** Open and read the affected files.
   Never rely on memory or assumptions about unseen paths.
2. **Check conventions.** Inspect existing naming, architecture, structure,
   and neighboring modules in the repository.
3. **Map dependencies.** Identify which files, schemas, data formats, or
   configurations are affected and what consumes the code you plan to change.
4. **Surface discrepancies.** If you find something unexpected (e.g., a bug,
   outdated docs, or dead paths), report it in Phase 2 instead of silently
   rewriting unrelated code.
5. **Check project rules:** Read `GEMINI.md` / `CLAUDE.md` and any modular
   rule files (e.g., `.agents/rules/*.md`) before planning.

> **Rule:** Never assume the contents of unread files or paths. Read the facts
> first.

**Phase 1 Output:** Precise knowledge of *what* is affected and *why*.

---

## Phase 2 — Plan & Approval Gate

**Goal:** The human decides *whether* and *how* to build.

Present in chat (without modifying any file):

1. **Goal** — what will be achieved, in one sentence.
2. **Affected Files** — concrete file paths and the reason for each.
3. **Steps** — ordered, small, self-contained implementation steps.
4. **Risks & Assumptions** — what could break and what is assumed.
5. **Verification** — how success will be objectively tested and proven.

### ⛔ STOP GATE

> **Wait for explicit user approval before creating, modifying, deleting, or
> moving any file, and before running any destructive or deploying command.**
>
> Approval applies **only to what was specified in Phase 2**. If the plan
> changes mid-task, the stop gate applies again.
> Exception: Explicitly scoped trivial micro-tasks (e.g., a single typo fix)
> when pre-approved by the user.

### Good Plan Properties

- **Concrete over abstract:** `src/app.js: lines 272-279` instead of "update logic".
- **Justified:** Why this file, why this order.
- **Verifiable:** Every step has an observable check.
- **Complete:** Includes cleanup (removed CSS/imports, updated tests, docs).

---

## Phase 3 — Implementation

**Goal:** Clean, modular, minimal.

1. **Smallest steps first.** Finish and verify each step before starting the
   next.
2. **Follow existing standards.** Match the repository's architecture, naming,
   style, and error handling.
3. **No over-engineering.** No abstractions for a single use case, no
   unrequested features, no speculative scaffolding.
4. **Finish the full path.** If Phase 2 lists N files, complete all N files—
   including cleanup and test updates.
5. **No side quests.** Do not refactor unrelated code outside the approved plan.
6. **Clarity over cleverness.** Code must be understandable without extra
   context.

### Abort Conditions — Return Immediately to Phase 1

- The plan turns out to be wrong (incorrect assumption about code or data).
- A test fails due to an unexpected cause outside the plan.
- The scope grows significantly beyond the approved plan.
- You hit something that violates project security or architecture rules.

> **Never expand scope unilaterally.** When in doubt, stop and ask.

---

## Phase 4 — Verification & Documentation

**Goal:** Evidence over claims. Report success **after** it is verified—not
because it sounds plausible.

### 1. Run Verification

Run the project's test suite, linter, and build checks (e.g., `npm test`,
`pytest`, or the project's verification script).

### 2. Inspect Results, Not Just Exit Codes

- Did **all** steps and test cases actually run and pass?
- Were any assertions skipped or relaxed?
- On failure: **fix the root cause** instead of weakening or skipping tests.

### 3. Verify Artifacts

- Build outputs are up to date and consistent.
- Links and relative paths resolve cleanly.
- No secrets, API keys, private IPs, or unintended external requests in the diff.

### 4. Report Honestly

Keep it concise and verifiable:

- **What** changed (concrete file paths).
- **Why** (rationale from the approved plan).
- **Verification** — exact commands run and observed results.
- **Open items** — anything intentionally left untouched or unresolved.

### 5. Update Documentation (If Structure or Behavior Changed)

Only when architecture, commands, or rules changed:
- `README.md` / `GEMINI.md` / `CLAUDE.md`
- Relevant rule or skill files

---

## Pre-Completion Checklist

- [ ] Phase 1: Existing files read; no unverified assumptions
- [ ] Phase 2: Plan presented and **explicitly approved**
- [ ] Phase 3: Only approved files modified; full scope completed
- [ ] Phase 4: Checks green; artifacts verified; honest report delivered

---

## Quick Reference

1. **Read** — What is affected?
2. **Plan** — Goal, files, steps, verification. Wait for approval.
3. **Build** — Modular, strictly within the plan.
4. **Prove** — Test, verify artifacts, report observed results.

## Common Anti-Patterns

| Anti-Pattern | Why It Fails | Better |
| --- | --- | --- |
| "I'll check that right after" | Guessing instead of facts | Read first, then decide |
| Editing without approval | Loss of human control | Enforce the Stop Gate |
| Fixing only the main file | Half-finished work, dead code | Complete the full path |
| Skipping tests because "trivial" | Silent regressions | Run checks, show output |
| Reporting without evidence | Claim instead of proof | Cite exact test output |
| Reinventing local patterns | Inconsistent codebase | Follow existing conventions |
