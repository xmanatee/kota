# Model Clients Module

- `anthropic.ts` is the only file in the repo that imports `@anthropic-ai/sdk` to satisfy a core contract; it owns the `KotaMessage` / `KotaTool` / `KotaThinkingConfig` / `KotaModelResponse` ↔ Anthropic SDK wire-shape translation at the provider seam (see `src/core/agent-harness/AGENTS.md`).
- `openai/request-body.ts` owns endpoint-specific Chat Completions fields. GPT-5.6 reasoning with function tools belongs on a Responses-capable or Codex harness, not direct Chat Completions.
- Models without a registered pricing row contribute $0 to `CostTracker.addUsage` by design (no silent peer-model fallback).
