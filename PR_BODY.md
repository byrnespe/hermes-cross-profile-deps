## Summary

Implements lead-approved cross-profile kanban job dependencies (`t_a330810d` / `t_4bb419fe`).

- Extends existing `task_links` (no parallel deps table): `kind`, `strength`, `created_at`, `created_by`, `note`, assignee snapshots
- Hard edges gate ready/claim/promote/unblock; soft edges are graph-only
- Cross-profile first-class (either endpoint may have any assignee)
- REST under `/api/plugins/kanban`: `POST/GET /dependencies` (+ `/deps`), `/dependencies/graph`, `/tasks/{id}/dependencies`, `POST /dependencies/validate`
- CLI + `kanban_link` tool kwargs
- Idempotent migration on `connect()`; no-ops if `task_links` missing

## Test plan

- [x] `pytest tests/hermes_cli/test_kanban_db.py tests/plugins/test_kanban_dashboard_plugin.py` — 354 passed
- [x] Prod `~/.hermes/kanban.db` dry-migrated (178 links, 134 cross-profile)
- [ ] CI green on PR
- [ ] Dashboard process restart picks up routes

Closes kanban task `t_4bb419fe`.
