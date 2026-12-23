# GitHub Webhook Module

- Pull-request events and issue-comment mention signals own actor-integrity
  normalization at this boundary. Preserve the distinction between webhook
  authenticity, mention detection, normalized actor trust metadata, and
  downstream prompt-injection labeling.
- Issue-comment mention deliveries map into the shared
  `inbound.signal.received` contract. Keep that adapter thin: authenticate the
  GitHub delivery, normalize scope/source/account/actor metadata, emit the
  typed scope-scoped event, and leave task capture, replies, owner questions,
  retries, and no-op decisions to workflows.
- On GitHub, configure a repository webhook to point at the KOTA-hosted route and
  use the same secret as the module config.
- Does not own GitHub API calls or PR/issue tools (those belong in `github/`).
- Does not own outbound HTTP notification delivery (that belongs in `webhook/`).
