# AgentOS v2 — AI Agent Self-Improvement Operating System

## Overview

AgentOS v2 is a complete methodology and toolkit for upgrading a "single-session AI assistant" into a stable, safe, observable, divisible, and continuously improving Agent system.

It is not a single-purpose plugin. It covers six complete layers: governance, orchestration, execution, context, tooling, and observability.

## Architecture

Six-layer architecture:

```
L6 Observability / Evals: trace / checkpoint / review templates
L5 Tooling / Sandbox: first-class tools / ACP isolation / gap roadmap
L4 Context System: L0-L4 layered loading / temperature zones
L3 Execution Fabric: role topology / handoff template / eval-optimizer loop
L2 Orchestration: ACP routing / multi-agent patterns / spawn decisions
L1 Governance: task grading / execution gates / failure taxonomy / guardrails
```

## Core Principles

- Phase 1: Stop bleeding first -> Governance layer
- Phase 2: Then speed up -> Orchestration + Execution layers
- Phase 3: Finally, continuous improvement -> Context + Tooling + Observability closed loop

## Layers in Detail

### L1 Governance

Task grading (L1-L4), execution gates (5 questions before start), failure taxonomy (7 types), stability guardrails (7 rules).

### L2 Orchestration

When to use ACP/sub-sessions, when to handle in main session, 5 multi-agent collaboration patterns.

### L3 Execution

Role topology (5 roles), standard handoff template, evaluator-optimizer loop.

### L4 Context

L0-L4 layered loading with temperature zones (hot/warm/cold), decision tree.

### L5 Tooling

Tool priority (4 levels), gap roadmap (P0-P3).

### L6 Observability

Checkpoint timing (4 moments), trace template, weekly/monthly review.

## Usage

Step 1: Identify task grade — L1/L2/L3/L4  
Step 2: Pass execution gates for L3+  
Step 3: Load memory layers per decision tree  
Step 4: Choose execution mode (simple=main session, complex=ACP)  
Step 5: Set checkpoints at key moments  
Step 6: Update memory layers after task  

## Files

The main skill files are SKILL.md, README.md, and LICENSE. Core deliverables are in the workspace knowledge/ directory.

## File Structure

```
agentos-v2/
├── SKILL.md      # Complete specification
├── README.md     # This file
└── LICENSE       # MIT License

# Core deliverables (in workspace knowledge/ directory)
knowledge/
├── task-grading.md              # L1: Task grading
├── execution-gates-v2.md        # L1: Execution gates
├── failure-taxonomy.md          # L1: Failure classification
├── stability-guardrails-v2.md   # L1: Stability rules
├── context-loading-model.md     # L4: Context layers
├── agent-topology-v2.md        # L3: Role topology (pending)
├── acp-routing-policy.md       # L2: Routing (pending)
├── handoff-template.md         # L3: Handoff (pending)
├── validation-loop.md           # L3: Validation (pending)
├── observability-checkpoints.md # L6: Checkpoints (pending)
└── tooling-gap-roadmap-v2.md   # L5: Gap roadmap (pending)
```

## Quick Start

1. Identify task grade: L1/L2/L3/L4?
2. Pass execution gates for L3+
3. Load memory layers per decision tree
4. Choose execution mode (simple = main session, complex = ACP)
5. Set checkpoints at key moments
6. Update memory layers after task

## Related Skills

- **layered-memory-skill**: L4 context layer implementation
- **executing-plans**: Phase-based plan execution
- **self-improvement-enforcement**: Enforcement layer for AgentOS v2

## License

MIT — free to use, modify, and distribute.
