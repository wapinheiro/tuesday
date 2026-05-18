# F08 — Thread Context & Summary (Data)

| Field | Value |
|-------|-------|
| **Feature** | Thread context & summarization |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Extend threads table for rolling summary and last activity tracking.

## Dependencies

- F01-database-data
- F04-sync-ingest-data

## Scope

- `threads.rolling_summary` TEXT
- `threads.last_activity` TIMESTAMP
- `threads.message_count` INT optional

## Acceptance Criteria

- [ ] Migration documented
- [ ] Summary max length guideline (e.g. 2KB) in comment

## Testing

### Manual

- [ ] Update rolling_summary via SQL; read back OK

## Out of Scope

- Flash summarization (F08-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
