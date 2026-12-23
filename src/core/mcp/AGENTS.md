# MCP

- The client side is a session-loop runtime primitive and stays in core.
- The server side — exposing KOTA tools over MCP stdio — lives in the
  `mcp-server` module. Do not re-import server, prompt, or resource helpers
  back into core.
- The manager consumes the client through its narrow injected port. Keep
  server selection, routing, refresh, whole-catalog cache coordination, task
  resume, and multi-server composition in manager code; keep framing,
  decoding, pagination, OAuth, and transport failures behind the client port.
- Manager tests use typed client-port fakes and never boot protocol peers.
  Embedded peers, HTTP recorders, and wire-shape matrices belong to the client
  protocol portfolio.
- Publish client terminal diagnostics through `McpClientBase.writeDiagnostic` so
  configured credentials are redacted from the complete message before rendering.
  Peer text and labels must never reach a provider or stream directly.
  Preserve original response values for diagnostic redaction; normalize only for
  protocol comparisons so case conversion cannot bypass credential matching.
  Protocol decoders return data; the client owns diagnostic publication.
- Route locally assembled lifecycle and decoding errors through
  `McpClientBase.diagnosticError`. Result and retry decoders use
  `decodeWithRedaction` at the client boundary; successful values are never
  redacted in place. Keep peer identity and retry challenges unchanged in
  protocol state; sanitized error fields are diagnostic projections.
- Complete catalog traversal shares client-operation budgets and cancellation.
  Account for cursors and metadata as well as entries before retaining pages;
  per-response transport limits alone do not bound a catalog. Publish derived
  tool-header settings only after the complete traversal succeeds.
