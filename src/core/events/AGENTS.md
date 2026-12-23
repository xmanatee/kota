# Events

- Scope isolation must assert the complete received set, including the absence
  of another scope's traffic.
- Journal and dead-letter projections share schema-aware event redaction,
  including events rejected before persistence.
- Redaction examples use neutral field names and values so generic secret-key
  heuristics cannot mask a missing schema check.
