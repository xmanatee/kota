# Agent Harness Protocol

Core owns protocol, registry and continuity; modules own adapters.

## Protocol

- Neutral options carry tool risk, live scope policy, commit/daemon guards, and
  injection defense (`scopePolicy`, `getScopePolicySnapshot`, `canUseTool`, MCP
  and tool lists). KOTA-routable loops must honor them; other adapters declare
  them in `unsupportedRunOptions`, so `runAgentHarness` rejects them before
  hooks or launch.
- Harnesses enforce `AgentDef.writeScope` before scope mutation; Git checks
  backstop it. Workflow agents receive one separately propagated per-run output
  directory, never the canonical run directory containing runtime state.
- Nested handoffs and delegates are authorization boundaries: carry both
  policy options; inherited tool lists and `canUseTool` are insufficient.
- `sessionContext` is tool-runtime identity, not workflow trace/span metadata.
- Native and nested launches use `createNativeAgentInvalidationLifecycle` for
  abort propagation, restrictive policy, and idempotent cleanup.
- `guards.ts` owns hidden agent/worktree nesting, commit, daemon-control, and
  authority guards. KOTA native sandboxes protect `.kota`; only validated
  `KOTA_RUN_DIR` / `KOTA_RUN_TEMP_DIR` evidence and temp paths are writable.
  Raw daemon databases and SQLite journals never cross the agent read boundary.
- Dependency discovery grants only physical `node_modules` locations along the
  canonical workspace ancestry. Scope-controlled links cannot authorize their
  targets; external package stores require explicit runtime read grants.
- Native CLI adapters compose their workflow Git and daemon instructions from
  the shared native workflow rails.
- Runtime Probes and production proofs use the fail-closed contained-workspace sandbox; never add an unsandboxed launcher.

## Capability admission

Capability snapshots derive from adapter declarations, never name catalogs.
Readiness probes stay host-local; definition validation stays host-independent.
Unattended preclaim requires proof of renewable access.

Shared runner tests own hook dispatch, admission, cancellation and usage delivery.
Adapter tests exercise provider translation and only the streaming, tool-control
and continuity capabilities they declare.

Hosted loops refresh policy per call; native loops abort on stricter revisions.
Login locators carry no tokens.

## Registration and adapter contracts

`KotaModule.agentHarnesses` registration returns exact disposers; imports never
register.

`ctx.registerHarnessHook` owns cross-adapter decoration.
`message-codec.ts` decodes durable/foreign messages. SDK formats and MCP hosting
stay in adapters. Translate permissions and MCP transports or reject them.
Provider knobs use validated `harnessOverrides`; workflow `harnessOptions` names
only the resolved harness. Keep adapter knobs off neutral workflow steps.

@conversation-continuity.md
