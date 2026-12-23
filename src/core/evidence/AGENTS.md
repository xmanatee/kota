# Evidence Policy

- Storage and API code should call the typed policy helpers instead of adding
  local sensitive-key regexes or target-specific redaction rules.
- Keep module setup manifests and scope policy as inputs. Do not duplicate
  module-owned requirement declarations here.
