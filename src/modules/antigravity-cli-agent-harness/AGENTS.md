# Antigravity CLI Agent Harness

Keep AGY flags, event translation, login projection, readiness, and provider
endpoints inside this adapter rather than branching on the harness name
elsewhere.

## Runtime Boundary

- KOTA's machine-authority sandbox is the outer filesystem, process, and egress
  boundary. Because headless AGY cannot service permission prompts, the adapter
  auto-approves AGY-native tools inside that boundary without adding a second
  AGY terminal sandbox.
- Command-bearing tool events carry exact and prefix fingerprints for durable
  adherence checks; raw command parameters remain provider tool I/O and must not
  be persisted as trace text.
- Each invocation receives a fresh isolated home; provider conversation state
  never becomes local runtime authority. Remote retention remains
  provider-owned; errors retain the checkpoint and run evidence rather than
  silently starting over.
- The CLI's own print timeout is only a final process cap. KOTA cancellation and
  workflow idle supervision remain the normal lifecycle controls.

## Isolation

- On macOS, project only the host's encrypted `login.keychain-db` file read-only
  at the standard path inside the invocation-local home; never expose the whole
  Keychains directory or inspect the token. AGY owns credential lookup and
  refresh. Do not infer a native-tool credential exclusion from an outer read
  grant needed by the provider process.
- Contained subscription login projection remains unimplemented. AGY's published
  1.1.3 changelog describes file-based token storage on headless Linux without a
  D-Bus session; an OS keyring is therefore not an unconditional prerequisite.
  Before projecting that login, establish the selected Linux release's file
  location, refresh behavior and native-tool credential exclusion through an
  authorized isolated probe or equivalent vendor contract evidence. The shared
  container-auth owner can snapshot a single file, but a read-only mount alone
  does not prevent native tools from reading its contents. Do not invent a token
  format, export the host keychain, or substitute API credentials.

## Model Routing

The required local auth probe uses `agy models` to verify that AGY can acquire
credentials and access the requested catalog without KOTA reading them. Do not
infer support from older Gemini CLI model catalogs; availability checks must
resolve the exact catalog entry KOTA will execute.
