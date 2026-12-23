# Step Executors

- Workflow-owned judges, reviewers, and resolvers use `ctx.runAgentHarness` for
  scope-owned backoff admission, cancellation, workflow tracing, live scope
  authority, and canonical prompt/outcome evidence under the owning step.
- Code-step subprocesses use `ctx.runCommand`; the runtime binds cancellation,
  bounded output, timeout, process-group termination, and durable process
  registration through the shared process supervisor.
- `ctx.runTool` returns tool error results for the consumer to interpret;
  declarative tool steps and repair checks reject them, while collectors can
  retain source-level failure evidence. Runtime policy and cancellation still
  reject the call and must not be treated as a recoverable source observation.
- `<runDir>/emitted-events.jsonl` is the authoritative per-run bus-event trace:
  the bus itself does not retain history, and step output only captures
  emissions the step chose to list in its returned summary. Callers that need
  to assert on what a workflow emitted should read the log, not the step's
  self-report.
- Agent `writeScope` enforcement lives in the core executor, not in
  per-workflow prompts or repair checks. Workflows declare scope honestly on
  their agent definitions and let the runtime reject out-of-scope writes
  uniformly.
- Consumers surfacing harness identity (CLI run readouts, tracing) should
  prefer the runtime harness and model values on the step result over
  re-deriving them from the static config.
- `outputSchema` is the single contract for JSON agent output. Prompts must not
  duplicate schema fields or default missing fields. External or agent-authored
  exposed text declares `exposedOutputTrust: "untrusted"` for screened, escaped
  rendering.

## Agent-Step Retry and Error Classification

Every agent step inherits `DEFAULT_AGENT_STEP_RETRY` from
`step-executor-retry.ts`. Add a per-step `retry:` override only when a step
has a genuinely different requirement and justify it with a comment.

Runaway-agent subtypes (`error_max_turns`, `error_max_tokens`), malformed tool
calls, and other deterministic mistakes are unclassified: the step fails on the
first attempt without burning budget or triggering agent-dispatch backoff.
Classification is driven by structured signals; see
`classifyAgentRuntimeFailure` for the full signal table. Do not add broad
fuzzy string matches to the classifier.

Local invocation and required-evidence failures stop the owning run without shared
backoff. Repair checks propagate unavailable invocations instead of treating them
as a substantive rejection that can request source repair. Only classified runtime
incidents carry shared backoff; wrappers must preserve that distinction.
