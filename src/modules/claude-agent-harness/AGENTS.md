# Claude Agent Harness Module

- Importing the module is side-effect free. Isolated harness-consumer fixtures
  may explicitly register the adapter they exercise, but must never rely on an
  import side effect.
- Scope policy is enforced at the harness boundary through the SDK's
  `canUseTool` callback. `scope-policy-guard.ts` binds Claude built-in tool
  names to KOTA effects and owning modules. Keep that binding aligned when
  Claude adds a built-in tool; an unbound tool must remain fail-closed.
- Named-agent write scope is a separate final `canUseTool` guard. It validates
  Claude's effective built-in tool input against the declared scope roots
  plus the isolated per-run output directory, after caller and scope-policy
  callbacks have run, so neither can widen the destination.
- Evidence-review read scope is also enforced through the pre-tool hook for
  read built-ins and sandboxed Bash because the SDK may auto-approve those
  without calling `canUseTool`. Opaque Bash remains a write-capable operation
  and is denied for review-only invocations.
- Claude command execution also runs in the SDK's fail-closed OS sandbox. The
  workspace stays writable while the machine-authority directory is denied;
  `canUseTool` text classification is defense in depth, not the authority
  boundary.
- Owner-questions surface is adapter-owned. Callers never inject that MCP
  server themselves.
- The claude-agent-sdk in-process `sdk` MCP variant is adapter-private. Neutral
  callers cannot pass in-process servers directly; route any future
  claude-specific in-process tool through this adapter's owner-questions-style
  internal wiring rather than adding an in-process field to the neutral shape.
- The claude-SDK `PermissionResult` TS type marks `updatedInput` optional on
  the `allow` branch, but the SDK's runtime zod schema rejects responses
  without it. All permission callbacks route through
  `normalizePermissionResult` / `normalizeCanUseTool` (applied automatically
  by `buildQueryOptions`); do not pass a raw `canUseTool` to `sdkQuery`.
- Tests that need to mock `executeWithAgentSDK` mock
  `#modules/claude-agent-harness/executor.js` directly — the harness-neutral
  seam (`#core/agent-harness/runner.js`) stays visible in test code, so
  non-claude adapters are not silently routed through a claude-shaped mock.
