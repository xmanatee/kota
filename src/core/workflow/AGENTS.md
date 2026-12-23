# Workflow Runtime

## Run Ownership

- Canonical ignored files are operator-owned too; publication must not overwrite
  them when a writer introduces a tracked path at the same location.
- Project policy owns package managers, readiness checks, frozen inputs,
  relocatable outputs and setup egress. Dependency recovery is a
  Node-builtin-only startup boundary shared with live recovery. CLI entrypoints
  run it before loading packages.
- Workflow owners supply repair continuation's domain contract and judgment.
  Failed continuation judgments propagate through runtime incident/recovery
  handling; only a completed judgment can request an owner decision.
  One judgment covers a boundary until unresolved attempts grow geometrically,
  failures strictly expand, or diff scope materially expands; volatile churn
  alone never creates a reviewer cadence. Blocked, deferred or stale work does
  not become a hard completion dependency. SQLite does not interpret tasks.
- Nested critic, semantic-gate, and continuation judges are filesystem
  read-only; they inspect unpublished work without becoming mutation owners.
  The step context grants bounded files containing only verified selected
  projections, never a directory containing unselected evidence. Explicit
  current-run file selections must have readable projections before launching a
  reviewer; failed delivery is not a substantive verdict. Originals keep exact
  hashes; redacted or unavailable projections never stand in for original bytes.
- Repository publication rejects new or changed run packets; artifacts belong
  under the runtime-provided agent and artifact directories. Historical copies
  may be retired only after their retained replacement has been verified.
- Decomposition terminally classifies the writer through its failed-run
  consumer. The domain module reviews and changes work; core never creates
  child tasks from free-form text.
- Suspended runs retain exclusive resources. Reconciliation and resumption
  enter through their recovery owner; ordinary mutators cannot revise their
  contract. Publication journals resume integration recovery instead of
  restarting business execution.
- Discovery-based resource resolvers select work at admission and reuse that
  admitted snapshot on restoration. Queue changes, including the writer's own
  publication, cannot strand publication or cleanup recovery.
- A persisted sandbox that disappears keeps its ownership until Git-backed
  cleanup reconciliation or the runtime publication journal establishes its
  disposition. Missing files and empty historical diffs are not cleanup evidence.
- `ctx.runEvidence` provides immutable, scope-filtered observations. Investigators
  receive redacted exports and unavailable diagnostics; database handles and
  host control authority stay in runtime.
- Daemon startup may repair malformed authority-critical or recovered metadata
  only when durable run, `workflow.json`, and `trigger.json` agree. Preserve the
  malformed source; disagreement fails closed. Standalone and inspection paths
  stay read-only.
- Native writer authorization rechecks run, attempt, daemon epoch, and workspace
  per mutation. Sandboxed commands receive fresh boolean responses, never raw
  databases. Request/reply files are transient invocation transport, not durable
  state or reusable approvals.

@step-contract.md
