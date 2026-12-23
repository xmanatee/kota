# Workflow Testing

- Agent/model calls, clocks, credentials, and outbound processes may be faked
  at their typed ports. Scheduling, branching, retries, persistence, and
  recovery are not fake ports.
- `WorkflowScenarioDriver` composes the production validator, executor,
  `RunCoordinator`, and `RunLifecycle`. Scripted step outputs are only
  agent/tool port responses. Scenario inputs may seed the allocated checkout;
  they cannot replace it.
- Scenario state is a SQLite location, never an injected state interpreter.
  State fixtures require a caller-owned directory that its teardown removes.
- Context and state fixtures support focused executor or decision tests; they
  do not establish coordinator, repository integration, or restart behavior.
  Those claims require the production runtime host.
- Testing exports remain narrow and must not become a public alternate runtime.
