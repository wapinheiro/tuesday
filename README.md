# Tuesday

**Tuesday** is a personal, desktop email secretary for managing a professional Gmail inbox during a focused weekly session—not as an always-on assistant.

It syncs unread mail on demand, triages into actionable buckets, tracks topics with semantic memory, drafts replies for review, and pushes **draft-only** replies back to Gmail. Processing stays local; Gmail mutations run through a BYU Workspace Apps Script bridge.

**Owner:** wagner@cs.byu.edu  
**Phase:** 1 (planning & Kanban specs—implementation in progress)

---

## What it does

| Capability | Description |
|------------|-------------|
| **On-demand sync** | Manual sync; dormant outside office hours (with overrides) |
| **Triage** | Act · Get Informed · Safe to Ignore |
| **Topics** | Vector embeddings group related mail over time |
| **Co-pilot** | Thread context, topic memory, Gemini drafts |
| **Push to Gmail** | Thread reply drafts only (never auto-send) |

---

## Repository layout

```
tuesday/
├── README.md                 # You are here
├── docs/
│   ├── decisions.md          # Protocol ledger (canonical behavior)
│   ├── project_overview.md   # Wireframes & data model sketch
│   ├── project_questions.txt # Q&A history
│   └── Tuesday_Email_Secretary_Specification.pdf
└── projects/
    ├── diary.md              # Permanent · To do · Done
    └── kanban/               # File-based Kanban (Markdown cards)
        ├── 01_ready/         # F00 foundation — start here
        ├── 00_backlog/       # F01–F13
        └── README.md         # Board workflow & WIP limits
```

---

## For developers

1. Read **[`docs/decisions.md`](docs/decisions.md)** — all Phase 1 behavior decisions.
2. Open **[`projects/kanban/README.md`](projects/kanban/README.md)** — how to move cards (`git mv`), WIP limit (**3** in `02_in_progress`).
3. Pick work from **`projects/kanban/01_ready/`** (currently **F00** foundation).
4. Track day-to-day tasks in **[`projects/diary.md`](projects/diary.md)**.

**Stack (Phase 1):** Python · Streamlit · SQLite + sqlite-vec · `uv` · Gemini 1.5 Flash/Pro · Apps Script (owner-provided `.gs`)

**Testing:** Manual checklists on UI cards; pytest on critical backend paths (ingestion buffer, vector matching, bridge client).

Implementation scaffolding (`pyproject.toml`, `src/`, `.env.example`) lands with **F00** cards—not in this repo yet.

---

## Key documents

| Document | Purpose |
|----------|---------|
| [`docs/decisions.md`](docs/decisions.md) | Protocol ledger |
| [`docs/project_overview.md`](docs/project_overview.md) | UI wireframes & overview |
| [`projects/diary.md`](projects/diary.md) | Running task log |
| [`projects/kanban/archive/PHASE-2-BACKLOG.md`](projects/kanban/archive/PHASE-2-BACKLOG.md) | Deferred features |

---

## Phase 1 exit criteria

- Sync **30+** emails in one session
- **100%** correct Safe to Ignore classification
- Act drafts need **<20%** editing before push

---

## License

Private project. All rights reserved unless otherwise noted by the owner.
