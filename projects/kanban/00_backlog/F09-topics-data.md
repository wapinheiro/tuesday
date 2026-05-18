# F09 — Topics & Embeddings (Data)

| Field | Value |
|-------|-------|
| **Feature** | Topic embeddings & matching |
| **Layer** | data |
| **Status** | 00_backlog |

## Summary

Schema for email chunks, topic vectors, and classification status thresholds.

## Dependencies

- F01-database-data

## Scope

- `email_chunks`: `id`, `email_id`, `chunk_index`, `text`, `embedding` (vec)
- `topics`: add `centroid_embedding` or store representative embedding
- `emails.classification_status`: `matched` | `needs_classification`
- Constants: `TOPIC_MATCH_THRESHOLD=0.85`, `SUGGEST_THRESHOLD=0.70` (for rename band messaging)

## Acceptance Criteria

- [ ] Chunk size policy documented: 500 chars, 50 overlap
- [ ] `is_embedded` flipped true when all chunks embedded

## Testing

### Manual

- [ ] sqlite-vec extension loads; dummy vector insert/query

## Out of Scope

- Embedding API calls (F09-backend)

## References

- [docs/decisions.md](../../../docs/decisions.md)
