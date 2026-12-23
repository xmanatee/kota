# Jira Module

- Uses Jira REST API v3 (`/rest/api/3/`) with Basic auth; no npm dependencies.
- Cloud only; no Jira Data Center support.
- Cache state changes only after Jira acknowledges the transition or issue
  creation; unsupported task fields fail explicitly.
- Transition names in config must match exactly the workflow transition names in your Jira project.
