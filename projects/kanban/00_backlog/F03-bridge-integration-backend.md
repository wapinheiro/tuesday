# F03 — Bridge Integration (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Bridge integration (Python ↔ owner `.gs`) |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Hardened Python methods for `archive_and_label` and `push_draft` with secure secret exchange and structured logging.

## Dependencies

- F03-bridge-integration-data
- F02-bridge-backend

## Scope

- `BridgeClient.archive_and_label(message_id)` — POST, verify `ok`
- `BridgeClient.push_draft(message_id, body)` — POST
- Log request id + latency; never log secret or full email body
- On failure after local save: record `gmail_sync_status` column or sync error table (optional flag on email)

## Acceptance Criteria

- [ ] Successful archive call after insert does not raise
- [ ] Failed bridge call leaves email in DB with retriable error flag
- [ ] Integration test against mock fixtures for both actions
- [ ] Works with owner-deployed `.gs` when URL/secret configured

## Testing

### Manual

- [ ] Live test with owner script on 1 test message (staging label)

### Automated

- [ ] `pytest tests/bridge/test_actions.py` — mock HTTP, success/failure paths, retry once on 503

## Out of Scope

- Full sync orchestration (F04)
- Draft generation content (F12)

## References

- [docs/decisions.md](../../../docs/decisions.md)
