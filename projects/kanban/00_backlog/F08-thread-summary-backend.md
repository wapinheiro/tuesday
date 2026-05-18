# F08 — Thread Context & Summary (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Thread context & summarization |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

After ingest, Gemini Flash generates `rolling_summary` from last 5–10 thread messages.

## Dependencies

- F08-thread-summary-data
- F04-sync-ingest-backend
- F07-triage-backend (order: can run parallel after ingest)

## Scope

- `ThreadSummaryService.summarize(thread_id)` — Flash prompt with bullet output
- Store summary on `threads` row
- Idempotent: re-summarize only if new messages since last summary

## Acceptance Criteria

- [ ] Thread with 3 messages → non-empty summary under 500 words
- [ ] API failure → thread row unchanged; error logged; sync continues
- [ ] Summary used later by F11 context assembler

## Testing

### Automated

- [ ] `pytest tests/thread/test_summary.py` — mock Flash, summary persisted

### Manual

- [ ] Dev Debug shows thread id + summary preview

## Out of Scope

- Right panel UI (F08-frontend, F11)

## References

- [docs/decisions.md](../../../docs/decisions.md)
