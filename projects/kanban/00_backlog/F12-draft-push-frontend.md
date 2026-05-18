# F12 — Draft, Edit & Push (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Draft generation, edit & push |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

🤖 Assistant Draft textarea, **Edit Draft**, **Push to Gmail** buttons in right panel.

## Dependencies

- F12-draft-push-backend
- F11-context-panel-frontend

## Scope

- Load AI draft for selected Act email (spinner while generating)
- Editable `st.text_area` for final body
- **Push to Gmail** → confirm dialog → call push → success toast
- Disable push if no active session (optional guard)

## Acceptance Criteria

- [ ] Act email shows draft after generation completes
- [ ] User edits persist before push
- [ ] Successful push shows confirmation with timestamp
- [ ] Get Informed / Ignore buckets do not show push (no draft)

## Testing

### Manual

- [ ] Generate → edit one sentence → push (mock) → edit_history in Dev Debug
- [ ] Push failure shows error, draft retained in UI

## Out of Scope

- Rich text / HTML compose

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md)
