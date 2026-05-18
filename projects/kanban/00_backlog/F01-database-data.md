# F01 — Core Database (Data)

| Field | Value |
|-------|-------|
| **Feature** | Core database |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Define SQLite schema for emails, threads, topics, sessions, chunks, drafts, and edit history including `is_embedded`.

## Dependencies

- F00-foundation-backend

## Scope

- Tables: `emails`, `threads`, `topics`, `email_chunks`, `sessions`, `drafts`, `edit_history`
- Enums/columns: `category` (act|informed|ignore), `classification_status` (ok|needs_classification), `is_embedded` BOOLEAN
- `topics.embedding` via sqlite-vec virtual table or BLOB column per sqlite-vec pattern
- Migration version table `schema_migrations`
- ER diagram or table list in card appendix comment

## Acceptance Criteria

- [ ] Schema SQL file(s) under `src/tuesday/db/schema/`
- [ ] FK relationships: email → thread, email → topic (nullable)
- [ ] Indexes on `thread_id`, `topic_id`, `session_id`, `category`
- [ ] Documented in README how to apply migrations

## Testing

### Manual

- [ ] Apply schema to fresh DB; `.tables` shows all tables
- [ ] Insert sample row per table without FK violations

## Out of Scope

- Repository/query code (F01-backend)
- Vector similarity queries (F09)

## References

- [docs/decisions.md](../../../docs/decisions.md)
- [docs/project_overview.md](../../../docs/project_overview.md) §4
