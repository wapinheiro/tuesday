# F06 — Session & Report (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Session management & productivity report |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Start session on sync; end session computes stats for productivity report.

## Dependencies

- F06-session-data
- F04-sync-ingest-backend

## Scope

- `SessionService.start()` called at sync begin
- `SessionService.end()` sets `ended_at`, aggregates counts
- `get_active_session()` for UI
- Count emails with `session_id` matching as "processed"

## Acceptance Criteria

- [ ] Sync creates new session if none active
- [ ] End session returns dict: `{emails_processed, drafts_pushed, duration_minutes}`
- [ ] Second sync without end → continues same session OR policy documented (recommend: continue same session until End)

## Testing

### Automated

- [ ] `pytest tests/session/test_session.py` — start, add emails, end counts

### Manual

- [ ] End session after mock sync → non-zero emails_processed

## Out of Scope

- Historical report list (Phase 2)

## References

- [docs/decisions.md](../../../docs/decisions.md)
