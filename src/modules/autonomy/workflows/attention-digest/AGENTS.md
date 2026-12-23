# Attention Digest Workflow

- Inspect monitored completions for changed attention, never use run-count cadence.

## On-Demand Seam

`renderOnDemandAttention` in `step.ts` runs the same detector + renderer the
automated path uses. Operator-facing pull surfaces such as Telegram, Slack, CLI,
daemon HTTP, embedded web, macOS, and mobile should consume this seam directly
and pass canonical workflow-run authority rather than deriving it from the
run-artifact directory.

Snapshot invariant: on-demand reads neither consume alerts nor advance state.

Bus invariant: the on-demand path must not emit `workflow.attention.digest`.
Other notification channels (Slack, email, webhook) must not see an operator's
`/attention` as a duplicate automated digest; the requesting Telegram
chat receives the rendered text in-band.

Quiet-hours invariant: quiet hours do not gate the on-demand path. The
operator initiated the request, so the runtime quiet-hours rule that buffers
automated pushes does not apply.
