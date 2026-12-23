# Tracing Module

- Opt-in via the `tracing.endpoint` config field. When no endpoint is
  configured, no bus subscriptions are registered (zero overhead).
- Security logs export bounded metadata from existing guardrail, approval,
  injection-defense, and agent-step tool telemetry signals. They must not
  include raw prompts, chain-of-thought, tool inputs, tool outputs, file
  contents, network payloads, or secrets; use byte counts and explicit
  omission flags instead.
- The daemon-control `GET /metrics` route is always
  available — it does not require `tracing.endpoint` to be set, since
  Prometheus is pull-based and unrelated to the OTLP exporter.
- Agent turn counts, cost, tokens, and repair-loop failures are read from step
  result files in the run directory; add new enrichment to the same reader
  rather than plumbing a second event channel.
- Metric names are `kota.workflow.*`. Attribute shape: workflow name, step id,
  step type, and status travel as attributes, not label explosions. Failure
  classification mirrors the `WorkflowAgentBackoffKind` union so dashboards
  count the same classes the runtime already uses for agent-dispatch backoff.
