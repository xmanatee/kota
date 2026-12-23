# Eval Harness Module

## Measurement Contract

- Missing runtime evidence remains explicit; projections never manufacture cost
  or trace facts.
- `pass@k` measures whether any repeat passed; `pass^k` requires every repeat
  and is the regression gate.

## Fixture And Scoring Contract

- Retain a fixture only for a named model-dependent failure and a model/prompt
  decision that deterministic owner checks cannot settle. Record that rationale
  with the fixture. Scorers measure outcomes, not prescribed test names, source
  spelling, implementation paths, or authored reasoning narratives.
- Fixture ignore rules are stored as `fixture.gitignore`, the package-safe
  canonical name; materialization restores them as `.gitignore` before Git is
  initialized.
- Predicates score final state, never self-report.
- Git, shell, agent-verifier, and objective-metric execution uses fail-closed
  offline containers with bounded resources and stripped credentials. Only the
  candidate tree is writable; scorer overlays remain immutable.
- Post-run Git evidence uses that same isolation boundary. Unavailable
  isolation or failed collection records missing evidence; it never falls back
  to host Git or accepts a partial patch.
- Builder fixtures name `builderTaskId`; the runner resolves its immutable
  dispatch through the production builder task owner. Do not copy task digests
  into fixture data.
- Retained candidate symlinks must never redirect host writes; lexical path
  checks alone do not establish filesystem containment.
- Scorer self-tests belong to owner verification, never live predicates,
  pre-run expectations, or candidate task completion requirements. Retain
  fixture-specific checks for distinct scorer errors or shortcuts, without
  duplicating solved projects to reprove the shared runner.
- Accepted alternatives exist only for deterministic, genuinely broad answer
  spaces.
- Code-health diagnostics are opt-in advisory evidence; predicates own pass or
  fail.

@execution.md

## Boundaries

- Use typed completion/regression events, run artifacts, and one baseline row;
  do not add parallel metrics stores.
- Never leak cost signals into agent context.
- Keep auth behind non-secret adapter locators. Agent replay and binary-call
  shims are unsupported; deterministic product checks belong with their owner.
- Candidate mining is bounded advisory output and never creates fixtures or
  changes regression scores.
- Native workflow callers use the [contained evaluation surface](contained-evaluation.md).
- Register independent container resources before launch, including verifier and
  availability containers.
- Candidate code never runs on the module host or receives host mounts.

## Preset Parity

`pnpm build && pnpm test:preset-parity` runs the disposable daemon journey through
single/tool workflow agent turns, capture/recall/answer, a balanced workflow,
and the shipped builder
AgentDef on a read-only task. It does not exercise builder publication or replace
shared runtime recovery tests.

Missing authentication is an explicit unexecuted row. Other readiness errors and
provider failures fail the gate. Native adapters' declared rejection of
`canUseTool` is reported alongside their file-read outcome; it is never recorded
as a successful KOTA permission callback.

Codex agent turns use native login, while its capture/answer calls additionally
require `OPENAI_API_KEY`. Gemini's capture/answer calls use Google's compatible
endpoint with an existing Gemini/Google API-key reference. Keys are not copied
into fixture configuration or artifacts.
