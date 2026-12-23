# Thin Agent Harness Module

- The harness is deliberately minimal: one request, no tool loop, no MCP.
  Operators can select it when they want a claude-agent-sdk-free path against
  any provider the model-clients module ships.
- Guardrail options (canUseTool, mcpServers, allowedTools, disallowedTools),
  per-step `harnessOverrides`,
  per-run subprocess env, `onMessage` subscriptions, and
  `autonomyMode === "supervised"` are rejected at the boundary. The harness
  has no tool surface to guard, no message stream to emit, and no
  approval-queue routing, so silently ignoring those options would violate
  the protocol's "fail loudly on unsupported" contract.
- Conversation history uses core reconstruction across invocations, including
  interrupted calls. Provider response ids are not exposed as resumable sessions.
