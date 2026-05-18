# Tuesday — Project Diary

Running log for instructions, queued work, and completed items.  
Kanban cards live in [`kanban/`](./kanban/README.md). Protocol: [`docs/decisions.md`](../docs/decisions.md).

---

## 1. Permanent

Instructions and settings that stay in effect unless explicitly changed.

- **Source of truth:** `docs/decisions.md` (behavior), `docs/project_overview.md` (wireframes)
- **Account:** `wagner@cs.byu.edu` only (Phase 1)
- **Stack:** Python + Streamlit + SQLite/sqlite-vec + `uv`; macOS prototype
- **AI:** Gemini 1.5 Flash (triage/summaries), Pro (drafts/chat); embeddings `text-embedding-004`
- **Gmail writes:** Apps Script only; draft-only push (`createDraftReplyAll`); owner supplies `.gs`
- **Kanban WIP limit:** max 3 cards in `02_in_progress`
- **Current sprint focus:** F00 foundation cards in `kanban/01_ready/`

---

## 2. To do

Tasks in sequence (top = next). Move to **Done** when complete.

1. [ ] F00-foundation-data — `.env.example` and config key documentation
2. [ ] F00-foundation-backend — `uv` project, `config.py`, package layout
3. [ ] F00-frontend-shell — Hello Tuesday Streamlit page (env + DB status)
4. [ ] F01-database-* — schema, repos, Dev Debug tab
5. [ ] F02–F03 — bridge contract, Python client, owner `.gs` integration
6. [ ] Owner: deploy Apps Script + add `PRIVACY.md` checklist

---

## 3. Done

Grouped by completion date (newest first).

### 2026-05-18

- [x] Project spec Q&A captured in `docs/project_questions.txt`
- [x] Protocol ledger created: `docs/decisions.md`
- [x] Kanban board created (42 cards, F00 in `01_ready`)
- [x] Reorganized repo: `projects/kanban/` + this `diary.md`
