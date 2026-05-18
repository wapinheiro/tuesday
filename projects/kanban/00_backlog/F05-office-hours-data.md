# F05 — Office Hours Guards (Data)

| Field | Value |
|-------|-------|
| **Feature** | Office hours guards |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Document configuration for office hours, timezone, and override flags (no new tables required).

## Dependencies

- F00-foundation-data

## Scope

- Env keys: `OFFICE_HOURS_START`, `OFFICE_HOURS_END`, `TIMEZONE=America/Denver`
- Weekdays Mon–Fri hardcoded or `OFFICE_DAYS=mon,tue,wed,thu,fri`
- Session state keys: `after_hours_override`, `weekend_override` (UI-only, not persisted v1)

## Acceptance Criteria

- [ ] Documented in `docs/decisions.md` cross-ref and `.env.example`
- [ ] Examples: Friday 6pm blocked; Saturday blocked without weekend override

## Testing

### Manual

- [ ] Table of datetime → allowed/blocked in dev notes

## Out of Scope

- UI (F05-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
