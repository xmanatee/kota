# Vercel Agent Harness Module

- This module owns the `KotaTool` to Vercel `ToolSet` translation at the adapter
  seam.
- The shipped provider key is `openai`, backed by `@ai-sdk/openai` and
  `OPENAI_API_KEY`. Adding another provider means extending the local provider
  registry in `adapter.ts`. This module does not use `model-clients`; the
  Vercel SDK is its own wire and tool-loop primitive.
- Every `Tool.execute` call uses the shared permissioned tool runner, so autonomy
  mode, configured guardrails, client or queued approval, idempotency,
  middleware, secret masking, and telemetry match other KOTA-hosted loops.
- Current tools and system instructions are rebuilt on resume; interrupted
  effects remain uncertain and are not replayed.
