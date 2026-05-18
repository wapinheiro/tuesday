# F10 — Needs Classification (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Needs classification (chat) |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Gemini Pro chat loop to assign email to existing topic or create new topic after user confirmation.

## Dependencies

- F10-needs-classification-data
- F09-topics-backend

## Scope

- `ClassificationChatService.send(email_id, user_message)` — Pro with context: email full body, top similar topics, summaries/chunks only for others
- Initial assistant prompt: "Is this a new topic or [Topic X]?"
- Tools/actions: `assign_topic`, `create_topic`, `rename_topic`
- 0.70–0.84 band: allow user rename → update description embedding optional (re-embed topic)

## Acceptance Criteria

- [ ] User confirms existing topic → `topic_id` set, ⚠️ cleared
- [ ] User creates new topic → new row + assigned
- [ ] Chat history persisted per email

## Testing

### Automated

- [ ] `pytest tests/classification/test_chat.py` — mock Pro, assign_topic updates DB

### Manual

- [ ] Full conversation on fixture email resolves classification

## Out of Scope

- Streamlit chat UI (F10-frontend)
- Draft generation (F12)

## References

- [docs/decisions.md](../../../docs/decisions.md)
