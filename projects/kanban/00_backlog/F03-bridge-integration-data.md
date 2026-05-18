# F03 — Bridge Integration (Data)

| Field | Value |
|-------|-------|
| **Feature** | Bridge integration (Python ↔ owner `.gs`) |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Document POST action payloads and idempotency expectations for ingest-side Gmail mutations.

## Dependencies

- F02-bridge-data

## Scope

- Extend `docs/bridge-api.md`:
  - `archive_and_label`: `{ "action": "archive_and_label", "message_id": "..." }` → label `Tuesday/Processed`, archive, mark read
  - `push_draft`: `{ "action": "push_draft", "message_id": "...", "body": "..." }`
- Note: owner supplies production `.gs`; this doc is the contract both sides honor
- Idempotency: safe to retry same `message_id` after local commit

## Acceptance Criteria

- [ ] Fixture for each POST action in `tests/fixtures/bridge/`
- [ ] Success response: `{ "ok": true, "message_id": "..." }`
- [ ] Documented failure codes: `NOT_FOUND`, `AUTH_FAILED`, `QUOTA`

## Testing

### Manual

- [ ] Owner `.gs` reviewed against this doc (sign-off checkbox in PR)

## Out of Scope

- Writing Apps Script (owner)

## References

- [docs/decisions.md](../../../docs/decisions.md)
