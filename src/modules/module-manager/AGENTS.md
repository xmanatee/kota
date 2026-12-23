# Module Manager Module

- Uses `ctx.getModuleSummaries()` for live module data; no independent loader.
- Avoid importing the repo module discovery entrypoint from here; this command should inspect loaded state, not rebuild it.
