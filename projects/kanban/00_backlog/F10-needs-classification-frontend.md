# F10 — Needs Classification (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Needs classification (chat) |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

⚠️ badge in Topic column; right panel switches to Assistant Chat (no draft) per wireframe §3.2.

## Dependencies

- F10-needs-classification-backend
- F09-topics-frontend

## Scope

- Click ⚠️ row → right panel = `st.chat_message` UI
- User input → backend chat → assistant reply
- On resolve → refresh row to show topic name, panel can switch to context view (F11)

## Acceptance Criteria

- [ ] needs_classification email shows chat, not draft editor
- [ ] Resolved email no longer shows ⚠️
- [ ] Matches wireframe tone (clarifying question first)

## Testing

### Manual

- [ ] Select ⚠️ email → chat visible
- [ ] Complete classification → badge removed after refresh

## Out of Scope

- Voice input, file upload

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md) §3.2
