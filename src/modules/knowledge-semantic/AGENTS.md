# Knowledge-Semantic Module

- `SemanticIndexManager` owns index load, reconciliation, ranking, background
  update failure handling, persistence, and reindex lifecycle. This module
  retains only knowledge document/filter/result mapping.
- Does not change canonical markdown-plus-frontmatter entries.
