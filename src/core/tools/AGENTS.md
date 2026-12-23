# Tools

## Ownership

- `tool-runner` owns admission, input/output validation, approvals and execution.
  Nested calls inherit its permissions, scope and session context; module
  callbacks alone grant no tool authority.
- Delegation settings belong to the owning session and effective harness invocation.
  Async initialization never publishes session settings process-wide.
- `tool-middleware` provides one continuation per invocation. Retry and caching
  belong to the capability that knows an operation's effects and resource identity.
- `protected-scope-paths` owns the credential boundary shared by filesystem
  tools and native CLI sandboxes.
- Filesystem read and mutation targets come from the registered tool's pure
  `resolveFilesystemTargets` declaration using the runner's execution context.
  Declare every destination, including derived paths and ancillary mutations;
  network operations declare ancillary download destinations through the same
  contract. Opaque execution and unresolved dynamic target sets remain unknown
  and are denied under bounded write policies.
- Manifest-defined tools declare Python or Node.js code. Core owns
  schemas, validation, persistence and conversion to `KotaModule`; executor
  modules implement the neutral `CodeRunner` protocol in `code-runner.ts`.

## Owner questions

`ask_owner` validates through the review gate, enqueues a question and returns
its id immediately. It does not hold the agent loop open or poll for an answer.
Workflow callers use `askOwnerSteps` from `#core/workflow/ask-owner-step.js`.

## Autonomy

Every session boundary declares its autonomy mode. Clients omitting an explicit
mode use `config.serve.defaultAutonomyMode`; other session boundaries have no
hidden compile-time fallback.

Workflow steps translate mode into neutral harness options (`permissionMode`,
`allowedTools`, `disallowedTools`). Passive mode uses `permissionMode: "default"`
and a read-only tool set because subprocess harnesses cannot see this pipeline.
Autonomous mode leaves the neutral permission mode unset; each adapter owns its
mapping, including Claude's guarded `default` mode.

Only the operator control API changes mode. Session user messages and untrusted
tool/web output cannot escalate it; injection defense screens external content.
Per-tool approval does not change session mode.
