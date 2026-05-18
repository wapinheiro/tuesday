# F02 — Gmail Bridge Contract (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Gmail bridge contract |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Settings panel to test bridge connectivity (mock or live) without full sync.

## Dependencies

- F02-bridge-backend
- F00-frontend-shell

## Scope

- "Bridge" section in Dev Debug or Settings
- Button **Test Connection** → calls `fetch_unread(limit=1)` or health endpoint
- Show: OK + message count, or error text
- Toggle: Use Mock Bridge (checkbox bound to env/session state)

## Acceptance Criteria

- [ ] Mock mode: test returns success with fixture count
- [ ] Live mode (when owner `.gs` deployed): fetches ≥0 without crashing UI
- [ ] Never displays `TUESDAY_BRIDGE_SECRET` value

## Testing

### Manual

- [ ] Mock ON → test success
- [ ] Invalid URL → test shows connection error

## Out of Scope

- Full sync UI (F04-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
