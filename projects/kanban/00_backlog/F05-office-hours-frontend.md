# F05 — Office Hours Guards (Frontend)

| Field | Value |
|-------|-------|
| **Feature** | Office hours guards |
| **Layer** | frontend |
| **Status** | 00_backlog |

## Summary

Warn when sync blocked; checkboxes for After-hours override and Weekend override.

## Dependencies

- F05-office-hours-backend
- F04-sync-ingest-frontend

## Scope

- On sync attempt when blocked: `st.warning` + explanation
- Checkboxes persist for session (Streamlit session_state)
- Sync button enabled only when allowed OR override checked

## Acceptance Criteria

- [ ] Outside hours without override → sync does not start
- [ ] Check override → sync proceeds
- [ ] Weekend shows distinct message mentioning Weekend Override

## Testing

### Manual

- [ ] Mock `can_sync` false → warning visible
- [ ] Enable override → sync runs

## Out of Scope

- Persisting overrides across app restarts

## References

- [docs/decisions.md](../../../docs/decisions.md)
