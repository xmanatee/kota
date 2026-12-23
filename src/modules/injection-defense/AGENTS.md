# Injection-Defense Module

- The defense is additive — it layers on top of tool-risk gating and the
  approval queue and does not downgrade any existing guardrail. A moderate
  tool does not become safer because its output was screened.
- Suspicious payloads are annotated, never dropped: the middleware leaves the
  payload intact so legitimate information still gets through.
- Emits `injection.defense.assessed` for every screened call (suspicious
  or not) so operators can audit both missed attacks and false-positive
  rate via the event bus and run artifacts.
- New exact-name ingest channels should be added to `DEFAULT_TARGET_TOOLS`;
  dynamically named external tools should pass typed result-content provenance
  into this middleware instead of maintaining generated name lists.
- Detection heuristics live in `detector.ts` and should stay cheap and
  structural.
- If escalation to a classifier becomes necessary, extend the middleware
  rather than replacing it.
