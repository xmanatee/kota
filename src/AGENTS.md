# Source Tree

- Keep public entrypoints and genuinely cross-subsystem integration scenarios at
  the `src/` root. Unit tests and component fixtures belong beside their owning
  core area or module. Cross-cutting fixtures are exceptional: prefer an owned
  typed builder or semantic scenario over a root-level data catalog.
- If a test legitimately spans multiple subsystems, name it
  `*.integration.test.ts`; otherwise move it to the owning subsystem.
- A test that genuinely needs to load or reference product modules belongs at
  the root integration tier, not under `src/core/`.
