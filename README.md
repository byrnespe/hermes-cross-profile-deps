# Cross-profile kanban deps (staging)

Staging package for a PR into `NousResearch/hermes-agent`.

## Apply onto upstream main

```bash
cd hermes-agent
git am path/to/0001-*.patch path/to/0002-*.patch
# or
git apply path/to/cross-profile-task-deps.patch
```

Source commits on local checkout (`/home/peter/.hermes/hermes-agent`):
- `2aa58af25` feat(kanban): cross-profile task dependency schema + REST API
- `2d840d6db` fix(kanban): no-op task_links deps migration when table missing

Files in this tree are the post-feature content of the six touched modules for reference/diff.
