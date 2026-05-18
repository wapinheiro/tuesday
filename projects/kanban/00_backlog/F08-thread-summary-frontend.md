# F08 — Thread Context & Summary (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Thread context & summarization |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Dev Debug: list threads with summary preview; minimal right-panel **Thread Context** block (bullets).

## Dependencies

- F08-thread-summary-backend
- F07-triage-frontend

## Scope

- Dev Debug table: thread_id | subject snippet | summary first 120 chars
- Right panel section: 🧵 THREAD CONTEXT with bullet list parsed from summary (or raw lines)

## Acceptance Criteria

- [ ] Select email → thread summary visible in right panel
- [ ] Missing summary → "Summary pending"

## Testing

### Manual

- [ ] Email with summary → bullets render
- [ ] Email without → pending message

## Out of Scope

- Full topic memory block (F11)

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md)
