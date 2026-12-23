# Harness Parity Module

- The runner reuses `runAgentHarness` — the same entry point the main `kota
  run` path calls. No parallel benchmarking framework lives here.
- Every harness runs against a fresh `tmpdir` copy of the scenario's
  `initial/` tree. The scenario source is never mutated. With no explicit scope,
  harness session state belongs under the stage artifact directory so runtime
  bookkeeping does not become candidate changes.

## Model Matrices

- Native container login uses an adapter-declared credential file locator: the
  executor snapshots only that file outside the candidate tree and mounts the
  snapshot read-only. Host homes, configuration and session stores do not cross
  this boundary. File readability does not establish authentication or
  entitlement.
- Proxy readiness, positive inference, and denied unintended access still need
  live proof; network labels and launch arguments alone do not establish those
  outcomes.
- Unknown pricing and tiered aggregate usage remain unavailable rather than
  becoming zero-cost evidence.
- Shadow evidence artifacts never authorize promotion; eval-harness owns
  regression and consistency gates.

## Scenario Portfolio

Keep the smallest representative set that distinguishes materially different
harness capabilities: tool-loop editing, recovery from feedback, workspace
navigation, rendered output, staged maintenance, and read-only investigation.
Before adding a scenario, name the distinct failure it catches and check
whether an existing scenario can carry that example. Merge or remove scenarios
whose outcomes overlap; scenario identity and fixture count are not contracts.
Decode the shipped portfolio once for readiness and exercise runner behavior
with representative scenarios. Keep custom verifier checks for evidence, scope
and invalid-result rejection; manually solving every shipped project does not
establish live harness parity.

## Capability Gap Handling

A text-only adapter (e.g. `thin`) cannot apply file edits, so a coding-task
scenario will record a verification failure with an empty diff rather than a
successful fix. That is not a bug in the harness or the scenario — it is the
capability boundary the task exists to measure.

- When the boundary is inherent (text-only adapter on a coding task), the
  artifact is the evidence and the gap is recorded in `trace-summary.md`.
- When the gap is a KOTA bug against a capable adapter, convert it to a
  follow-up task rather than suppressing the artifact.

## What Does Not Belong Here

- Scoring, regression gates, and standalone aggregated pass@k/pass^k metrics
  are eval-harness concerns; harness-parity may record model-matrix parity
  evidence, but it is not a rollout gate.
- Provider credentials, model discovery, or adapter registration. Harnesses
  register themselves through their own modules; this module resolves them
  by name.
- Live execution without an operator authorization step. The autonomous
  builder may capture artifacts when the owner has authorized live validation,
  using the runtime's permitted execution boundary. Authorization does not
  grant candidate code host credentials or broader filesystem/network access.

@running-routes.md
