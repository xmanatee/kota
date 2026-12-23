# Tasks-Semantic Module

- Keeps the sidecar index under `<scopeRoot>/.kota/tasks-semantic/`, not in
  git-tracked `data/tasks/`.
- Indexable text per task is title, `## Problem`,
  `## Desired Outcome`, `## Constraints`, `## Source / Intent`, and
  `## Initiative`. `## Plan` and `## Acceptance Evidence` are excluded because
  they churn faster than intent.
- Task mutations remain with the repo-task domain; this provider only updates
  sidecars.
- CLI semantic search exits non-zero on embedding errors; pass `--keyword` for
  the default substring path.
