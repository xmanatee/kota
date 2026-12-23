# Config Module

- Config logic stays in `src/core/config/`; only the CLI wiring and HTTP routes live here.
- HTTP control routes mask sensitive requested paths, recursively mask
  secret-shaped fields, and mask every inline foreign-module environment
  value regardless of its variable name before returning resolved values.
  Filesystem-backed reads stay raw for intentional local CLI inspection; any
  other client-visible projection must apply the same core redaction policy.
