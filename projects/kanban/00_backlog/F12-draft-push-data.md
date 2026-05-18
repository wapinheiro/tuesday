# F12 — Draft, Edit & Push (Data)

| Field | Value |
|-------|-------|
| **Feature** | Draft generation, edit & push |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Schema for AI drafts, user edits, and edit history for future fine-tuning.

## Dependencies

- F01-database-data
- F06-session-data

## Scope

- `drafts`: `id`, `email_id`, `ai_body`, `final_body`, `pushed_at`, `status` (draft|pushed)
- `edit_history`: `draft_id`, `ai_body`, `final_body`, `diff_stats` optional JSON
- Link `drafts_pushed` increment to session on push

## Acceptance Criteria

- [ ] One active draft per email (unique constraint or latest wins policy documented)

## Testing

### Manual

- [ ] Insert draft + edit_history rows

## Out of Scope

- Few-shot learning from edits (Phase 2)

## References

- [docs/decisions.md](../../../docs/decisions.md)
