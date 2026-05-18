# F09 — Topics & Embeddings (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Topic embeddings & matching |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Display **Topic Link** column in triage tables; Dev Debug shows similarity score.

## Dependencies

- F09-topics-backend
- F07-triage-frontend

## Scope

- Topic column: topic name or "—" if none
- Needs Classification: show ⚠️ prefix (full chat in F10)
- Dev Debug expander: top 3 topic candidates + scores

## Acceptance Criteria

- [ ] Matched email shows topic name in left table
- [ ] needs_classification shows ⚠️ in Topic column
- [ ] Dev Debug scores match backend logs for same email

## Testing

### Manual

- [ ] Matched fixture → name visible
- [ ] Unmatched fixture → ⚠️ visible

## Out of Scope

- Topic rename dialog (F10)

## References

- [docs/decisions.md](../../../docs/decisions.md)
