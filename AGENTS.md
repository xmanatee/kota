# KOTA

- Before broad KOTA changes, read `docs/STANDARDS.md` and `docs/ARCHITECTURE.md`.
- Before touching data files or task state, read `data/AGENTS.md` and `data/tasks/AGENTS.md`.
- When touching a directory, read its local `AGENTS.md` first if present.
- Native CLI agents receive read-only Git metadata. Workflow runtime owns index
  staging and commits; agents must not write Git metadata directly.

@docs/STANDARDS.md
