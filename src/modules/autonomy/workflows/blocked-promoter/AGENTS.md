# Blocked Promoter

- Never move terminal tasks. Use repo-tasks domain operations for every state
  transition.
- Capture paths are discovery hints. File existence, names, and extensions
  never satisfy acceptance. Review outcome, execution provenance, and required
  positive/negative behavior before reopening through normal task operations.
  Use already authorized collection and equivalent evidence wherever available;
  an operator need not repeat permission or run an otherwise permitted command.
- Provenance paths do not grant read authority.
  Review outcomes reopen work, never mark it done.
  Review agents declare deny-all filesystem authority through the shared launch
  contract; task mutations belong to the workflow after the assessment.
- The writer emits a stable owner-decision request only after integration.
  `blocked-promoter-owner-decision` owns `askOwnerSteps` on a separate
  `repository: none` follow-up, then emits a stable resolution for a new writer
  run to apply.
