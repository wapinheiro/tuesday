# F02 — Gmail Bridge Contract (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Gmail bridge contract |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Python `BridgeClient` with typed methods parsing fixtures and calling the Web App URL.

## Dependencies

- F02-bridge-data
- F00-foundation-backend

## Scope

- Pydantic models mirroring `docs/bridge-api.md`
- `BridgeClient.fetch_unread(limit=50)` → list of messages
- `BridgeClient.post_action(action, **kwargs)` generic POST
- Attach secret from config; timeout + basic retry on 5xx
- `MockBridgeClient` reading fixtures for offline dev

## Acceptance Criteria

- [ ] Parse sample GET fixture without validation errors
- [ ] Invalid secret → raises `BridgeAuthError` with clear message
- [ ] Mock mode switchable via `BRIDGE_MOCK=true` env

## Testing

### Manual

- [ ] Mock mode returns 3 messages from fixture

### Automated

- [ ] `pytest tests/bridge/test_client.py` — parse fixtures, mock HTTP 401/500 handling

## Out of Scope

- Per-message ingest loop (F04)
- Streamlit test button (F02-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
- `docs/bridge-api.md` (created in F02-data)
