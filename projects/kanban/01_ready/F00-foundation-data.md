# F00 — Project Foundation (Data)

| Field | Value |
|-------|-------|
| **Feature** | Project foundation |
| **Layer** | data |
| **Status** | 01_ready |

## Summary

Document environment variables, directory layout, and configuration keys required by all features.

## Dependencies

- _None_

## Scope

- `.env.example` with all keys from decisions (bridge, Gemini, office hours)
- `config/` or `src/tuesday/config.py` key list documented in README snippet
- Default paths: `data/tuesday.db`, `config/always_ignore.yaml` (placeholder)

## Acceptance Criteria

- [ ] `.env.example` committed; `.env` in `.gitignore`
- [ ] Every key in [decisions.md](../../../docs/decisions.md) has a name, type, and default documented
- [ ] `TIMEZONE=America/Denver`, `OFFICE_HOURS_START/END`, weekday policy noted in comments

## Testing

### Manual

- [ ] Copy `.env.example` → `.env`; app docs list required vs optional keys
- [ ] Missing required key produces clear error message at startup (verified in F00-backend)

## Out of Scope

- Real API keys or BYU bridge URL values
- Database migrations (F01)

## References

- [docs/decisions.md](../../../docs/decisions.md)
