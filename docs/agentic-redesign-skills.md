# Agentic Legacy Redesign Skills (Personal Global Suite)

This page documents the personal global skill suite for running first-principles
agentic redesigns grounded in REA evidence. The skills themselves are installed
globally as personal Antigravity skills (`~/.gemini/skills/`) rather than
bundled inside this repository, so they remain available across all chats and
projects.

## Installed Global Skills

| Skill | Role | Invocation |
| --- | --- | --- |
| `legacy-to-agentic` | Primary orchestrator enforcing the 7-phase sequence, REA dependency gate, and 13-key YAML blueprint output | `/legacy-to-agentic [product or path]` |
| `agentic-redesign` | Thin alias delegating directly to `legacy-to-agentic` | `/agentic-redesign [product or path]` |
| `rea-inspect` | Phase 2: focused REA inspection across 7 capture dimensions with `seen` / `inferred` / `unknown` tags | `/rea-inspect [feature or flow]` |
| `extract-job` | Phase 3: single-sentence irreducible job-to-be-done + 4 constraint axes (strips UI/brand assumptions) | `/extract-job` |
| `score-suitability` | Phase 4: decomposes the job into loops scored on structure, evaluability, and reversibility | `/score-suitability` |
| `design-agent-surface` | Phases 5–6: minimal backend-first agent surface (tools, schemas, events, evals, observability) + thin human trust layer | `/design-agent-surface` |
| `10x-test` | Phase 7: step-function leverage check (`cost`, `speed`, `reliability`, `scale`) and 6 kill criteria outputting `Go`, `Marginal`, or `Kill` | `/10x-test` |

## Prerequisites

1. **REA available via MCP or CLI:** either an active REA MCP server or the REA
   CLI (`rea` or `npx -y rea-agents@latest`). If registration is missing or
   stale, run `npx rea-agents@latest setup`. Without REA, high-confidence runs
   are refused; an explicitly approved exploratory fallback is capped at
   `confidence: low` and cannot yield `Go`.
2. **Node.js 22+:** used by the bundled zero-dependency phase-gate and blueprint
   validator script (`~/.gemini/skills/legacy-to-agentic/scripts/phase-gate.mjs`).
3. **Inspectable target:**
   - **Desktop / Electron / native / mobile / local DB:** binary, `.app`/ASAR,
     APK/IPA, or quiescent SQLite snapshot reachable on the machine where REA runs.
   - **Web / SaaS:** live browser reachable via loopback CDP or a recorded
     HAR/SAZ capture. Server-only logic remains tagged `unknown`.

## Forced 7-Phase Sequence

Skipping or reordering phases is blocked by `phase-gate.mjs`:

1. **`target-lock`** — confirm exact product, version, surface, and scope
   (`full product` vs one named workflow).
2. **`evidence-gathering`** (`rea-inspect`) — collect REA evidence across core
   objects, state transitions, key actions, data flows, evaluation signals,
   failure modes, and human friction points; record `evidence_id` values.
3. **`irreducible-job`** (`extract-job`) — one-sentence causal transformation
   plus `physics`, `information`, `human_incentives`, and `economics` constraints.
4. **`suitability-scoring`** (`score-suitability`) — score each loop (`1..5`
   structure and evaluability, plus `reversible` / `compensatable` /
   `irreversible`) and isolate `human-residual` authority.
5. **`agent-surface`** (`design-agent-surface`) — minimal orthogonal typed
   tools, observed vs designed schemas, event streams, programmatic evals, and
   observability/recovery guarantees.
6. **`human-layer`** (`design-agent-surface`) — thin human approval/exception
   interface, auditability, and override/kill-switch controls.
7. **`10x-gate`** (`10x-test`) — step-function assessment and 6 kill criteria
   (`category_error`, `pure_social_taste_product`, `insufficient_evaluability`,
   `human_bottlenecked_residual`, `unbounded_liability`, `evidence_vacuum`).

## Basic Usage

Full orchestrated run:

```text
/agentic-redesign Planning Center
```

or in plain language:

```text
Run legacy-to-agentic on Planning Center. Scope: volunteer scheduling workflow only.
```

Step-by-step micro-skill flow:

```text
/rea-inspect the volunteer scheduling flow in Planning Center
/extract-job
/score-suitability
/design-agent-surface
/10x-test
```

## Phase-Gate & Validation CLI

Bundled inside `~/.gemini/skills/legacy-to-agentic/scripts/`:

- `phase-gate.mjs init --state <path> --product <name> --scope <scope> --rea-status <mcp|cli|unavailable>`
- `phase-gate.mjs advance --state <path> --phase <1..7> --summary <text> [--evidence-id <id>] [--verdict <Go|Marginal|Kill>] [--confidence <high|medium|low>]`
- `phase-gate.mjs reset --state <path> --from-phase <1..7>` (re-locks downstream phases when new REA evidence invalidates an earlier phase)
- `phase-gate.mjs status --state <path>`
- `phase-gate.mjs validate <blueprint.yaml> [--state <path>]` (verifies all 13 required top-level keys and cross-field invariants)

## Required Blueprint Keys

```yaml
product:
scope:
evidence_summary:
irreducible_job:
constraints:
loops:
agent_surface:
human_residual:
observability_requirements:
10x_assessment:
go_nogo: # Go | Marginal | Kill
rationale:
next_actions: # non-empty unless Kill
```

## Practical Tips

- Start with a single high-friction workflow before attempting a full-product pass.
- Treat high `unknown` counts as a signal to run another `rea-inspect` pass and
  call `phase-gate.mjs reset --from-phase 2` rather than guessing.
- Treat `Kill` as a successful outcome when core loops fail the structured +
  evaluable test.
- To enforce the core directives in every session even when no skill is invoked,
  add `~/.gemini/skills/legacy-to-agentic/references/system-prompt-snippet.md`
  as a global rule on the Antigravity Customizations page.
