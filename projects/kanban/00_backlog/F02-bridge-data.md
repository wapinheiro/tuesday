# F02 — Gmail Bridge Contract (Data)

| Field | Value |
|-------|-------|
| **Feature** | Gmail bridge contract |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Define JSON request/response schemas for GET unread batch and POST actions shared by Python and Apps Script.

## Dependencies

- F00-foundation-data

## Scope

- Document in `docs/bridge-api.md`:
  - **GET** `?action=fetch_unread&limit=50` response shape
  - **POST** actions: `archive_and_label`, `push_draft`
- Message object fields: `message_id`, `thread_id`, `sender`, `subject`, `body_text`, `received_at`, `thread_messages[]`
- Auth: `X-Tuesday-Secret` header or `secret` in JSON body
- Error envelope: `{ "ok": false, "error": "..." }`

## Acceptance Criteria

- [ ] Example JSON fixtures in `tests/fixtures/bridge/`
- [ ] Max batch 50 documented
- [ ] Search exclusions documented: `-category:promotions -category:social`
- [ ] `push_draft` payload: `message_id`, `draft_body` → creates thread reply draft

## Testing

### Manual

- [ ] Fixtures validate against JSON Schema or pydantic models (F02-backend)

## Out of Scope

- Apps Script implementation (owner-provided `.gs`)
- HTTP client (F02-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
