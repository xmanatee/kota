# MCP Server Module

- New MCP method handlers go in the `mcp-handlers-<feature>.ts` sibling that
  owns that feature area (initialize, resources, prompts, tools, sampling,
  elicitation, completion). `server.ts` only owns lifecycle, transport, and
  method-name dispatch; one feature area per file.
- `streamable-http.ts` is the transport adapter for the HTTP endpoint.
  Keep HTTP header/origin validation there and reuse `McpServer` dispatch
  instead of forking feature handlers.
- Treat MCP as a transport over KOTA capabilities, not a second capability
  registry. Tools, resources, prompts, sampling, roots, and elicitation are
  adapters around existing runtime contracts.
- The MCP client and manager stay in `src/core/mcp/` because the session
  loop and tool runner consume them directly. Do not import from there here
  unless a new genuine runtime primitive appears.
- This module owns the `KotaTool` ↔ MCP tool-definition translation at the
  adapter seam (see `src/core/agent-harness/AGENTS.md`).
