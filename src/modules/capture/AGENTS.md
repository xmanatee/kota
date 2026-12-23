# Capture Module

- The selected store remains the write owner. `store-writer.ts` is the only cross-store persistence transform.
- Without a target, classification may select memory or knowledge; rough work
  requests, uncertain notes, and captures without a classifier go to inbox.
  Only an explicit task target creates a task.
- Every write receives a resolved scope context. Unknown scopes fail at the
  route/client boundary; default-provider fallbacks are not valid multi-scope
  behavior. Scope resolution is composed in
  `src/modules/store-scope-context.ts`.
- Do not restore a contributor registry. The four shipped targets are one
  closed product capability; adding a target updates the target union,
  classifier descriptions, and the exhaustive store transform.
- Do not write task or inbox files directly. Canonical writes dispatch through
  the repo-tasks mutation workflow.
- Test target selection and observable store outcomes at their owning layer.
  Channel and CLI tests cover parsing/rendering only; do not mirror every result
  arm or manufacture runtime evidence from mocked transports.
