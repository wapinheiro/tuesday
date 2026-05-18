# F01 — Core Database (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Core database |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Implement DB connection, migrations runner, and thin repositories for CRUD on core entities.

## Dependencies

- F01-database-data

## Scope

- `get_connection()` with WAL mode; path from config
- `migrate()` applies pending SQL migrations idempotently
- Repos: `EmailRepo`, `ThreadRepo`, `TopicRepo`, `SessionRepo` with typed dataclasses or dicts
- sqlite-vec extension loaded on connect

## Acceptance Criteria

- [ ] First run creates `data/tuesday.db` and applies migrations
- [ ] Re-run migration is no-op
- [ ] `EmailRepo.insert` + `get_by_id` round-trip works
- [ ] `is_embedded=False` default on insert

## Testing

### Manual

- [ ] Delete DB file; restart app; DB recreated

### Automated

- [ ] `pytest tests/db/` — migration, insert/select email, FK enforcement

## Out of Scope

- Streamlit UI (F01-frontend)
- Embedding writes (F09)

## References

- [docs/decisions.md](../../../docs/decisions.md)
