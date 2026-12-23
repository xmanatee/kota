# Scheduler Module

- The `schedule` tool exposes reminder commands only; the daemon retains timer
  and firing APIs. Standalone clients do not open reminder stores.
- Weekly quota policy is opt-in through scheduler configuration. The workflow
  runtime owns its independent admission hold; the selected harness reads the
  authoritative account quota.
