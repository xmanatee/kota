# Rendering Module

Every operator-facing surface routes through this module instead of writing
raw ANSI or hand-rolled padding to a stream.

- Primitives are a discriminated union. A surface that cannot be modeled with
  the current vocabulary adds the missing primitive here — it does not
  reach around the module with a raw `console.log`.
- Surfaces that emit structured output (JSON streams, machine-parseable
  payloads) do not render through this module. Those stay on their own
  typed I/O path; the module is for human-facing terminal output only.
- Themes are declarative mappings from semantic role and status kind to
  ANSI SGR codes, icons, and label strings. Add a theme by filling in the
  same shape; never branch on theme name at a call site.
- `render(node, ctx)` is pure. Animation lives in the transport, not in
  render-tree primitives. The spinner primitive's pure render emits a single
  static frame so non-TTY consumers (CI logs, piped output) stay
  machine-parseable; the transport's `startSpinner` owns the redraw loop and
  final-frame finalize for an interactive TTY.
- Tests assert via `renderToString` against the typed node, not by
  capturing stdout or asserting line-array shape. Assert the surface
  wording and a narrow-width case when its column choices can lose content.
  Theme and ANSI behavior belongs to the rendering owner tests; do not
  repeat a theme matrix for every surface.
- Columns whose text can run long (`Title`, `summary`, `path`,
  `Description`) declare a `maxWidth` so they truncate cleanly under a
  narrow terminal instead of overflowing. Role-aware coloring stays
  on the cell `TextSpan`'s `role` (or the `ColumnSpec.role` fallback);
  no surface paints ANSI directly.
- Do not introduce a second rendering DSL, a parallel theme object, or a
  per-surface color palette. All of those go here.
