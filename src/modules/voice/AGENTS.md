# Voice Module

Every client that wants voice — CLI, web, native macOS, mobile, Telegram,
etc. — reaches it through the daemon's control API, not through a per-client
audio pipeline.

- STT reuses the `transcription` protocol. Any registered
  `TranscriptionProvider` (cloud Whisper, local Whisper, custom) serves
  both Telegram channel voice notes and voice-module clients.
- Providers opt in. A missing opt-in provider never breaks module load.
- Transport-neutral. Clients hit JSON endpoints with base64-encoded
  audio. No client owns vendor calls, credential handling, or audio
  format negotiation.
- Realtime voice lifecycle. Future streaming voice transports (WebRTC,
  telephony, native live microphone sessions, huddles) must route audio,
  partial/final transcripts, assistant audio, interruptions, completion,
  and terminal errors through the module-owned realtime session protocol
  and state machine. Do not create a per-surface audio lifecycle.

## Failure codes

Every client sees the same failure shape at the boundary. Mirror this shape
exactly in any new client surface.

Clients may extend the `code` field with platform-natural failure codes that
do not exist on the daemon side: e.g., `stt-mic-denied`, `stt-empty-recording`,
`stt-empty-transcript`, `stt-request-failed`, `tts-playback-failed`,
`stt-unsupported` (web only), `daemon-offline` (macOS only). New
clients should adopt the matching code from this list rather than minting
synonyms; bring a new code only when no existing one fits the platform
condition.

## Injection-defense parity

Transcribed voice becomes a user turn at each client just like typed text
— not tool output. The `injection-defense` middleware screens tool
output, so it does not re-wrap user voice transcripts. This keeps voice
input on the same footing as typed input: the same autonomy-mode rails
and the same content provenance apply to both paths. If a future client
ever feeds raw voice transcripts back into agent context as tool
output, screen it at that ingestion point, not retroactively inside the
voice module.
