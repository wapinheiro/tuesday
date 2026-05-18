# F13 — Promote to Act (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Promote Get Informed → Act |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

**Promote to Act** button on Get Informed rows with loading state while Pro draft generates.

## Dependencies

- F13-promote-act-backend
- F07-triage-frontend
- F12-draft-push-frontend

## Scope

- Button visible only in Get Informed bucket (or row action menu)
- On click: promote → show spinner in right panel → show draft when ready
- Email moves to Act bucket in UI after promote

## Acceptance Criteria

- [ ] Promote moves row from Informed to Act list without page reload (or on rerun)
- [ ] Spinner shown while draft generating
- [ ] Draft appears without separate "Generate" click

## Testing

### Manual

- [ ] Promote fixture informed email → appears under Act with draft
- [ ] Cancel app mid-generation → relaunch → draft resume or regenerate documented

## Out of Scope

- Bulk promote

## References

- [docs/decisions.md](../../../docs/decisions.md)
