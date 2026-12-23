# Issue Disposition Workflow

This workflow is the single AI decision path for durable autonomy issues.

- Keep the agent read-only. Source implementation belongs to builder.
- Route task and owner-question proposals through the shared generated-work
  transaction using the issue key as stable proposal identity.
- Missing or unsafe evidence content stays explicitly unavailable; references
  do not authorize canonical host reads.
- Do not replay AI review without a new decision-request transition.
- `doctor.fix` is the sole deterministic recovery action. Its allowlist and
  idempotent settled-state verification target only the cited stale daemon
  control record through the doctor repair owner; general maintenance is a
  separate operator action.
- Exhausted investigation retries publish the issue's durable `attention`
  disposition. A terminal run by itself is never an owner.
- Investigation backoff is a future-eligible durable improver run. Completion
  and one-shot workflow-runtime startup reconciliation admit that owner; idle
  polling does not own or re-drive issue investigation.
