# Codex Agent Harness Module

The harness shells out to the installed Codex CLI (`codex exec --json`) instead
of calling `@openai/agents` directly: Codex CLI is the surface that honors
`codex login` and ChatGPT-plan subscription access, while the OpenAI Agents SDK
requires API-key auth.

- `OPENAI_API_KEY` and unrelated daemon credentials do not enter the child, so
  exported keys cannot take priority over local Codex login.
- Account quota inspection uses the installed CLI's app-server account RPC,
  with no agent turns or reset-credit consumption. Normalize only the weekly
  Codex account bucket; never substitute Spark, five-hour limits, or run usage.
- `passive` is rejected because the adapter cannot classify and deny every
  non-safe native shell/tool invocation before it runs. `supervised` is rejected
  because this non-interactive CLI path cannot route approvals through KOTA's
  approval queue.
- `askOwnerToolName` is `null`, so workflow prompts do not advertise a fake
  `ask_owner` tool. Workflows that need owner escalation should use the
  deterministic `askOwnerSteps` recipe outside the agent step.
- Configuration symlinks confer no authority over external targets; shared
  configurations require independent runtime-owned read grants supplied in
  harness run options. Scope configuration and prompts cannot supply them.
- The adapter uses a fresh `CODEX_HOME` and explicitly disables plugins and
  hooks, so operator-global extensions cannot affect daemon-launched workflow
  steps; Codex auth is copied into the provider-only per-invocation runtime
  home. Tool permissions deny both the original login credential and the
  runtime home.
- Credential readability is not proof of a valid login or model entitlement.
- Native and contained provider policies share the adapter-owned endpoint
  declaration so login renewal and inference require the same allowlist.
- Continuation uses `exec resume <uuid>` and never `--last`. Only native
  rollout directories point into the protected, scope-owned conversation store,
  so home or worktree cleanup cannot erase them.
