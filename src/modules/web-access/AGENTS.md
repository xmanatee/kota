# Web Access Module

- `web_fetch` and `http_request` treat `save_to` as a scope-local
  filesystem write. The same save-path resolver supplies execution and registered
  mutation targets, so agent and scope write roots also constrain downloads.
- Web-access runners select the shared outbound HTTP transport's
  `public-untrusted` profile, which rejects loopback/private-network targets and
  pins DNS again at connection time. Configured search providers select their
  configured-provider origin explicitly. Keep response rendering and save-path
  behavior here; transport policy belongs in `src/core/outbound-http/`.
- Extract from the complete bounded response before
  truncating readable output; a raw HTML prefix can contain only layout markup.
  Metadata, empty bodies, and binary download notices do not establish readable
  source content. Return tool errors for unavailable extraction so consumers retain
  failure evidence instead of treating it as an upstream content change.

## Verification

Exercise HTTP runners through the typed dispatcher port with real responses
and disposable scope files. DNS pinning and transport policy stay with their
core owner. Extraction checks observe final Markdown and page metadata;
placeholder indices and intermediate conversion phases are not contracts.
