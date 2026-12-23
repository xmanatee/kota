# Voice OpenAI TTS Module

- Requires `modules.voice-openai-tts.apiKey`. Absence leaves the provider
  inactive with a warning — never a silent default.
- Owns semantic retry on transient upstream failures; the shared outbound HTTP
  boundary owns request timeout and network policy.
