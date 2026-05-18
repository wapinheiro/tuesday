# F13 — Promote to Act (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Promote Get Informed → Act |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

On promote, set category to `act` and auto-trigger Pro draft generation in background.

## Dependencies

- F13-promote-act-data
- F12-draft-push-backend

## Scope

- `PromoteService.promote(email_id)` — update category, enqueue `DraftService.generate` async or threaded
- Return immediately; UI polls or listens for draft ready (simple: spinner until draft row exists)

## Acceptance Criteria

- [ ] Promote informed email → category act in DB
- [ ] Draft generation starts without second user click
- [ ] Draft available within reasonable time (target <30s for Pro call)

## Testing

### Automated

- [ ] `pytest tests/promote/test_promote.py` — category change + draft job invoked (mock)

### Manual

- [ ] Promote in UI → draft appears in panel

## Out of Scope

- Moving between other buckets via promote

## References

- [docs/decisions.md](../../../docs/decisions.md)
