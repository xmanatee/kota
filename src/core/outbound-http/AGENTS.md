# Outbound HTTP

- Only `dispatcher.ts` may call the host's global `fetch`. Public-untrusted
  traffic uses the DNS-pinned Node dispatcher instead.
- Inject an `OutboundHttpDispatcher` and resolver for deterministic tests; do
  not add per-consumer fetch hooks.
- Streaming responses stay profile-bounded by default. A long-lived protocol
  stream may select the typed caller-managed mode only when its consumer keeps
  frames and in-progress buffers bounded.
