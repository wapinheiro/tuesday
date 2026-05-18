# F00 — Project Foundation (Frontend Shell)

| Field | Value |
|-------|-------|
| **Feature** | Project foundation |
| **Layer** | frontend |
| **Status** | 01_ready |

## Summary

"Hello Tuesday" Streamlit entry page verifying `.env` loads and (when available) database connectivity.

## Dependencies

- F00-foundation-backend
- F01-database-backend (soft — show "DB not initialized" until F01 done)

## Scope

- `app.py` or `src/tuesday/ui/app.py` — single-page shell
- Display: app name, config load status (green/red), env var names loaded (values **masked**)
- DB status: connected / not found / error message
- Placeholder nav comment for future Dev Debug tab (F01-frontend)

## Acceptance Criteria

- [ ] `uv run streamlit run app.py` launches without crash
- [ ] With valid `.env`, page shows configuration OK
- [ ] Secrets never rendered in full (show `****` last 4 chars only)
- [ ] If DB file missing, shows actionable message pointing to F01

## Testing

### Manual

- [ ] Launch with complete `.env` → green status
- [ ] Launch with missing `GOOGLE_API_KEY` → red status with variable name
- [ ] Launch before F01 → DB section shows not initialized (not a crash)

## Out of Scope

- Triage UI, sync button, charts
- Authentication UI

## References

- [docs/decisions.md](../../../docs/decisions.md)
