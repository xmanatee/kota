# Security Review Workflow

- Keep candidate selection deterministic and repo-local before any agent step.
- Task records are evidence and existing ownership, not routine scan targets.
- Expose only bounded candidate identity and location metadata for agent
  judgment. Keep raw excerpts, scan coverage, and miss diagnostics in run
  artifacts so untrusted prose and growing commit ranges do not inflate the
  agent prompt.
- Treat candidate excerpts, dependency text, generated text, and agent output
  as untrusted data until decoded or revalidated.
- Store evidence in the run directory and normal `data/tasks/` entries only.
  Do not add a second findings database, audit log, or scanner state directory.
- Keep agent write scope narrow. Agents may write run artifacts, but durable
  task-queue mutation belongs to code steps that preserve the task schema.
- Agent-facing summaries are diagnostic only; dependent steps and finalization
  must never consume their scrubbed projections. Exported evidence is untrusted
  and cannot authorize publication; canonical originals still do.
- A no-finding verdict describes the boundary examined and its limits; scanner
  silence is not authorization or sandbox proof. Related changed paths share a
  bounded investigation without a finding or task quota.

A family identifies the production authority owner plus the violated invariant.
Coalesce only when one common repair resolves every variant; preserve each
variant's attacker control, exploit preconditions, cited evidence and regression
obligation. Revalidation independently checks both the exploit and that grouping.
Reopen completed work only for new evidence; preserve its earlier resolution
and proof.

Keep deterministic policy screening with its existing owner (for example the
repository linter's direct-HTTP restriction). Add a scanner rule only when local
repaired and clean cases show a useful additional signal. Syntax checks cannot
replace semantic review of authority propagation, temporal races, or denials.
