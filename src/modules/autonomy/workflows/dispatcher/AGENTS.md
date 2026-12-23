# Dispatcher Workflow

- Queue shape comes from the shared autonomy queue policy; task eligibility
  comes from the repo-tasks work-supply projection, including runtime ownership.
- Replenish one capacity-sized queued batch, preserving priority without reserving
  the entire backlog ahead of feedback or newly discovered work.
- Owner-decision observations use the scoped core repository, never a second
  JSON reader.
- Keep routing decisions semantic: emit events that describe repo conditions, not
  which workflow should run next.
- Scope reflection compares durable guidance with the authoritative resolved
  scope-policy snapshot, never raw scope config.
- Builder dispatch requires the complete resolved scope-policy decision to allow
  autonomous repository writes. Observe/ask, proposed-task, disabled improvement,
  and denied or confirmation-required builder authority keep tasks visible
  without admitting builder runs. Path-bounded policies are evaluated against
  their projected writable roots rather than the enclosing scope root.
- Security observations publish through revisioned state before their due events.
  Observed boundary identity is distinct from completed coverage, so a failed review
  or later removal of scanner keywords cannot silently erase outstanding work.
