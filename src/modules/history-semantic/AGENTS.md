# History-Semantic Module

- `SemanticIndexManager` owns index load, reconciliation, ranking, background
  update failure handling, persistence, and reindex lifecycle. This module
  retains only conversation document/filter/result mapping.
- Does not change canonical `index.json` or per-conversation `<id>.json` files.
