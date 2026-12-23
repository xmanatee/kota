# Workflow Ops Module

- No change to command names, flags, aliases, or output without updating docs.
- Retry eligibility comes from durable runtime state, not step-result status:
  successful steps may still have a retained integration failure. CLI and HTTP
  clients submit retry intent to the same admission owner.
- In `workflow logs --follow`, timestamped repair
  activity and the durable publication wait describe different states; a quiet
  stream alone does not establish a stall while publication is waiting.
- Do not add a second automation client namespace. Operator-facing labels may
  say automation or hook, but commands and clients still route through the
  workflow contract and workflow run store.
- `workflow resume` changes dispatch pause only. The explicit `--retry-agent`
  option clears a corrected quality/output pause; provider and authentication
  incidents remain parked until their recorded recovery horizon elapses.
  Resuming an operator pause cannot override the automatic quota admission hold.
- Material canary quality regressions use the agent-only quality-pause control.
  They persist in the selected scope's backoff authority and leave deterministic
  workflow dispatch available until an explicit agent retry. That retry clears
  only that scope's quality pause and preserves any provider reset horizon that
  is still active there.
- workflow exec is the eval-harness subprocess boundary. Its paired
  --agent-harness / --agent-model override may also carry --agent-effort and
  validated --agent-options JSON so
  model-matrix runs execute the requested runtime facts instead of merely
  labelling the result. Standalone execution is limited to positively
  identified eval-harness roots; canonical execution uses the scoped daemon
  workflow client and fails closed when daemon authority is unavailable.

## KotaClient Surface

Core owns canonical queued-run and wire-trigger assembly. Trigger event,
schema, payload, run id, and eligibility must have identical semantics on the
local and daemon paths. Client tests own request selection, response reshaping, and typed domain errors
through controlled transport ports. Route tests own proxy fallback, retrigger
handoff, and artifact/SSE projection; daemon-control and workflow runtime tests
own authorization, admission, durable pause, cancellation, and retained recovery.
CLI tests retain parsing and operator guidance; dry-run decision cases also check
their rendering. Trial isolation uses the real runtime, and simulation composes
existing preview owners without reproducing coordinator semantics.
