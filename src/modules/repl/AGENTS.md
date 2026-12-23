# REPL

- `@path` user-prompt expansion runs at this boundary via
  `expandUserPromptReferences`. Adapters receive already-expanded text.
- History imports retain their bound owner; the shared runner seeds context
  under that owner's lock only when no lineage exists. Resets and newer
  checkpoints remain authoritative over the imported transcript.
- Slash commands stay focused on the harness conversation lifecycle:
  `/help`, `/status`, `/reset` / `/clear`. Operator-facing browse-and-
  toggle of broader runtime state (sessions, modules, approvals, secrets,
  agents) is the job of the `src/modules/cli/` runtime navigator,
  a separate surface that consumes the `KotaClient` contract rather than
  driving an `AgentHarness` directly.
