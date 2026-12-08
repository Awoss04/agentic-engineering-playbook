# Agentic Engineering Playbook

> 🇩🇪 [Deutsche Version](README.de.md)

A practical governance and architecture framework for autonomous coding agents (such as Claude Code and Antigravity). Built to replace unguided "vibe coding" with deterministic workflows, explicit approval gates, and automated verification.

## Problem

Autonomous coding agents can generate large amounts of code quickly, but without clear guardrails they often:
- Modify files before understanding the existing codebase
- Introduce architectural drift, duplicated logic, or security regressions
- Skip verification or report success without running tests

## Solution

This playbook enforces a **4-Phase Workflow** (`Analyze → Plan → Approve → Implement & Verify`) combined with modular context rules and security guardrails:

1. **Phase 1 — Analysis:** Read affected files, schemas, and existing conventions before proposing changes.
2. **Phase 2 — Plan & Stop Gate:** Present the goal, affected files, steps, risks, and verification criteria—then **stop and wait for explicit human approval** before editing any file or running destructive commands.
3. **Phase 3 — Modular Implementation:** Execute small, isolated changes following existing standards.
4. **Phase 4 — Verification & Evidence:** Run automated checks and report observed results rather than assumptions.

Additional pillars:
- **Context Hygiene:** Keep rule modules small (< 24 KB) and load skills via progressive disclosure.
- **Security & Zero-Trust:** Never commit secrets, treat external inputs as untrusted data (prompt injection defense), and require explicit confirmation for destructive actions.

## Quickstart

Copy the templates into your project's `.agents/` (or `.claude/`) directory:

```bash
# 1. Clone the playbook
git clone https://github.com/Awoss04/agentic-engineering-playbook.git

# 2. Copy the 4-phase workflow skill and coding standards into your project
mkdir -p your-project/.agents/skills/4-phase-workflow your-project/.agents/rules
cp agentic-engineering-playbook/templates/skills/4-phase-workflow/SKILL.md your-project/.agents/skills/4-phase-workflow/
cp agentic-engineering-playbook/templates/rules/coding-standards.md your-project/.agents/rules/
```

## Repository Structure

- `docs/` — Documentation on context hygiene and security guardrails
- `templates/rules/` — Modular coding and architecture standards
- `templates/skills/4-phase-workflow/` — Reusable `SKILL.md` for the 4-Phase Workflow

## License

[MIT License](LICENSE) — Copyright (c) 2026 Artur Walz
