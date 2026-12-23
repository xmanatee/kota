# Agent Client Protocol

- Stdout is protocol-only: every byte written there must be a valid ACP
  JSON-RPC message followed by a newline. Diagnostics go to stderr.
- Route live session work through the daemon control session API. Do not read
  `.kota/` session state directly and do not add a parallel session store.
- Advertise only implemented ACP capabilities. Reject unsupported methods and
  non-empty optional features with typed JSON-RPC errors and no side effects.
