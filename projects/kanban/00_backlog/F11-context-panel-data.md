# F11 — Context Panel (Data)

| Field | Value |
|-------|-------|
| **Feature** | Context & co-pilot panel |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Define DTO for assembled context payload (metadata, thread, topic memory, active body).

## Dependencies

- F08-thread-summary-data
- F09-topics-data

## Scope

- `EmailContextDTO` fields documented in `docs/context-dto.md` or inline in module docstring
- Topic memory: `started_at`, `email_count`, `recent_bullets[]` from linked emails

## Acceptance Criteria

- [ ] JSON schema or dataclass for panel binding
- [ ] Policy: full `body_text` for active email only

## Testing

### Manual

- [ ] Serialize sample DTO to JSON for fixture

## Out of Scope

- Assembly logic (F11-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
