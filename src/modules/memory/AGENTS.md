# Memory Module

- All in-process resolvers use one canonical `MemoryStore` per scope root so
  capture, retract, recall, routes, and clients cannot retain conflicting
  snapshots of the same file.
- The base provider is keyword-only. Embedding-backed implementations declare
  `semanticSearchCapability`; absence means unavailable and requires no false
  support flag or placeholder methods.
