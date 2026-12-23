# Semantic Index Module

- The sidecar is explicitly rebuildable cache data: malformed or stale documents
  become cache misses. Canonical stores must not copy this
  recovery policy because their malformed data is operator-visible failure.
- `SemanticIndexManager` is the single production owner for lifecycle behavior.
  Store adapters own entry mapping (id, fingerprint, indexable text), canonical
  enumeration, persistence identity (storage directories), and mapping exceptions.
- Semantic providers never mutate the canonical store and never embed
  synchronously in the write path.
- Consumer modules provide a `SemanticStoreAdapter` and implement their owning
  store's public provider interface around the manager. This module registers no
  provider; it is only the shared capability pack.
