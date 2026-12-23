# OpenAI Model Client

- Owns the `KotaMessage` / `KotaTool` ↔ OpenAI chat-completion wire-shape
  translation at the provider seam (see `src/core/agent-harness/AGENTS.md`).
  `translations.ts` is the single place that translation lives.
- Nothing in this subtree imports `@anthropic-ai/sdk`.
