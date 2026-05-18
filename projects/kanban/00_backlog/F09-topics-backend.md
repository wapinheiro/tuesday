# F09 — Topics & Embeddings (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Topic embeddings & matching |
| **Layer** | backend |
| **Status** | 00_backlog |

## Summary

Chunk emails, embed with `text-embedding-004`, match topics at ≥0.85 else flag Needs Classification.

## Dependencies

- F09-topics-data
- F04-sync-ingest-backend

## Scope

- `Chunker` — 500/50 split on body_text
- `EmbeddingService.embed(texts)` — Gemini embeddings API
- `TopicMatcher.find_topic(embedding)` — sqlite-vec cosine similarity
- ≥0.85 → assign `topic_id`, status `matched`
- <0.85 → `needs_classification`, no new topic auto-created
- On embed failure: `is_embedded=false`, email still saved (ingestion buffer)

## Acceptance Criteria

- [ ] New topic created only via F10 chat flow, not auto on low score
- [ ] Similar fixture emails map to same topic above threshold
- [ ] Embedding failure leaves `is_embedded=false` retriable

## Testing

### Automated

- [ ] `pytest tests/topics/test_chunker.py` — overlap, edge lengths
- [ ] `pytest tests/topics/test_matcher.py` — cosine ≥0.85 assigns; 0.84 does not (use fixed vectors)

### Manual

- [ ] Dev Debug shows topic_id and similarity score for selected email

## Out of Scope

- Chat classification UI (F10)
- Topic rename (F10)

## References

- [docs/decisions.md](../../../docs/decisions.md)
