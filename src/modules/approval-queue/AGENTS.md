# Approval-Queue Module

Owns the `kota approval` CLI and HTTP surfaces. Core daemon owns the shared
`ApprovalQueue` lifecycle used by the tool-runner and workflow code.

- Treat scope-local approval storage as an adversarial boundary. File-backed
  `get`/`list` remain inspection surfaces; code that authorizes workflow
  continuation or a later side effect must use
  `getWithAuthenticatedResolution`, which fails closed on tampering and when a
  prior daemon lifetime's key is unavailable.
- Approval events and autonomy mode are orthogonal operator surfaces. Do not
  extend approval endpoints to change a session's mode — mode changes go
  through the daemon control session endpoint (`PATCH /sessions/:id`) owned by
  daemon-ops. A single approval represents a single tool call; a mode change
  affects how future tool calls are gated.
- Every local and route execution registers queue-owned activity before async
  preflight and releases it only after tool execution and resource-lease cleanup,
  so scope drain can block on approved work that is no longer pending.
- CLI checks consume authored typed client responses and do not simulate a
  queue or execute tools. Daemon-control checks retain the real HTTP
  registration/authentication boundary; queue filtering belongs to core, while
  route checks prove query forwarding and safe projections.
