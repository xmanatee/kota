# Secrets Module

- The `get_secret` agent tool injects secrets into a live session- and scope-local execution environment, returns a placeholder to the LLM, and erases the overlay at session teardown.
- The scope-store registry and provider chain live in `src/core/config/secrets.ts`.
