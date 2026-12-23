# Recall Module

## Contributor registration

A new store extends the source and hit unions in `client.ts`, adds its raw arm
in `recall-types.ts`, and implements `RecallContributor` beside the owning
store. Its module registers and unregisters that contributor through the typed
recall provider token and declares a runtime dependency on `recall`.

Registration flows one way through the public provider API, so recall does not
depend on the answer module.

## Degradation

A contributor without a semantic backend uses its store's keyword fallback. A
contributor that throws logs once and contributes an empty batch. With no
registered contributors, the provider returns `semantic_unavailable`; routes,
clients, tools, and CLIs consume that classification rather than duplicating
it.

## Boundaries

- Contributors use the supplied scope context. Do not introduce global
  provider getters or a second contributor registry.
- Per-store query paths and semantic indexes remain owned by their store
  modules; recall adds no embedding cache or index format.
- Answer-history hits carry the prior query, preview, citation count, and
  timestamp needed for ranking and rendering. They do not embed a copied
  `AnswerResult`; the answer-history store remains the provenance owner.
- `render.ts` owns the plain-text hit projection. The cross-client fixture in
  `clients/conformance/` pins the shared rendering contract.
