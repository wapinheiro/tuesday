# F11 — Context Panel (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Context & co-pilot panel |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Right panel: metadata, thread context, topic long-term memory sections per wireframe.

## Dependencies

- F11-context-panel-backend
- F07-triage-frontend
- F08-thread-summary-frontend (merge thread block)

## Scope

- Sections: FROM, SUBJECT, TOPIC, 🧵 THREAD CONTEXT, 🧠 TOPIC LONG-TERM MEMORY
- Below: draft area placeholder until F12
- Hide draft section when in classification chat mode (F10)

## Acceptance Criteria

- [ ] Row selection updates all sections
- [ ] Topic memory shows count + started date + bullets
- [ ] Layout readable at 1280px width (macOS prototype)

## Testing

### Manual

- [ ] Click Act email → all sections render
- [ ] Click ⚠️ email → chat replaces context OR chat-only mode per F10

## Out of Scope

- Draft editor (F12)

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md)
