# Schema

- Schemas are generated from source-owned types and module-owned schema
  fragments. Do not hand-edit generated files.
- `ui-surface.schema.json` and its client bindings are regenerated together
  with `pnpm build:ui-bindings`.
- If the schema is referenced from CLI or runtime code, keep the path stable.
