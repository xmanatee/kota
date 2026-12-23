# Webhook Module

- `POST /api/events/:name` is bearer-token-protected by the server's standard
  `/api/*` auth — there is no `bypassAuth` here and no per-route signature
  verification. (For HMAC-validated GitHub deliveries, see `github-webhook/`.)
- `POST /webhooks/:name` auth uses the workflow-scoped secret in
  `KotaConfig.webhooks[<name>].secret`. The route opts out of daemon Bearer
  auth via `ControlRouteRegistration.bypassAuth: true`.
- For typed inbound automation signals, this module is only the generic
  adapter. Workflows decide whether a signal creates or updates tasks, captures
  knowledge, asks the owner, replies, retries, audits, or no-ops.
- Does not own provider-specific inbound webhook receivers — `github-webhook/`
  owns GitHub deliveries; future provider-specific receivers belong in
  their own modules.
- Does not own Slack or Telegram notification (those belong in
  `slack/` and `telegram/`) or retry logic (that lives in `notification`).
- Event-trigger tests supply scope identity and event ports to the production
  route. Keep payload rejection and typed-event delivery oracles without
  fabricating a module host.
