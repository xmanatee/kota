# Clients

- Each platform has one client wrapper that owns discovery, authentication,
  transport, decoding, error normalization, and event-stream lifecycle. Views
  depend on domain operations and view state, not route strings.
- Native shells own platform presentation and affordances. Shared product
  behavior belongs in the daemon contract, not in copied screen logic.
- A missing product capability is resolved by changing the owning daemon
  contract and affected clients as one coherent slice; directory boundaries do
  not force separate task or migration surfaces.
- The daemon owns one versioned machine-readable contract for structural wire
  shapes. Generate language bindings from that source. Do not hand-copy route
  catalogs, discriminated unions, or canonical payload trees between clients.

Clients must:

- discover capability readiness and make unavailable actions understandable;
- derive daemon URLs and workflow choices from daemon responses rather than
  hardcoded deployment assumptions;
- normalize typed errors consistently without exposing credentials; and
- own one reconnecting event transport per connection rather than per screen.

## Platform ownership

- `apple/` owns native macOS and iOS shells and their shared Swift code.
- `mobile/` owns shared React Native behavior and Android parity. It does not
  create a second independent iOS product contract.

## Verification ownership

Retain platform navigation, accessibility, interaction, trust, confirmation,
rendering, and transport boundaries. Shared resource transitions and generated
wire shapes are proved at their owner; do not repeat their matrices per screen
or enumerate fixture catalogs. Client composition journeys keep production
providers, navigation, and transport, with doubles only at network and device
ports. Pure view construction is compiler proof, not rendered evidence.
