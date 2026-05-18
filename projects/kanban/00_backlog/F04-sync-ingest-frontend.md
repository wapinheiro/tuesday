# F04 — Sync Ingest (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Sync ingest pipeline |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

**Sync Inbox** button with progress indicator and result summary.

## Dependencies

- F04-sync-ingest-backend
- F05-office-hours-frontend (soft — can ship without gate first)

## Scope

- Header button: **Sync Inbox**
- Spinner + "Fetched N, synced N to Gmail, errors M"
- Disable during sync; surface office-hours block message from F05 when applicable

## Acceptance Criteria

- [ ] Click sync (mock) → progress → success message with counts
- [ ] Errors listed with message_id links in expander
- [ ] Button disabled while job running

## Testing

### Manual

- [ ] Mock sync 50 messages → UI completes under 60s (mock)
- [ ] Induce one archive failure → error count = 1, others succeed

## Out of Scope

- Bucket display (F07-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
