# Scope Improver Workflow

- Read scoped guidance and the machine-owned resolved policy snapshot. Do not
  infer typed domains from directory names or use schedules, failures, or build
  volume as improvement evidence.
- Guidance content reads, including fingerprinting, use the shared anchored
  filesystem boundary. Links never authorize guidance reads.
- Resolve scope-improvement posture from authoritative scope policy into the
  module's runtime config. Observe posture converts task proposals into owner
  questions; only build posture permits dispatcher to admit builder work.
- Domain state records consumed and pending semantic fingerprints. It is an
  admission watermark for automatic inputs, not a workflow queue, run owner, or
  repository lock.
- Confirmation-required task-write policy resolves the effective posture to
  observe/ask. It may create an owner question, but neither the review nor its
  isolated writer may create a task file until live authority resolves to allow.
- Explicit reasons requiring judgment go to progress-reviewer in the consumption
  transaction. Returned systemic handoffs materialize here without another review.
- Task proposals delegate to the `scope-improvement-actions` writer workflow.
  The writer re-resolves enabled state, effective posture, and task-write
  authority from its own live step snapshot before changing the task queue.
- Scope-owned improvement config is a strict boundary. Malformed explicit
  fields park automation; they never inherit permissive defaults.
- Scope improvement is proposal-only for product source. Use normal task
  creation or owner questions; builder implements accepted source changes.
- The shared generated-work lifecycle owns task/question disposition; this
  workflow owns posture authorization and action projection.
