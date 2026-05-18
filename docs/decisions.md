# Tuesday — Protocol Ledger (Phase 1)

**Status:** Canonical decisions for implementation.  
**Supersedes:** Ad-hoc Q&A when conflicts arise.  
**Also see:** [project_overview.md](./project_overview.md) (wireframes & data model sketch).

---

## Product

| Topic | Decision |
|-------|----------|
| MVP scope | Sync + triage + topic clustering + drafts + push (draft-only) |
| Source of truth | `project_overview.md` for UX/model sketch; **this file** for behavior |
| Account | Single inbox: `wagner@cs.byu.edu` |
| Phase 1 done | 30+ email sync; 100% Safe to Ignore correct; Act drafts need <20% editing |
| Phase 2 | Calendar, attachments, multi-language, mobile — see `projects/kanban/archive/PHASE-2-BACKLOG.md` |

---

## Gmail & Apps Script Bridge

| Topic | Decision |
|-------|----------|
| Fetch | Unread only; max **50** per GET; exclude `-category:promotions -category:social` in Apps Script search |
| Thread context | Last **5–10** messages per unread thread |
| Gmail writes | **Apps Script only** (BYU security boundary). Owner provides production `.gs` |
| Python → bridge | Shared secret in header/body; `.env`: `TUESDAY_BRIDGE_URL`, `TUESDAY_BRIDGE_SECRET` |
| API shape | **GET** unread batch; **POST** per-action commands |
| On ingest (per message, after SQLite save) | `archive_and_label` + **mark read** + label `Tuesday/Processed` |
| Push to Gmail | **Draft only** — `createDraftReplyAll()` (thread reply draft, not Sent) |
| Get Informed | Archive + label + read on ingest; no draft; user may **Promote to Act** in UI |

---

## AI (Gemini)

| Topic | Decision |
|-------|----------|
| Triage + summaries | `gemini-1.5-flash` (configurable in `config.py`) |
| Drafts + chat | `gemini-1.5-pro` |
| Embeddings | `text-embedding-004` |
| API key | Personal Google AI Studio; Pay-as-you-go; **Data Improvement OFF** (see `PRIVACY.md` — owner-authored) |
| Ignore list | YAML in repo (owner seeds); LLM for remainder |
| Context window | Full body = active email; summaries/chunks for history |
| Edit history | Store AI vs final draft locally; **no** few-shot injection in Phase 1 |

---

## Topics & Vectors

| Topic | Decision |
|-------|----------|
| Chunking | 500 chars, 50 overlap |
| Auto-link | Cosine similarity **≥ 0.85** → existing topic |
| Needs Classification | **< 0.85** — no auto-create; ⚠️ badge + right-panel chat |
| 0.70–0.84 band | User may rename topic → update `topic_description` |
| One email | Exactly one `topic_id` |
| `is_embedded` flag | Persist email even if embedding fails; retry later |

---

## Session & Office Hours

| Topic | Decision |
|-------|----------|
| Session start | On **Sync** |
| Session end | **End Session** button → productivity report |
| Office hours | Mon–Fri, 08:00–17:00, `America/Denver` |
| Outside hours | Warn + explicit override |
| Weekends | **Weekend Override** checkbox required |

---

## Stack & Deployment

| Topic | Decision |
|-------|----------|
| UI | Streamlit (macOS prototype) |
| Package manager | `uv` |
| DB | SQLite + sqlite-vec |
| Secrets | `.env` (gitignored) |

---

## UX Summary

| Area | Behavior |
|------|----------|
| Left panel | Act / Get Informed / Safe to Ignore buckets |
| Right panel | Context + draft; or **chat** for Needs Classification |
| Promote to Act | Auto-trigger Pro draft in background |
| Push | Sends draft to Gmail via bridge POST |
