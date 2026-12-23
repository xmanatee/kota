# Apple Clients (macOS + iOS)

- Secrets belong in Keychain, not view state or committed files.
- If the daemon is unreachable, clear live data and show an offline
  state instead of preserving stale runtime state.
- Daemon-backed screens use the Swift-native `ResourceStateOwner` and
  `ResourceStateShell`; keep interaction state such as chat streaming, form
  editing, action confirmation, and voice capture in its domain owner.
- Do not add Swift Package dependencies without a strong reason. The
  apps are intentionally minimal.
- Voice goes through the daemon's `/voice/transcribe` and
  `/voice/synthesize` routes. Never import a TTS or STT vendor SDK in the app.
- The shared module never imports `AppKit` or `UIKit`. Platform-
  specific affordances (NSOpenPanel, NSWorkspace, UIApplication,
  terminate) are routed through the `PlatformAffordances` protocol declared in
  `Sources/KotaShared/PlatformAffordances.swift`.
- Each shell file is wrapped in `#if os(macOS)` / `#if os(iOS)` so the
  opposite platform's executable target still compiles cleanly when
  `xcodebuild` against the package builds every scheme.
- `Sources/KotaShared/Daemon/` contains only wire contracts for
  native responsibilities: identity and health, shared UI/SSE,
  chat/voice, slash commands, and session termination. Operator capabilities
  such as setup, workflows, knowledge, memory, and task control are rendered and
  executed exclusively through `ui.surface.v1`; do not add direct Apple routes
  for them.
