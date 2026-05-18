# F05 — Office Hours Guards (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Office hours guards |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

`can_sync(now, overrides)` enforcing Mon–Fri 08:00–17:00 America/Denver with override flags.

## Dependencies

- F05-office-hours-data
- F00-foundation-backend

## Scope

- Use `zoneinfo.ZoneInfo("America/Denver")`
- Return `(allowed: bool, reason: str)`
- Weekend requires `weekend_override=True`
- Outside hours requires `after_hours_override=True`

## Acceptance Criteria

- [ ] Tuesday 10am → allowed
- [ ] Saturday noon without override → blocked
- [ ] Friday 6pm without override → blocked
- [ ] Saturday with weekend override → allowed

## Testing

### Automated

- [ ] `pytest tests/test_office_hours.py` — matrix of datetimes + overrides

### Manual

- [ ] Change system clock or inject `now` param in dev

## Out of Scope

- Streamlit checkboxes (F05-frontend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
