# Progress Review Helpers

- Keep `../progress-review.ts` as the public export surface.
- Canonical owner-decision evidence uses the scoped core repository. Evidence
  projections observe decisions and never authorize owner actions.
- Use the shared metadata enumerator to preserve historical normalization and
  fail closed on invalid runtime authority; keep direct metadata lookup strict.
- Action writer helpers belong in `action-writers.ts`; `actions.ts` should
  orchestrate applying reviewed actions without mixing in evidence collection.
