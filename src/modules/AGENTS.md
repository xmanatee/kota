# Modules

- Do not create parallel registries for workflows, agents, or channels outside
  the module system. If something is module-owned, discover it from the
  module itself.
- Keep top-level files here rare. This directory should mostly contain actual
  modules, not shared runtime helpers or discovery glue.
- If a module imports from another module at runtime (`#modules/X/...`), declare
  that module in the `dependencies` array of the KotaModule definition.
  Type-only imports (`import type`) do not need a declared dependency.
  `src/core/modules/module-deps.test.ts` enforces this.
- Dynamic system-prompt providers must gate on the session's effective tool
  policy and return an empty string when their tool is unavailable. Tool
  descriptions own input shape; dynamic prompt text owns conversational timing.
- Multi-operation tools whose risk changes by input use `ToolDef.resolveEffect`
  to escalate the invocation. Keep the static effect aligned with the tool's
  broad discovery/MCP scope; runtime classification never accepts a lower
  invocation risk than the static or manifest declaration.
- Scope-local modules inherit `moduleRoot = scopeRoot` by default, so their
  prompt paths resolve against the scope tree; KOTA-shipped modules set their
  own `moduleRoot` to their install root so shipped prompts keep resolving
  inside KOTA's tree even when the daemon is pointed at an external scope.
