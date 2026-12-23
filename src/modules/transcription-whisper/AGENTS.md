# Whisper Transcription Module

- Opt-in only. Operators install the module and provide credentials under
  `modules.transcription-whisper`; nothing registers a default provider.
- Owns semantic retry behaviour while the shared outbound HTTP boundary owns
  request timeout and network policy.
