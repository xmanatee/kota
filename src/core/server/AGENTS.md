# Server

## HTTP server scope

- Both HTTP hosts wrap their production dispatcher in the shared route error
  boundary. Direct routes, contributions, and auth-failure handlers return or
  await request work so synchronous throws and rejections reach that boundary.
- Serve owns CORS/preflight and token checks on `/api/`: bearer headers and
  GET query tokens are accepted, while signed routes can bypass host auth.
  Daemon bearer/dashboard policy belongs to the daemon authorizer; shared
  invocation does not make these authority policies interchangeable.
- Capability-specific routes belong in the owning module and are
  contributed through `KotaModule.routes`.
- Do not import server session-pool code back into daemon runtime code.

## KotaClient contract

- `KotaClient` (generated at `src/client/kota-client.generated.ts`) is the
  single typed surface CLI code imports for daemon-or-local access. Its
  namespace graph lives in `scripts/daemon-contract-graph.mjs`; namespace
  interfaces remain with their domain-owning modules.
- CLI subcommands read the active client through `ModuleContext.client` and
  never re-decide the daemon-vs-local policy.
- `KotaClient.forScope(scopeId)` is the sole scoping primitive. Namespaces,
  handlers, and callers use the same scope terminology; vendor-specific project
  concepts stay inside their adapters and never enter this contract.
- Add a namespace interface in its domain owner and register its name, type,
  module import, and transport metadata once in the authored contract graph.
  Regenerate bindings; do not add aggregate fields or assignments by hand.
- CLI subcommands consume `ctx.client.<namespace>.<method>()`. They must
  not import stores, run direct filesystem reads under `.kota/`, or
  resolve providers from `provider-registry` for capabilities the
  contract already covers.
- Local handlers do not reach back through HTTP to the same daemon they run
  inside.
- Existing daemon HTTP routes (`/api/memory`, `/api/tasks`, `/api/secrets`,
  approvals, workflow runs) are the daemon-side surface. Their request
  and response shapes are part of the public protocol.
- Bootstrap subcommands that legitimately must run before any client is
  resolved — `init`, `registry`, `completion`, `daemon-ops install` —
  are the explicit exception. They may read `.kota/` directly during
  setup. Document the exemption in the owning module's local AGENTS.md
  if a new bootstrap command is added.

## Non-namespace transport surface

Keep raw transport methods private to server bridging that genuinely must
preserve streaming or body semantics. Operator-facing commands and module code
use typed namespaces. Before adding a raw method, prove that it cannot have a
coherent domain owner; if a typed caller later needs it, promote it and remove
the raw path.
