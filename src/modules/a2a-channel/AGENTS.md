# A2A Channel

- Route live work through the daemon `/sessions` control API. Do not read raw
  `.kota/` session files and do not add a parallel task queue, workflow
  engine, session store, agent registry, or MCP mirror.
- A2A task ids are KOTA daemon session ids. Any adapter memory must be
  transient request state only; durable task/session truth stays in the daemon.
- The public Agent Card must advertise only stable, non-sensitive capability
  metadata. Put token-bearing or deployment-sensitive details only behind
  bearer-protected `/api/a2a/*` routes.
- Advertise only implemented capabilities. Push callback authentication,
  persistence and unsubscribe behavior belong to this adapter.
- Never expose internal reasoning traces, raw tool state, system prompts,
  workflow run internals, memory internals, or raw `.kota/` files through A2A.
- HTTP scenarios use in-memory Node HTTP requests and the production server
  request handler for routing and authorization; never recreate the host's
  bearer-token gate in a channel fixture.
