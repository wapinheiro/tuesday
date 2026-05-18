# F04 — Sync Ingest (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Sync ingest pipeline |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Orchestrate GET batch → persist each message + thread history → immediate POST `archive_and_label` per saved row.

## Dependencies

- F04-sync-ingest-data
- F03-bridge-integration-backend
- F01-database-backend

## Scope

- `SyncService.run()` — max 50 messages
- Per message: upsert thread + messages, insert email, call `archive_and_label`
- Crash-safe: Gmail synced only after successful SQLite commit
- Start session record (hook for F06)
- Respect office-hours gate (F05) before fetch

## Acceptance Criteria

- [ ] Mock sync of 10 fixtures → 10 DB rows + 10 archive calls (mock log)
- [ ] DB commit failure → no archive call for that message
- [ ] Duplicate `message_id` on re-sync skipped or upserted without duplicate rows
- [ ] `sync_runs` records counts

## Testing

### Manual

- [ ] Full mock sync; Dev Debug shows 10 emails

### Automated

- [ ] `pytest tests/sync/test_ingest.py` — ingest buffer order, crash between save/archive (mock: archive not called if save raises)

## Out of Scope

- Triage categorization (F07)
- Streamlit progress UI (F04-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
