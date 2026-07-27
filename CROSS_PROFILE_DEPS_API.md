# Cross-Profile Dependencies — Backend API

**Task:** `t_4bb419fe`  
**Implements:** schema + gate + REST from `t_a330810d`  
**Code:** `/home/peter/.hermes/hermes-agent` (local checkout; upstream path)

## Bottom line

- Extended `task_links` in place (no parallel table).
- Hard edges (`strength='hard'`, kinds `blocks|sequence`) gate ready/claim.
- Soft edges (`related|informs` or `strength=soft`) are stored/graph-only.
- Cross-profile is first-class: either endpoint may have any assignee.
- Migration is idempotent via `init_db`/`connect` → `_migrate_task_links_deps`.

## REST (dashboard plugin prefix `/api/plugins/kanban`)

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/dependencies` or `/deps` | Create edge (`parent_id`/`child_id` **or** `depends_on_job_id`/`job_id`) |
| GET | `/dependencies` or `/deps` | Graph, or full task payload when `task_id=` |
| GET | `/dependencies/graph` or `/deps/graph` | nodes+edges (`cross_profile=1` default) |
| GET | `/tasks/{id}/dependencies` or `/deps` | parents / children / blocked-by projection |
| POST | `/dependencies/validate` or `/deps/validate` | dry-run: existence, self-link, cycle, kind |
| POST | `/links` | legacy create; now accepts `kind`, `strength`, `note`, `created_by` |
| DELETE | `/links?parent_id=&child_id=` | unlink (unchanged) |

### Create body examples

```json
{"parent_id":"t_aaa","child_id":"t_bbb","kind":"blocks","note":"ship then harden"}
```

```json
{"job_id":"t_bbb","depends_on_job_id":"t_aaa","dependency_type":"blocks"}
```

`dependency_type=blocked-by` is **orientation only** — still stores one `parent→child` row.

### Task GET shape

```json
{
  "task_id": "t_bbb",
  "parents": [/* v_task_deps rows */],
  "children": [/* ... */],
  "blocked_by": [{
    "job_id": "t_bbb",
    "depends_on_job_id": "t_aaa",
    "dependency_type": "blocked-by",
    "is_cross_profile": 1
  }],
  "cross_profile_parent_count": 1,
  "cross_profile_child_count": 0
}
```

## Python / dispatcher surface

- `kanban_db.link_tasks(..., kind=, strength=, created_by=, note=)`
- `kanban_db.list_task_deps(conn, task_id)`
- `kanban_db.dependency_graph(conn, cross_profile=, task_id=)`
- `kanban_db.has_undone_hard_parents(conn, task_id)`
- Gate filter in `recompute_ready`, `claim_task`, `promote_task`, `unblock_task`, dashboard ready drag.
- CLI: `hermes kanban link PARENT CHILD [--kind ...] [--strength ...] [--note ...] [--created-by ...]`
- Tool: `kanban_link` accepts same optional kwargs.

## Migration

Columns on `task_links`: `kind`, `strength`, `created_at`, `created_by`, `note`, `parent_assignee`, `child_assignee`.  
Views: `v_task_deps`, `task_dependencies`.  
Runs automatically on next `connect()` to a board DB (prod included).

## Tests

```
tests/hermes_cli/test_kanban_db.py::test_task_links_migration_columns_and_views
tests/hermes_cli/test_kanban_db.py::test_link_tasks_stores_metadata_and_cross_profile_flag
tests/hermes_cli/test_kanban_db.py::test_soft_link_does_not_demote_or_gate_ready
tests/hermes_cli/test_kanban_db.py::test_hard_link_still_gates_claim_and_recompute
tests/hermes_cli/test_kanban_db.py::test_dependency_graph_cross_profile_filter
tests/hermes_cli/test_kanban_db.py::test_assign_task_refreshes_link_snapshots
tests/hermes_cli/test_kanban_db.py::test_legacy_db_migrates_task_links
tests/plugins/test_kanban_dashboard_plugin.py::test_dependencies_create_get_validate
tests/plugins/test_kanban_dashboard_plugin.py::test_link_soft_kind_via_api
tests/plugins/test_kanban_dashboard_plugin.py::test_deps_validate_cycle
```

All above + existing link cascade tests: **passed**.

## Files touched

- `hermes_cli/kanban_db.py`
- `plugins/kanban/dashboard/plugin_api.py`
- `tools/kanban_tools.py`
- `hermes_cli/kanban.py`
- `tests/hermes_cli/test_kanban_db.py`
- `tests/plugins/test_kanban_dashboard_plugin.py`

## Downstream

- UI task `t_41e29137` — consume `/deps/graph` + task deps payload.
- Epic `t_e98d1a21` — synthesis once UI lands.

## Review

Code lives in local hermes-agent checkout. Prefer branch/PR against Nous upstream rather than patching `/usr/local/lib/hermes-agent` only.
