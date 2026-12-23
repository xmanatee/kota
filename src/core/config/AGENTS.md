# Config

- Operator surfaces that need a scope root must go through `resolveScopeRoot`
  rather than reaching for `process.cwd()` directly, so the `KOTA_SCOPE_ROOT`
  env var and the `--scope-root` CLI flag are honored consistently.
- Do not add module-specific configuration logic here. Module config slices
  register from `KotaModule.configSlices` only after shared module identity
  admission. Slice modules declare and export their contract; discovery imports
  do not mutate the config registry.
- Machine authority keys (`trustedScopes`, `scopePolicies`, `scopeAuthority`)
  are global-config only. Strip them from scope config and caller overrides,
  including for an otherwise trusted scope; daemon mutations go through
  `ScopeAuthorityStore` so trust, policy, revision, and audit remain one
  atomic transaction.
- Secret files are untrusted input: providers expose only decoded string values.
  Keychain commands pass literal arguments to the process boundary, and validate
  replacement input before any destructive effect. Tests control that external
  process port; unavailable host keychain access must not silently skip rejection
  proof.
