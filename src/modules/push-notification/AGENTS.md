# Push-Notification Module

- The push payload deliberately does not embed the digest body itself — the
  shared surface graph refreshes from the daemon when opened, which
  keeps the push under Expo's 4 KB limit and keeps the digest body in one
  source of truth.
- Quiet-hours suppression lives upstream in the runtime's notification gate;
  the push module only sees events that are meant to be delivered.
- Expo deliveries are intentionally fire-and-forget. SSE is the
  authoritative real-time path for clients with the app open; a missed push
  is recovered by SSE on next reconnect. Each emission of
  `workflow.daily.digest` or `workflow.attention.digest` produces one fan-out;
  no debounce, no retry queue, no persistence beyond the existing tokens
  file.
- The push payload is operator-facing only — neither the body nor the
  data field is exposed to autonomy agents.
