# Voice Whisper Local Module

- Operators install whisper.cpp and a GGML model themselves. The module
  never downloads binaries or models.
- Missing or unreadable `binaryPath` / `modelPath` leaves the provider
  inactive with a warning. Local STT is never a required dependency.
