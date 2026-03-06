---
name: L4 Hive SSOT Framework
description: Build and operate an L4 Agent Hive with SSOT (registry+board+charters), evidence contracts, and guarded memory compression. Use when you need to (1) define L4 agents/duties, (2) enforce evidence-first operations (events/logs/manifests/snapshots), (3) update an L4 board from live evidence, or (4) run memory compression safely with a validation checklist.
---

# L4 Hive SSOT Framework

## What this skill gives you
A deterministic, auditable operating pattern for a multi-agent "Hive":
- L4 registry (agents, cadence, memory paths)
- L4 charters (duties + evidence + gates)
- L4 board (one-glance status)
- Evidence contract for every run (S1/S3/S4)
- Guarded memory compression protocol (no drift / no hallucinated facts)

## Core loop (L4 operations)
1) Read SSOT:
   - `ops/l4/agents/registry.yaml`
   - `ops/l4/TODO.md`
   - `ops/l4/board.md`
2) For each agent:
   - ensure charter is non-stub and matches registry/TODO
   - ensure TODO items map to evidence paths
3) Pull newest evidence pointers (from events/logs/manifests/snapshots)
4) Update `ops/l4/board.md` with:
   - Doing / Blocked / Next
   - Latest evidence pointers (paths + run_id)
5) Commit + push (SSOT)

## Guarded memory compression (MANDATORY)
When you are about to compress memory or rewrite summary memory:
1) Write a 2-line preamble:
   - What have I done in this session
   - What is on my TODO list
2) Run the Memory Compression Guard protocol:
   - read: `references/memory_compression_guard_protocol.md`
   - verify: `references/memory_compression_acceptance_checklist.md`
3) After commit/rollback, immediately re-read:
   - `memory/YYYY-MM-DD.md` (today)
   - `MEMORY.md` (main session only)

## Templates
- L4 charter template: `references/charter_template.md`
- L4 board template: `references/board_template.md`
- L4 registry template: `references/registry_template.yaml`

## Notes
- Keep all outward publishing gated by CEO approval.
- Never echo secrets in evidence.
