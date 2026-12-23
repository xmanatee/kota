# Gemini Agent Harness Module

- The SDK reads `GEMINI_API_KEY` or `GOOGLE_API_KEY` from the process
  environment. This module does not use `model-clients`; Gemini's content/tool
  wire shape is its own primitive.
- Every call uses the shared permissioned tool runner, so autonomy mode,
  configured guardrails, client or queued approval, idempotency, middleware,
  secret masking, and telemetry match other KOTA-hosted loops.
- Current tools and system instructions are rebuilt on resume; interrupted
  effects remain uncertain and are not replayed.
