# Setup Module

- Core owns the setup requirement protocol, validation, persistence boundary,
  and daemon-control routes. This module owns only client wrappers and CLI
  rendering for that protocol.
- Never print, log, or return raw credential values. Secret setup commands may
  accept values through stdin or route bodies, but output only names, states,
  and opaque action ids.
- Apply the selected runtime's live scope-policy setup visibility: hidden emits
  no requirements, metadata removes action/config/secret detail, and mutations
  require full visibility.
