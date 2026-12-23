# Answer Module

- Failure wording is owned by `render.ts`, not copied per surface.
- The answer module registers its answer-history recall contributor through
  the typed recall provider token. Recall never imports answer code.
- Reuse recall's typed hits and contributor registry; do not add an embedding
  cache, second retrieval path, or provider globals.
- Synthesis prompt tuning stays internal to `synthesis-prompt.ts`.
- Do not surface cost into autonomy or add a second answer envelope.
