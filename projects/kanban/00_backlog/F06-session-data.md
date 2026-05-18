# F06 — Session & Report (Data)

| Field | Value |
|-------|-------|
| **Feature** | Session management & productivity report |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Schema for sessions and per-session counters (processed, drafts pushed).

## Dependencies

- F01-database-data

## Scope

- `sessions`: `id`, `started_at`, `ended_at`, `emails_processed`, `drafts_pushed`, `duration_seconds`
- Link emails to `session_id` on sync ingest
- Increment `drafts_pushed` on successful push (F12)

## Acceptance Criteria

- [ ] Migration adds `session_id` FK on emails (nullable for legacy)
- [ ] Only one active session (ended_at IS NULL) at a time

## Testing

### Manual

- [ ] SQL query lists open session

## Out of Scope

- Report UI (F06-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
