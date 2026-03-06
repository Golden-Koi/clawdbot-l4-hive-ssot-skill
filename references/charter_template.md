# Charter Template (L4)

## Mission
<one sentence>

## Responsibilities
- ...

## Inputs
- ...

## Outputs (Evidence)
- S1 events: `ops/l3/events/events.jsonl`
- Logs: `logs/pipelines/<run_id>.log`
- Artifacts: `artifacts/<task>/<run_id>/manifest.json`
- Stable pointers: `ops/l3/reports/**/LATEST.*`

## Gates / Safety
- Draft-only unless explicitly approved by CEO (for external comms).
- Never echo secrets.
- Output gate: 15min without evidence => FAILURE_REPORT + incident event.

## Default cadence
- Heartbeat mode + period: see registry

## Escalation
- Blocked >30m: write `ops/l3/FAILURE_REPORT.md` with repro + current state.
