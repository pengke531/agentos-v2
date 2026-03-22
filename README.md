# AgentOS v2 — Self-Improving AI Agent Operating System

> **Version**: 2.1  
> **Core Principle**: Self-improvement is the engine, not a feature  
> **Architecture**: Six-layer AI Agent system (Governance / Orchestration / Execution / Context / Tooling / Observability)

---

## Overview

AgentOS v2 is a complete operating system for AI agents that upgrades a single-session assistant into a stable, secure, observable, distributable, and continuously self-improving agent system.

Unlike traditional agent frameworks that treat memory or tools as the core, AgentOS v2 treats **self-improvement as the central engine**, with memory as a supporting layer (L4) and governance as the foundation (L1).

---

## Architecture

```
┌────────────────────────────────────────────────────────┐
│  L6 · Self-Improvement Engine ← CORE                  │
│  · Post-Task Review (mandatory after every task)       │
│  · Weekly Review (every Saturday)                      │
│  · Self-Correction (triggered by low scores)          │
│  · Enforcement (blocks perfunctory behavior)           │
│  · Failure Taxonomy (7+1 categories)                   │
├────────────────────────────────────────────────────────┤
│  L5 · Tooling / Sandbox                               │
├────────────────────────────────────────────────────────┤
│  L4 · Context System (L0-L4 layered loading)          │
├────────────────────────────────────────────────────────┤
│  L3 · Execution Fabric                                 │
│  · Agent Topology · Handoff Templates · Valid. Loop   │
├────────────────────────────────────────────────────────┤
│  L2 · Orchestration                                   │
│  · ACP/Routing Policy · Multi-Agent Patterns         │
├────────────────────────────────────────────────────────┤
│  L1 · Governance                                      │
│  · Task Grading · Execution Gates · Failure Taxonomy  │
│  · Stability Guardrails                              │
└────────────────────────────────────────────────────────┘
```

---

## Layer Descriptions

### L1 — Governance
- Task Grading: L1 (direct) / L2 (light multi-step) / L3 (complex) / L4 (high-risk)
- Execution Gates: "Five questions before start"
- Failure Taxonomy: 8 categories with signals and remediation
- Stability Guardrails: Minimum闭环, two-failure stop, no unstable interfaces

### L2 — Orchestration
- ACP / sessions_spawn routing policy
- Multi-agent patterns: Prompt chaining, Routing, Parallelization, Orchestrator-workers, Evaluator-optimizer

### L3 — Execution Fabric
- Role Topology: Master, Planner, Implementer, Verifier, Researcher, Reviewer
- Standard Handoff Template (with fields for: goal, scope, constraints, success criteria, forbidden items, output format)
- Evaluator-Optimizer validation loop

### L4 — Context System
- L0: Master Index (MEMORY.md)
- L1: Domain indexes (user, tech, projects, lessons)
- L2: Daily logs + topic summaries
- L3: Detailed plans and design docs
- L4: Raw evidence (conversations, tool outputs, external fetches)
- Temperature zones: Hot (≤7 days), Warm (7-30 days), Cold (>30 days)

### L5 — Tooling
- First-class tools prioritized
- ACP session isolation for heavy tasks
- Tool gap roadmap (P0: rg, session trace retrieval)

### L6 — Self-Improvement Engine (CORE)
- **Post-Task Review**: Mandatory after every task, scored 1-25
- **Weekly Review**: Every Saturday or after 5 tasks
- **Self-Correction**: Triggered when score ≤ 15 or repeated failures
- **Enforcement**: Pre-commit checklist (5/5 required to commit)
- **Perfunctory Detection**: 6 categories with automatic blocking

---

## Usage

### Activating AgentOS v2

```
Every new session:
  1. Read MEMORY.md (L0)
  2. Check task grade (L1)
  3. Route to appropriate layer

Complex task (L3+):
  1. L1 task grading
  2. L2 orchestration / routing
  3. L3 execution with role assignment
  4. L6 post-task review
  5.沉淀 to L1/L4
```

### Task Grading Quick Reference

| Grade | Type | Action |
|-------|------|--------|
| L1 | Direct (1-step, low risk) | Execute directly |
| L2 | Light multi-step | Write brief plan, execute, verify |
| L3 | Complex | Full plan + executor + verifier + review |
| L4 | High-risk | Full plan + all roles + user confirmation |

### Execution Gates (Start-of-Task Checklist)

Before starting any L2+ task, confirm:
1. What is the goal?
2. What are the success criteria?
3. What are the risk boundaries?
4. What is the tool path?
5. Do we need sub-agents / ACP?

---

## Files

| File | Layer | Description |
|------|-------|-------------|
| `knowledge/task-grading.md` | L1 | Task grading criteria |
| `knowledge/execution-gates-v2.md` | L1 | Start-of-task gates |
| `knowledge/failure-taxonomy.md` | L1 | Failure classification |
| `knowledge/stability-guardrails-v2.md` | L1 | Stability rules |
| `knowledge/agent-topology-v2.md` | L3 | Role definitions |
| `knowledge/acp-routing-policy.md` | L2 | ACP routing rules |
| `knowledge/handoff-template.md` | L3 | Role handoff format |
| `knowledge/validation-loop.md` | L3 | Evaluator-optimizer loop |
| `knowledge/context-loading-model.md` | L4 | Context loading strategy |
| `evidence/L4-implementation.md` | L4 | L4 raw evidence spec |
| `knowledge/observability-checkpoints.md` | L6 | Trace and checkpoint system |
| `knowledge/tooling-gap-roadmap-v2.md` | L5 | Tool gap analysis |
| `knowledge/self-improvement-engine.md` | L6 | Core engine mechanism |
| `knowledge/agentos-v2-pilot.md` | L6 | Pilot validation results |
| `skills/self-improvement-enforcement/` | L6 | Enforcement tool |

---

## Related Skills

- **[layered-memory-skill](https://github.com/pengke531/layered-memory-skill)**: L4 Context System implementation
- **[self-improvement-enforcement](https://github.com/pengke531/self-improvement-enforcement)**: Enforcement tools (validator, pre-commit checklist)

---

## Design Principles

1. **Governance first**: No execution without task grading and success criteria
2. **Self-improvement is the engine**: Not a feature, not optional — it's the core
3. **Enforcement over intention**: Rules without enforcement are just documents
4. **Context is loaded, not flooded**: Index-first, drill down on match
5. **Trace everything**: No trace = no learning = repeated failures

---

## Self-Improvement Engine Flow

```
Task Complete
  → Post-Task Review (mandatory)
       ↓
    Score ≤ 15?
       ↓ yes
    Self-Correction (mandatory)
       ↓
  Experience → memory/lessons.md
       ↓
  Every Saturday → Weekly Review
       ↓
  Systemic issue → Self-Correction
       ↓
  Rule Update → relevant doc / skill
```

---

## Enforcement: Blocking Perfunctory Behavior

### Three-Layer Defense

**Layer 1 — Pre-Commit Checklist**
- 5/5 required to commit
- Blocks: skeleton docs, untested features, unconfirmed changes

**Layer 2 — Perfunctory Classification**
- 6 categories with automatic remediation triggers
- Categories: skeleton documentation, untested features, pre-commit without confirmation, "basically done" hedging, skipped steps, repeated failures

**Layer 3 — Identity Mismatch Detection**
- Checks if commit/message shows: agent overreach, unauthorized decisions, quantity-over-quality behavior

### Enforcement Validator

Run against any skill:
```bash
python skills/self-improvement-enforcement/scripts/enforcement_validator.py <skill-dir>
```

Exit codes: 0 = all pass, 1 = warnings, 2 = serious errors

---

## Verification Results

Pre-commit checklist validation results (2026-03-23):
- ✅ agentos-v2: ALL CHECKS PASSED
- ✅ layered-memory-skill: ALL CHECKS PASSED
- ⚠️ self-improvement-enforcement: PASS with warnings (examples/tests recommended)

---

## License

MIT
