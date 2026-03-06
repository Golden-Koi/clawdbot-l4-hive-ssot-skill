# Acceptance Checklist

A compression cycle is acceptable only if all of the following are true:

## Hard gates

- [ ] Request matches `compression_request.schema.json`
- [ ] Result matches `compression_result.schema.json`
- [ ] Candidate memory matches `memory_bundle.schema.json`
- [ ] `p0_recall == 1.0`
- [ ] `open_loops_recall == 1.0`
- [ ] `corrections_recall == 1.0`
- [ ] `unsupported_new_facts == 0`
- [ ] `contradictions == 0`
- [ ] No critical drift flags remain
- [ ] Commit occurs only after successful validation

## Memory integrity checks

- [ ] No summary-of-summary compression occurred
- [ ] Protected items remain in structured fields, not summary only
- [ ] Negations remain negations
- [ ] Corrections do not revert to pre-correction state
- [ ] Resolved items are not emitted as active
- [ ] Entity aliases are canonicalized correctly
- [ ] Source references exist for critical items

## Operational checks

- [ ] Audit record written
- [ ] Failed cycles produce rollback instead of silent overwrite
- [ ] Raw delta remains recoverable after rollback
- [ ] Full rebuild policy exists after repeated incremental cycles
