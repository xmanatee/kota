# Thin-Client Contract Conformance

- Authored vectors exist only for behavior the structural contract cannot
  express, such as cross-field rules, version handling, ordering, redaction,
  and shared operator meaning.
- A malformed example is added only when it protects a meaningful boundary
  decision. Unknown-field policy belongs in the versioned decoder contract,
  not in a mandatory negative arm for every enum.
- Render examples test stable product meaning. They do not freeze incidental
  wording, score formatting, private view layout, or copied files across every
  platform.
