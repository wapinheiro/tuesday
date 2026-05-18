# F07 — Triage (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Ignore list + triage |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Hybrid triage: YAML sender match → `ignore`; else Gemini Flash batch categorization into three buckets.

## Dependencies

- F07-triage-data
- F04-sync-ingest-backend
- F00-foundation-backend (Gemini client)

## Scope

- `IgnoreList.matches(sender) -> bool`
- `TriageService.categorize_batch(emails)` — single Flash call with structured JSON output
- Update `emails.category` per result
- Run automatically at end of sync (or explicit step after F04)

## Acceptance Criteria

- [ ] Known ignore sender → `ignore` without LLM call (verify mock: no API call)
- [ ] Batch of 20 emails categorized in one Flash request
- [ ] Malformed LLM JSON → fallback `informed` + log error
- [ ] 100% ignore accuracy on seed fixture set (success criterion)

## Testing

### Automated

- [ ] `pytest tests/triage/test_ignore_list.py` — pattern matching
- [ ] `pytest tests/triage/test_triage.py` — mock Gemini returns JSON mapping

### Manual

- [ ] Run triage on fixture batch; categories populated

## Out of Scope

- UI buckets (F07-frontend)
- Topic classification (F09)

## References

- [docs/decisions.md](../../../docs/decisions.md)
