# Gemini CLI Agent Harness Module

- Gemini CLI remains the Google enterprise and API-key native CLI path. Google
  individual-account OAuth is not served by Gemini CLI; use the existing
  `antigravity-cli` preset for that account type.
- Credential-bearing native launches currently fail closed. The readiness probe
  reports cached Gemini CLI OAuth / Code Assist credentials and Gemini API keys
  as unavailable until a provider-only broker can keep them outside Gemini's
  native process tree. An API-key selection is itself rejected because it
  may refer to a system-Keychain-backed key.
- The outer OS sandbox hides repository `.gemini/` and `.agents/` trees so
  hooks, policies, discovery commands, and other executable workspace
  configuration cannot load, even though the session-only `--skip-trust` flag
  is still required for Gemini CLI's headless bootstrap.
- The adapter injects KOTA workflow rails into the prompt, but those rails are
  prompt-level instructions rather than KOTA-enforced tool guardrails.
  Structured CLI events feed KOTA's message-stream and trajectory diagnostics;
  observation does not change which runtime owns tool authorization.
- Do not treat this adapter as an autonomous builder-equivalent until guarded
  tool control and provider-only authentication both exist. Credential-free
  launches remain available for boundary diagnostics, but authenticated provider
  runs are intentionally unavailable.
- Assume the operator-installed `gemini` binary is from the stable Gemini CLI
  channel unless the operator explicitly installs preview or nightly.
- Persistence/resume remains an explicit capability exception while
  authenticated execution is unavailable: an invocation home cannot safely
  become durable state inside the same native tool process tree.
