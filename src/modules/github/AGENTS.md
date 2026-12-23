# GitHub Module

- Requires `modules.github.token`, preferably as a `$GITHUB_TOKEN` secret
  reference declared through the module setup requirements.
- No GitHub client dependency — uses the shared policy-aware outbound HTTP
  transport with GitHub REST API v2022-11-28.
- Does not own webhook ingestion (that belongs in `github-webhook/`).
- Does not own git CLI operations (those belong in `git/`).
- Token is never logged or included in error messages.
- Pinned PR review reads never fetch or execute a PR checkout.
