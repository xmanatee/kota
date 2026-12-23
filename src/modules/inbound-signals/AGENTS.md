# Inbound Signals Module

- Adapters authenticate provider traffic, normalize source/account/actor
  metadata, attach scope identity, validate the payload, and emit
  `inbound.signal.received`.
- Keep provider-specific planning out of channel and webhook modules. Provider
  modules may map their native delivery into this contract, but they should not
  decide downstream automation.
- `inbound.signal.received` and `inbound.signal.routed` are audit events, not
  workflow dispatch paths. The dispatcher admits each configured workflow once
  with the non-emitted `inbound.signal.workflow-targeted` trigger label, so the
  routed audit fact can never dispatch the same work a second time.
- Keep this contract provider-neutral. Provider-specific fields belong inside
  the normalized action payload or in the consuming workflow's parser.
