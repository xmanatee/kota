# Agent Ops Module

Keep this module read-only and reflective. It should inspect the loaded
module set (`ctx.getModuleSummaries()`), not maintain a parallel agent
catalog. CLI action handlers consume `ctx.client.agents.<method>()` and
never resolve agent definitions through `ModuleContext` directly.
