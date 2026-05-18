# F13 — Promote to Act (Data)

| Field | Value |
|-------|-------|
| **Feature** | Promote Get Informed → Act |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Document category transition rules and audit fields when promoting informed → act.

## Dependencies

- F07-triage-data

## Scope

- Allowed transition: `informed` → `act` only via explicit user action
- Optional `promoted_at` timestamp on email
- No Gmail mutation on promote (already archived on ingest)

## Acceptance Criteria

- [ ] State diagram in comment: informed + promote → act + triggers draft job

## Testing

### Manual

- [ ] SQL update category informed→act

## Out of Scope

- Undo demote (Phase 2)

## References

- [docs/decisions.md](../../../docs/decisions.md)
