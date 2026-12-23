# Slack Channel Module

- Interactive input is default-deny. Messages must be direct messages from a
  configured `allowedUserIds` member in the configured `workspaceId`, and
  callbacks must match that workspace and user policy before any action runs.
  Inbound-signal actor trust is separate downstream metadata, not admission.
- The shared inbound-signals dispatcher decides source eligibility and workflow
  routing for prefix-configured automation messages; Slack does not decide what
  the signal means.
- First-class slash commands match the Telegram channel's surface: one-shot
  calls that bypass the per-user session, route through the matching
  `KotaClient` namespace, and reuse the same module-owned plain-text renderers
  Telegram uses, so a Slack reply matches the Telegram reply byte-for-byte for
  the same envelope.
- Read, capture, retract and answer commands delegate validation, request
  defaults and reply text to each domain's `commands.ts`, using the selected
  scope client. Slack retains parsing, admission, output limits and delivery.
- Does not own the one-way Slack webhook notification path (that lives in `../slack/`).
- Does not add HTTP routes — all inbound traffic comes through Socket Mode WebSocket.

## Slack App Setup

Create a Slack App (api.slack.com/apps > Create New App > From Scratch).

Configure bot messaging scopes, enable Socket Mode with an app-level token,
subscribe to DM events, and enable interactivity. Configure `workspaceId` and
at least one `allowedUserIds` entry for interactive access. Socket Mode handles
the endpoint; install the app to the workspace and keep tokens in the shared
secret store through `$SLACK_BOT_TOKEN` and `$SLACK_APP_TOKEN` config references.

## Verification ownership

Bot delivery fixtures use real sessions, module loaders and scoped stores with
controlled model and HTTP responses. Assert incoming identity, scoped delivery
and denied routing; shared session continuity journeys own restart persistence.
Do not replace AgentSession or its transports with constructor spies.

Command tests exercise the production dispatcher through its narrow client ports.
Keep Socket Mode scenarios for workspace/user admission, callback binding, session
routing and connection behavior. Result variants and plain-text domain rendering
belong to the corresponding client module; shared HTTP retries belong to
`notification`. Do not start a socket/session fixture for each command result.
