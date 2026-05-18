# F07 — Triage (Data)

| Field | Value |
|-------|-------|
| **Feature** | Ignore list + triage |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Define `config/always_ignore.yaml` schema and triage category enum values.

## Dependencies

- F01-database-data

## Scope

- YAML: list of `sender` patterns (exact or domain suffix `@github.com`)
- Seed file with placeholder entries; owner expands list
- `category`: `act` | `informed` | `ignore`
- Optional `ignore_reason` text column for Safe to Ignore display

## Acceptance Criteria

- [ ] `config/always_ignore.yaml` committed with README comment block
- [ ] Invalid YAML fails load with line number in error

## Testing

### Manual

- [ ] Load seed file in Python REPL

## Out of Scope

- Flash LLM prompts (F07-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
