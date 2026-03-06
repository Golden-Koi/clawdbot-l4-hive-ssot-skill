# Memory Compression Guard Protocol (Extract → Canonicalize → Compress → Verify → Repair → Commit)

Use this protocol whenever you are about to compress conversation memory or rewrite summary memory.

## Required preamble (Simon)
Before starting the cycle, output:
1) What have I done in this session
2) What is on my TODO list

## Protocol
1) Freeze: define turn range + snapshot current memory state.
2) Extract: atomic memory items from raw turns (no prose).
3) Classify: P0/P1/P2/P3.
4) Canonicalize: entities/aliases/dates/status/negations.
5) Protected set: all P0+P1.
6) Golden questions: generate checks from protected set.
7) Candidate: build structured memory bundle + compact summary.
8) Validate: recall + contradictions + unsupported facts.
9) Repair (if needed): reinsert missing protected items; do not invent evidence.
10) Commit only if hard gates pass; else rollback.
11) Audit: record decisions + metrics.

## After the cycle
Immediately re-read:
- `memory/YYYY-MM-DD.md` (today)
- `MEMORY.md` (main session only)

Then continue normal operation.
