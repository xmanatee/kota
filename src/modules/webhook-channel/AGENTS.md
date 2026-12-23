# Webhook Channel Module

- Separate from the outbound `webhook` notification module.
- Keep source continuity here, while workflow and domain lifecycle decisions
  stay downstream.
- Handler tests supply only configuration, event/log and agent-session ports.
  Share the request/response boundary fixture across parsing and source-routing
  scenarios; module contribution checks use the production loader.
