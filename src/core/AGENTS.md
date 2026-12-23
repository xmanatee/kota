# Core

## Strict Types Policy

Biome's `noExplicitAny` and `noImplicitAnyLet` rules are intentionally
relaxed for `*.test.ts`, `*.integration.test.ts`, and `*.integration.ts`
fixtures, but that syntax exemption is not permission to cast partial object
graphs into production aggregates. Tests use narrow typed ports and builders;
only boundary parsers start from `unknown` or JSON-shaped records.

When a runtime parser legitimately needs `unknown`, expose a typed decoder
beside it that returns either a precise shape or a discriminated
`{ ok: false; error: string }` result. Downstream consumers must depend on the
typed result, not on the raw boundary value.
