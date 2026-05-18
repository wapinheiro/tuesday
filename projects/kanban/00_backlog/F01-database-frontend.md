# F01 — Core Database (Frontend / Dev Debug)

| Field | Value |
|-------|-------|
| **Feature** | Core database |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Streamlit **Dev Debug** tab showing table row counts and last 5 emails inserted.

## Dependencies

- F01-database-backend
- F00-frontend-shell

## Scope

- Tab or expander: "Dev Debug"
- Show counts per table; list recent emails (id, sender, subject, category, is_embedded)
- Button: "Run migration" (dev only) or display current schema version

## Acceptance Criteria

- [ ] Dev Debug visible when `DEBUG=true` in env or always in v1 prototype
- [ ] Counts update after manual insert or test fixture load
- [ ] No raw body_text dump by default (truncate 100 chars)

## Testing

### Manual

- [ ] Insert test email via pytest fixture or script; Dev Debug shows count + row
- [ ] Empty DB shows zeros, not error

## Out of Scope

- Production admin features
- Editing rows from UI

## References

- [docs/decisions.md](../../../docs/decisions.md)
