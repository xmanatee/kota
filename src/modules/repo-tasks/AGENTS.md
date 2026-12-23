# Repo-Tasks Module

- The domain is the source of truth for state names and for the difference
  between active, actionable, and dispatchable work. Consumers use its typed
  snapshot fields rather than recomputing actionability from raw counts.
  File actionability expresses intent only. Work supply joins that intent with
  canonical runtime resource reservations and distinguishes available, running,
  queued, and retained work. Missing runtime evidence means availability is
  unknown. The final claim remains an atomic runtime operation.
- The shared task integration policy runs the installed task validator
  (additional checks cannot replace it) and checks changed task identities
  against current runtime ownership at publication.
- Task enumeration and reads use the same descriptor-anchored boundary. It
  rejects linked parents and non-regular entries and returns verified content
  snapshots for semantic dispatch and mutation rechecks.
- The workflow runtime owns run admission, logical resources, final index
  staging, commit, integration, and recovery; repo-tasks does not create task
  claims, workflow leases, worktrees, or merge gates.
- Remote client mutations enter through
  `repo-task-mutation-boundary.ts`. They always dispatch the ordinary
  `repo-task-mutation` writer workflow and fail closed when daemon workflow
  authority is unavailable. Direct domain mutation is limited to a writer
  workspace that the existing run-sandbox manager positively reconciles as
  active for the supplied run and canonical scope.
- The domain mechanically owns identity, safe paths, lifecycle states,
  dependencies, and submitted-content validation. Whether a task outcome is good,
  complete, or supported by proportionate evidence is an agent review decision,
  not a growing set of task-class and artifact-shape gates.
