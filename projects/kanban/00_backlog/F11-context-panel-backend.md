# F11 — Context Panel (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Context & co-pilot panel |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

`ContextAssembler.build(email_id)` gathering metadata, thread summary, topic long-term memory, active body.

## Dependencies

- F11-context-panel-data
- F08-thread-summary-backend
- F09-topics-backend

## Scope

- Topic memory: aggregate emails with same `topic_id` (count, date range, chunk summaries not full bodies)
- Sender trend optional: count emails from sender in 90 days (simple SQL)
- Return `EmailContextDTO`

## Acceptance Criteria

- [ ] Act email returns all sections populated when data exists
- [ ] No full bodies from historical emails in DTO (only chunks/summaries)
- [ ] Used by F12 draft generator as prompt input

## Testing

### Automated

- [ ] `pytest tests/context/test_assembler.py` — fixture DB, DTO fields present, no leaked historical full body

### Manual

- [ ] Print DTO for sample email; verify lengths

## Out of Scope

- Streamlit layout polish (F11-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md) §3.1
