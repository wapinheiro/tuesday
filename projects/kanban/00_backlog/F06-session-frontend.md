# F06 — Session & Report (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Session management & productivity report |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

**End Session** button showing productivity summary modal or banner.

## Dependencies

- F06-session-backend

## Scope

- Button in header: **End Session**
- On click: call `SessionService.end()`, display:
  - "Today you processed **N** emails in **M** minutes. **D** drafts pushed."
- Clear or freeze triage view after end (policy: allow read-only or reset — document choice in PR)

## Acceptance Criteria

- [ ] End session with 0 emails → friendly zero state
- [ ] Summary numbers match DB counts
- [ ] Cannot end when no active session → info toast

## Testing

### Manual

- [ ] Sync 5 mock emails → End Session → shows 5 processed
- [ ] Push 1 draft → report shows 1 drafts pushed

## Out of Scope

- Charts, export CSV

## References

- [docs/decisions.md](../../../docs/decisions.md)
