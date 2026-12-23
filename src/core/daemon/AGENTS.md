# Daemon Core

## Boundaries

- Autonomous execution belongs in `src/core/workflow/`; process-manager and
  operator CLI behavior belongs in the daemon-ops module.
- Modules extend the control plane through `KotaModule.controlRoutes`.
- Module routes obtain workflow dispatch, metrics, and definitions through the
  registered provider seams rather than a `DaemonControlHandle`.
- Per-request signed routes may declare `bypassAuth`; other routes use the
  daemon request authorizer's bearer or dashboard-session authentication.
  Dashboard cookies require a request guard for mutations and control-capability
  reads; query tokens do not authenticate daemon requests.
- The unauthenticated health route exposes stable component state and timing
  only. Free-form agent and module diagnostics stay on authenticated operator
  or retained runtime-evidence surfaces.
- Health diagnostics are observational; they do not become workflow state or
  control triggers.

## Lifecycle

Lifecycle inspection and collection share one serialized, coalescing sweep.
Recheck live ownership after asynchronous reads before destructive effects.

## Scope Runtime

- Onboarding rollback releases claims without deleting scope contents.
  Task/inbox directories remain lazily owned by repo-tasks. Git-backed
  onboarding accepts repository top-levels because that is the writer sandbox
  and publication boundary.
- One continuous-improvement posture resolves to existing autonomy and write
  policy.
- Durable operation migration occurs at the store boundary and must never widen
  autonomy or write authority.
- Directory-backed store selection belongs to the daemon scope owner. Modules
  use its live selector for explicit, active, and default resolution and typed
  unknown-scope rejection; store construction and cache lifetimes stay
  module-owned.
- Scope-owned handlers resolve the live runtime through the runtime-scope
  provider. Invalid selectors fail without cwd/default fallback.

## Decision Record Persistence

Approval and owner-decision repositories share anchored record I/O. Repository
owners retain their own paths, schemas, signatures, and lifecycle authority.
Filesystem fault and substitution proof belongs to the shared storage owner;
domain tests cover authenticated transitions, replay, and recovery.

## Recoverability

The daemon is authoritative for live state. New state must either reconstruct
from a durable checkpoint after a crash or be explicitly disposable.

Ambiguous process ownership puts the run in `needs_attention` and pauses
admission; recovery never broadcasts synthetic workflow inputs or repairs a
shared checkout.
