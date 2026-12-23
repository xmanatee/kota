# OpenAI Tools Agent Harness Module

- This module owns the `KotaTool` to OpenAI-tools native-loop translation at the
  adapter seam. Tool execution routes through the shared KOTA tool runner so
  guardrails, approvals, idempotency, effect-aware scheduling, MCP dispatch, and
  secret masking stay aligned with the classic loop.
- Provider coverage comes from `model-clients`. Provider-specific reasoning
  effort translation lives in `model-clients/reasoning.ts`.
- A preservation-enabled run creates its KOTA-owned session id before the first
  model turn and checkpoints only complete transcript boundaries, so workflow
  continuation never treats a provider message id as a resumable session.
