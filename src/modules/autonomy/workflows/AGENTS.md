# Workflows

## Definition Contract

- When canonical domain identity must remain unchanged from admission through
  publication, declare a pure `integration.postReconcile` invariant. The shared
  integration rail runs it after rebase under publication serialization.
- Retained changes in a run-owned sandbox are unfinished work, not a reason
  to skip the workflow. Canonical cleanliness and safe publication belong to
  the shared runtime; do not duplicate those gates inside domain steps.
- Shared cadence and watermark values use the runtime state API. Workflows read
  a revision and stage compare-and-set; they do not write canonical state files
  or publish dependent events before run success.

## Routing

Only `dispatcher` listens to `runtime.idle`. Other workflows trigger on typed
events describing domain state.
Batch and watch trigger positions are persisted. Preserve existing positions
when adding triggers, and verify queued work survives definition updates.

## Repair And Tests

- Repair checks validate without editing or staging. Use typed code checks for
  objective invariants and agent judgment for architecture or intent.
- Give each decision one owning test layer. Workflow tests cover semantic
  routing, predicates, resource binding, and outcomes; shared runtime tests own
  durable admission, capacity, sandbox, process/effect recovery, integration,
  and publication behavior.
- Agent and subprocess ports may be controlled, while task mutations and
  owner-question resolution use their production owners.
