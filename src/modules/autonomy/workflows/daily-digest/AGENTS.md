# Daily Digest Workflow

- Read from existing run artifacts, task state, and owner-question state. Do not
  add a parallel digest store or second task parser just for this workflow. The
  cadence snapshot is the only workflow-owned persistence.
- Explorer activity comes from durable writer integration evidence, including
  watchlist-only edits. Changed paths establish file updates, not counts of newly
  added tasks or watchlist entries; agent output is not publication evidence.
- Keep per-category rendering short so chat surfaces stay readable.
- `daily-digest` fires on a fixed cadence and emits even when the window is
  quiet so operator silence is never ambiguous.
- Channel modules treat the event payload's rendered text as the human-readable
  body. The workflow must not branch on channel-specific formatting.
- The digest is operator-facing only. The workflow does not set
  `exposeOutputToAgent` on its step, and no autonomy agent reads
  `digest.json` or the event payload — cost/throughput signals must not
  leak into builder/critic/improver prompts.

## On-Demand Seam

`renderOnDemandDigest` in `on-demand.ts` produces the same body the cadence
step emits. Pull surfaces should consume this seam so cadence and on-demand
rendering cannot drift.

Snapshot invariant: on-demand reads consume the committed value without
advancing it.

Bus invariant: the on-demand path does not emit `workflow.daily.digest`.
Other notification channels must not see an operator's mid-day `/digest`
as a duplicate cadence digest; the requesting Telegram chat receives
its body in-band.
