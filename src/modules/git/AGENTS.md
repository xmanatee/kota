# Git Module

- Tools and tests live here; no tool logic belongs in `src/core/tools/`.
- Mutation destinations remain unknown for every operation: configured helpers
  such as fsmonitor and clean filters can write during reads, and pushes can
  update local refs/configuration. Bounded filesystem policies therefore deny
  Git calls; optional-lock suppression alone does not establish mutation freedom.
- Does not own GitHub API operations (those belong in `github/`).
