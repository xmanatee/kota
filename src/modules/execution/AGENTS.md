# Execution Module

- Long-lived REPLs and background process groups bind their cleanup to the
  scoped session environment that launched them. Session teardown must stop
  those resources before their inherited credential environment can outlive
  its authorization boundary.
- Agent-routed shell, process, and REPL execution must carry the machine
  authority path into the shared fail-closed OS sandbox in
  `src/core/agent-harness/machine-authority-sandbox.ts`. Text parsing cannot
  establish where opaque code writes; keep direct runner calls available for
  host-owned tests and operations, but every harness/loop execution context
  supplies the protected path. Canonical and workspace conversation stores carry
  directory read/write denials through resolved aliases; REPL reuse must retain
  the same sandbox identity.
- Scope policy treats recognized outbound commands and code as compound local
  plus network effects. Keep the execution tool resolvers and Claude Bash on
  the shared opaque-execution classifier; never replace the local write check
  with a network-only classification.
- Browser full-page and element screenshots are visual artifacts, not desktop
  coordinate maps, unless a future implementation proves and reports a native
  transform.
