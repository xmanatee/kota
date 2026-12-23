# Mobile Client

- Secrets use the OS secure store.
- Do not copy conformance decoders, fixture catalogs, or source files into the
  mobile tree.
- Use centralized polling only where the platform requires it.
- Common resource requests use the shared discriminated lifecycle and one
  native presentation owner. Screens contribute resource-specific copy,
  navigation, and device affordances rather than reimplementing transitions.
- Navigation and push deep links consume typed daemon payloads. Test navigation
  outcomes at the reducer/router boundary rather than freezing payload tables.
- Platform-specific capture, playback, notifications, and secure storage stay
  behind narrow native ports. Vendor model or speech SDKs do not belong in the
  client.
