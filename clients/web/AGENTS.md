# Web Client

- Build output (`dist/`) is served by the daemon's HTTP server. Run `pnpm build`
  to produce the static assets before starting the daemon.
- Voice goes through `/api/voice/transcribe` and `/api/voice/synthesize` —
  never through a vendor SDK in the browser.
- The `s/<scopeId>` hash prefix is owned by `ScopeContext`
  (`src/lib/scope-context.tsx`); everything after it is scope-local navigation.
  Hash-based routing is the convention here — no client-side router library.
- Every directory-scope TanStack Query key starts with the scopeId so
  the cache cannot leak rows across scopes by construction. Keys are
  produced by the factories in `src/api/queries.ts`; mirror that shape when
  adding a new query rather than inventing a parallel key form.
- The shared graph's `refreshEvents` and log-stream event types own surface
  invalidation and live log subscriptions; non-graph queries keep their narrow
  typed handlers.
- Tests render directory-scoped components inside `<TestScopeProvider>`
  (in `src/lib/scope-context.test-utils.tsx`) instead of stubbing a fake
  identity payload through `fetch`.
