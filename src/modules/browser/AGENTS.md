# Browser Module

## Authenticated Browser Profile

- Profile persistence remains disabled pending qualification of the core
  private-file publisher on contained Linux. Keep `persistProfile` false to
  load existing state without saving changes. Do not activate the candidate
  writer until positive private publication and adversarial boundary proof pass.
  Its supported layout requires an unprivileged Linux service, Python 3, procfs,
  anonymous temporary-file support, and administrator-protected ancestors above
  the destination directory. Nested writable workspace layouts remain
  unsupported because their ancestors can move. Agents must not alter host
  ownership or permissions to satisfy this requirement. The read-only
  source-access report does not certify persistence readiness.
- Never check storage-state files into source; keep them in the secrets surface.
- `headless` defaults to `true`. Set `modules.browser.headless=false` only
  for operator-run source-access captures where a vendor blocks headless
  automation but allows a normal headed browser session. This is an explicit
  operator capability setting, not a silent fallback.

## Source-Access Capability Reports

Operators run `kota browser source-access-report` to produce the redacted
capability report used for auth-walled research unblock evidence. Pass
`--run-id auth-walled-source-access-live` when producing the canonical live
capture under `.kota/runs/auth-walled-source-access-live/`. Do not add raw
cookies, localStorage, bearer tokens, storage-state JSON, or full source bodies
to these artifacts.

## Extending

- New content-ingest tools should be added to `DEFAULT_TARGET_TOOLS` in
  `src/modules/injection-defense/defense-middleware.ts`. Browser-driven text
  extraction carries the same injection risk as `web_fetch`.
- Scoped-site tools (future: Discord, LinkedIn, GitHub-private) follow the
  `x_post_read` shape — a narrow `*_read` tool with a URL whitelist regex,
  auth-gate detection, structured extraction, and a typed failure envelope.
  Do not generalise into a god-tool until a second scoped site lands.
- X scraping outside of normal reading volumes is discouraged; `x_post_read` is
  intentionally narrow to one post per call.
- Vendor TOS: if a scoped tool reads a source whose terms forbid automated
  access, document it in the tool's description and route through operator
  approval, not the autonomy default.
