# Working Memory Module

- Corrupt or unsupported persistent data is an explicit load
  failure; it must not become an empty scratchpad and later overwrite the
  operator's file. `ModuleStorage` supplies atomic replacement, while this
  module owns the schema and decoding policy.
- Live scratchpads belong to the existing session-environment resource owner,
  keyed by session and scope. Prompt and tool access use the same execution
  identity; missing identity or unavailable tool policy must not expose state.
- Persistent mutations merge affected keys into the latest scope file. Session
  teardown discards local state only; it must not delete durable entries.
