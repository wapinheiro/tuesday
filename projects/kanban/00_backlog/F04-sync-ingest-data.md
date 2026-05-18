# F04 — Sync Ingest (Data)

| Field | Value |
|-------|-------|
| **Feature** | Sync ingest pipeline |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Define sync job state fields and email ingest record shape including thread message storage.

## Dependencies

- F01-database-data
- F02-bridge-data

## Scope

- Columns: `gmail_synced_at`, `gmail_sync_error`, `ingested_at`, `raw_payload_json` (optional)
- `thread_messages` stored in child table `thread_messages` or JSON column on thread
- Sync run log: `sync_runs(id, started_at, fetched_count, error_count)`

## Acceptance Criteria

- [ ] Schema migration adds sync-related columns/tables
- [ ] Documented ingest order: fetch → save → bridge archive (decisions)

## Testing

### Manual

- [ ] Migration applies on existing DB from F01

## Out of Scope

- Orchestrator code (F04-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
