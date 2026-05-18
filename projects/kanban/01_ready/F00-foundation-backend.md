# F00 — Project Foundation (Backend)

| Field | Value |
|-------|-------|
| **Feature** | Project foundation |
| **Layer** | backend |
| **Status** | 01_ready |

## Summary

Bootstrap the Python project with `uv`, package layout, and configuration loader reading `.env`.

## Dependencies

- F00-foundation-data

## Scope

- `pyproject.toml` / `uv` lock; Python 3.11+
- Package `src/tuesday/` with `__init__.py`, `config.py`
- `load_config()` validates required env vars; exposes model IDs (`gemini-1.5-flash`, `gemini-1.5-pro`)
- `README.md` dev setup: `uv sync`, `uv run streamlit run ...`
- `.gitignore` for `.env`, `data/`, `__pycache__`, `.venv`

## Acceptance Criteria

- [ ] `uv sync` installs dependencies on clean macOS clone
- [ ] `load_config()` fails fast with human-readable message if bridge URL or API key missing
- [ ] Model IDs configurable via env or constants in `config.py` (single place to bump versions)

## Testing

### Manual

- [ ] Fresh clone → `uv sync` → run config loader with sample `.env` succeeds
- [ ] Omit `GOOGLE_API_KEY` → startup error names the variable

### Automated

- [ ] `pytest tests/test_config.py` — required keys, defaults, timezone string

## Out of Scope

- Streamlit pages beyond shell (F00-frontend-shell)
- Database connection (F01)

## References

- [docs/decisions.md](../../../docs/decisions.md)
