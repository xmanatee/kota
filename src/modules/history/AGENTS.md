# History Module

- The base provider is keyword-only. Embedding-backed implementations declare
  `semanticSearchCapability`; callers never infer support from implementation
  identity or require placeholder semantic methods.
- Generated history entries retain their originating continuity owner across
  saves. Resume selects that owner so newer checkpoints and explicit resets
  remain authoritative; only legacy entries without a binding seed a lineage.
- Native-stop recovery is explicitly host-local and requires the canonical scope,
  exact fenced execution, operator stop confirmation and retained evidence. It
  uses core conversation locks; it does not reset identities or delete transcripts.
