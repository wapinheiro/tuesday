# F03 — Bridge Integration (Frontend / Dev Debug)

| Field | Value |
|-------|-------|
| **Feature** | Bridge integration |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Dev Debug panel showing last bridge POST request/response (sanitized) for integration troubleshooting.

## Dependencies

- F03-bridge-integration-backend
- F02-bridge-frontend

## Scope

- Display last 5 bridge calls: timestamp, action, message_id, status, latency ms
- "Simulate archive" on selected test message_id (mock mode only)

## Acceptance Criteria

- [ ] After test archive in mock mode, panel shows success entry
- [ ] Response bodies truncated; no secrets

## Testing

### Manual

- [ ] Run simulate archive → entry appears
- [ ] Live failure (wrong secret) → red status in panel

## Out of Scope

- User-facing error toast polish (F04)

## References

- [docs/decisions.md](../../../docs/decisions.md)
