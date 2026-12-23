# MCP Registry Module

- Keep this as a config import surface, not a runtime capability registry.
- Do not execute, install, or probe registry packages during import.
- Private MCP tunnel support stays an adapter here: validate configured
  provider profiles and target allowlists, then project them to existing
  MCP config/setup surfaces. Do not add a general proxy or a second MCP
  capability catalog.
- The emitted `mcpServers` entry for a tunnel profile is the allowlisted
  private MCP target. Tunnel-client launch metadata belongs in setup and
  diagnostics, not in a stdio MCP server config.
- Tunnel runtime credentials are setup/secrets concerns. Diagnostics may name
  secret references and readiness states, but never print raw credential
  values.
