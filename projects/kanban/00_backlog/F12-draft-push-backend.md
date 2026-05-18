# F12 — Draft, Edit & Push (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Draft generation, edit & push |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Gemini Pro generates reply draft; user edits stored; push via bridge `push_draft` (thread reply-all draft).

## Dependencies

- F12-draft-push-data
- F11-context-panel-backend
- F03-bridge-integration-backend
- F06-session-backend

## Scope

- `DraftService.generate(email_id)` — Pro, Act emails primarily
- `DraftService.save_edit(email_id, final_body)` — writes edit_history
- `DraftService.push(email_id)` — POST bridge, set `pushed_at`, increment session counter
- Store AI vs final in edit_history on push (not used in prompts v1)

## Acceptance Criteria

- [ ] Generate returns non-empty draft for Act fixture
- [ ] Push calls bridge with correct message_id and body
- [ ] Push is draft-only (never send) — verified by bridge contract
- [ ] edit_history row created on push with ai_body and final_body

## Testing

### Automated

- [ ] `pytest tests/draft/test_draft.py` — mock Pro + mock bridge push

### Manual

- [ ] Live push to Gmail test account (owner): thread draft appears in Gmail

## Out of Scope

- Sending email directly
- Attachment mentions in body

## References

- [docs/decisions.md](../../../docs/decisions.md)
