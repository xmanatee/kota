# Memory-Semantic Module

- `SemanticIndexManager` owns index load, reconciliation, ranking, background
  update failure handling, persistence, and reindex lifecycle. This module
  retains only memory document/filter/result mapping.
- Does not change canonical `memory.json`.
