# F07 — Triage (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Ignore list + triage |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Left-panel triage dashboard with three bucket tables (Act, Get Informed, Safe to Ignore).

## Dependencies

- F07-triage-backend
- F00-frontend-shell

## Scope

- Wireframe layout per [project_overview.md](../../../docs/project_overview.md) §3.1
- Columns: Sender | Subject | Topic Link (placeholder until F09) | Reason (ignore only)
- Row click selects email for right panel (F11)
- Empty bucket state message

## Acceptance Criteria

- [ ] After sync+triage, emails appear in correct bucket
- [ ] Selecting row highlights and loads right panel stub
- [ ] Ignore bucket shows `ignore_reason` when present

## Testing

### Manual

- [ ] 3 categories in fixture data → three populated sections
- [ ] Click row → selection state updates

## Out of Scope

- Promote to Act (F13)
- Needs Classification badge (F10)

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md)
