# Filesystem Module

- This is the canonical home for file and directory tools. Do not add new filesystem tools to `src/core/tools/`.
- Editors preserve requested content, including unfinished syntax; final-result
  validation belongs to the publication workflow, not individual edits.
- Mutation tools reject the machine-authority directory supplied by the runtime;
  trust and policy changes must use the authenticated scope-authority service so
  they retain operator verification and audit provenance.
- Kernel watcher lifecycle and credential-path resolution are verified beside
  their core owners; this module verifies tool routing and enforcement at each
  filesystem entrypoint.
- Read/list/search surfaces must not expose scope credentials, including the daemon ownership lock, or private conversation stores; use `#core/tools/protected-scope-paths.js` with the runtime's canonical scope and execution-directory context, including resolved aliases.
- Recursive content searches enumerate filenames and check resolved protection before invoking a nonrecursive content search. Filename exclusion flags alone cannot protect relocated stores or aliases.
