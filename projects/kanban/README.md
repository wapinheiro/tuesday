# Tuesday — Kanban Board (File-Based)

Cards are Markdown specs that move between folders as work progresses. Use `git mv` to preserve history.

## Folders

| Folder | Purpose |
|--------|---------|
| `00_backlog` | Specified, not started or blocked |
| `01_ready` | Dependencies met; safe to pick up |
| `02_in_progress` | Active development (**WIP limit: 3**) |
| `03_in_review` | PR open / peer review |
| `04_ready_for_test` | Build available for QA |
| `05_testing` | Tester executing card test plan |
| `06_done` | Acceptance criteria met |
| `archive/` | Deferred / Phase 2 (not active cards) |

## Move a card

```bash
git mv projects/kanban/01_ready/F00-foundation-backend.md projects/kanban/02_in_progress/
```

## Naming

`{ID}-{feature-slug}-{layer}.md`

- **Layers:** `data` | `backend` | `frontend`
- **IDs:** `F00` … `F13` (see card headers)

## WIP limit

**Maximum 3 cards in `02_in_progress` at once.** Finish or move back before starting a fourth. Prevents half-done features across the stack.

## Card format

Use `_templates/card-template.md`. Cards link to **[docs/decisions.md](../../docs/decisions.md)** as the protocol ledger.

## Build order (suggested)

```text
F00 → F01 → F02 → F03 → F04 → F05
F04 → F06, F07 → F08 → F09 → F10
F07,F08,F09,F11 → F12, F13
```

## Testing policy

- **Backend (critical paths):** manual checklist + pytest (ingestion buffer, vector matching, bridge client parsing).
- **Frontend:** manual checklist sufficient for v1.
- **Data cards:** verify via minimal Streamlit Dev Debug slice where noted.

## Apps Script

**F03:** Owner supplies production `.gs`. Dev team implements Python contract client and integration (cards F02–F03).
