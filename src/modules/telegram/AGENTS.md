# Telegram Module

- The interactive channel owns the single Bot API `getUpdates` stream; never add
  a second daemon long-poll loop for the same token.
- On-demand digest and attention commands render directly and reply in-band,
  without cadence writes, counter changes, digest events or quiet-hour gating.
  These operator surfaces must never enter autonomy-agent prompts.
- Read, capture, and retract commands are thin wrappers over their
  `KotaClient` namespace and render through the owning module's
  plain-text helper — no copy of CLI rendering on the Telegram side.
  They are allowlist-gated, do not advance cadence counters or emit
  workflow events, and are operator-facing only.
- Semantic read, capture, retract and answer commands delegate validation,
  request defaults and reply selection to each domain's `commands.ts`, using
  the selected scope client. Telegram retains parsing, target mapping,
  admission and output limits; it adds no prompt, parser or budget.
- On multi-scope daemons, Telegram resolves one scope per chat
  before running commands or interactive sessions. Unbound
  chats fail with an explicit reply instead of falling back to the
  active/default scope.
- Unavailable semantic search must not silently degrade to keyword search.
- The recall seam owns merge, normalize, and ranking; the Telegram handler
  does not fan out to per-store search seams.
- Interactive harness sessions own one scope-scoped tool-runtime identity
  for the conversation and erase its credential overlay on clear, scope
  switch, or bot shutdown.
- Inbound voice/audio messages route through the `transcription` module
  before reaching the session loop. The bot never calls a transcription
  vendor API directly; absence of a registered provider surfaces as an
  explicit failure, not a silent drop.
- True online presence and message deletion signals are not exposed to bots,
  so the adapter records them as unavailable rather than synthesizing events.
- The shared inbound-signals dispatcher decides source eligibility and workflow
  routing; Telegram does not decide whether a signal becomes a task, answer,
  owner question, or no-op.
- The interactive channel does not own the scheduler. The daemon owns
  it; the channel subscribes to `schedule.fire` bus events and
  broadcasts reminders to active chat sessions.

@verification.md

## Deployment

The operator artifact and supervisor inputs live in
`deploy/telegram-assistant/README.md`. Its entrypoint owns deployment configuration
for Docker and systemd. Keep secret-input handling and rollback proof beside that
artifact; Telegram transport behavior stays with this module. An isolated launch
with fake credentials is not evidence of a real staging chat exchange.
