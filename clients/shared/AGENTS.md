# Shared TypeScript Client Contracts

- Keep React, React Native, transport, storage, and routing dependencies in the
  platform client that owns them.
- Share state machines and other product-neutral types only when both clients
  consume the same semantics.
