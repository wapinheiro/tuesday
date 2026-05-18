# F10 — Needs Classification (Data)

| Field | Value |
|-------|-------|
| **Feature** | Needs classification (chat) |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Define chat message storage and topic assignment audit fields.

## Dependencies

- F09-topics-data

## Scope

- `classification_chats`: `id`, `email_id`, `role` (user|assistant), `content`, `created_at`
- On resolve: update `emails.topic_id`, `classification_status=matched`
- On new topic: insert `topics` with LLM-generated name + description

## Acceptance Criteria

- [ ] Schema supports multi-turn chat per email
- [ ] Topic rename updates `topic_name` and `topic_description` (0.70–0.84 band policy)

## Testing

### Manual

- [ ] Insert 4-turn chat; query by email_id

## Out of Scope

- Pro API (F10-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
