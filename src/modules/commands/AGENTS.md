# Commands Module

- The catalog is derived, not registered. Do not invent a parallel registry for
  user-invokable capabilities. If a capability needs to be reachable from the
  palette, the right move is to add the `command` tag to an existing workflow
  or contribute a skill.
- Skill commands do not bypass the session loop — they are preset messages.
- Keep the command shape small: name, label, optional description, source, and
  contributing module. No per-command UI DSL.
- The daemon-control route handler must not import the `DaemonControlHandle`
  type; the workflow-dispatcher seam is the only authorized way to enqueue a
  workflow run from a module-contributed control route.
