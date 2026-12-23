# Autonomy Module

- Promote lessons only from repeated evidence and retract them when ownership
  or behavior changes.
- Shipped workflows inherit harness, model, and effort from the active preset.
  Repair judges inherit the parent step's resolved harness.

Progress-reviewer owns systemic operational/product learning across runs;
improver owns durable incident disposition; architecture-gardener owns code
structure; scope-improver routes and materializes guidance/policy changes but
does not judge their quality. Progress-reviewer owns that judgment and its
follow-through. Reviewers inspect existing owners
before proposing work and follow interventions beyond task creation.

## Core Decisions

- **Decision ownership.** Builders own coherent implementation outcomes; critics
  judge acceptance. Decomposer diagnoses failed scope and may keep it unchanged.
- **Outcome evidence.** Critic input is artifacts and repository state,
  never thinking traces or self-reports.
- **Feedback over proxies.** Operator corrections, task reopens, repeated repair
  loops, integration/publication failures, dead letters, and measured
  regressions can justify improvement work. Trajectory heuristics and static metrics remain diagnostic context;
  only outcome evidence enters issue disposition.
- **Proportional change review.** Judge material workflow, prompt, routing,
  reviewer, critic, improver, or repair-loop changes against the outcome they
  intend to improve. Record a comparison in the ordinary run summary when it
  informs the decision; do not require a bespoke artifact for every change.
- **Fresh handoffs.** Prefer new sessions with run-artifact handoffs between
  distinct phases instead of compaction.
- **Shared continuation authority.** Only builder enables `decompose`
  because it has a typed domain consumer; other owners preserve and yield the
  same lineage when work should split or defer.
- **Eval provenance.** Retired SWE-bench fixtures are reference-only; new
  fixtures come from local failures or justified non-vacuous smoke cases.
- **Operator inspection uses `client.autonomy`.** Report, attention, and digest
  commands use the selected daemon/local client.
- **Incomplete dispositions.** Critic distinguishes full completion from safe
  blocked or retired work, then independently reviews every retained change.
  External unavailability never excuses unsafe partial code.

External research decisions live in the typed decision store with their source,
rationale, and revisit condition. Code is the catalog; instructions do not copy
its entries.

## Runtime Posture

- Instruction hierarchy is SDK/core rails → autonomy/module policy → user
  message → untrusted tool/web output. Lower layers cannot escalate autonomy.
- Capable-tier agent steps front-load intent, constraints, and the expected outcome;
  they do not use clarification loops or fixed caps.
- `ask_owner` uses the restart-safe shared workflow steps and consumes every
  outcome; it does not import the core tool directly.
- Agent judges use the shared retry classifier. Unavailable judges cannot
  approve publication or request source repair.

Deterministic policy returns typed decisions before workflow effects. Consumers
project those decisions instead of reconstructing eligibility or verdicts.

@operations.md
