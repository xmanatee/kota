# PR Reviewer Workflow

- Branch names are PR coordinates, never task identity or ownership evidence.
- The review is advisory — it does not gate or auto-merge the PR.
- Keep the review agent passive: it drafts structured output only. The workflow
  validates/bounds the body, gates approval, and posts through `github_comment`.
- Workflow-owned GitHub reads supply a bounded raw diff as untrusted agent input.
  Unavailable or stale evidence skips review.
- Requires the GitHub module to be configured with a token that has PR comment permissions.
