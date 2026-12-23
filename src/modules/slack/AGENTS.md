# Slack Module

- No OAuth app or bot token required; only a Slack Incoming Webhook URL.
- Does not own inbound Slack interactions or slash commands.
- Does not own retry logic (that lives in the `notification` module).
