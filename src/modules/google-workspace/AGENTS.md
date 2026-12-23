# Google Workspace Module

- Gmail replies select a parent and thread through `gmail_get_message`, then
  pass that selection, exact subject and explicit recipients to `gmail_send`.
  Re-fetch parent metadata after approval; derive RFC identity only from the
  provider, and never infer reply-all. Uncertain send results require mailbox
  inspection before retrying; sending is not idempotent.
- Calendar creates require a caller-chosen random operation UUID before approval.
  Preserve it and the original parameters for recovery; a new meeting uses a new
  UUID even when its details match. `calendar_check_event` checks provider truth
  without writing, including after a redacted queued-approval result.
- Calendar operation fingerprints use the existing scope-owned idempotency store
  with retained intent, not cached results. Never expire these bindings into
  fresh work. A collision or matching title/time is not confirmation.
- Credentials are never logged or included in error messages.
- Gmail tools and Google-shaped inbound messages share the typed body decoder in
  `gmail-message.ts`; consumers own presentation. Bound parsing and
  output, and disclose partial content instead of implying a complete read.
- Gmail, Drive and Calendar listings share bounded traversal in `listing.ts`.
  Service adapters own page decoding and domain meaning; incomplete retrieval
  must retain prior items.
- Drive reads resolve shortcuts with current target metadata; shortcut MIME hints
  are not read authority. Pass target resource keys only through authenticated
  request headers. Keys and provider error bodies must not appear in read
  diagnostics. Unsupported targets do not fall back to binary downloads or
  permission changes.
- Only provider `self` identifies the selected calendar's attendee; never infer
  it from an email or another guest's response. Retrieval completeness
  describes the event list, not everyone's availability.
- Sparse cancellations do not imply a known organizer or authorize inferred
  occurrence times.
- Gmail and Calendar inbound routes only normalize Google source metadata,
  actor trust, and content into `inbound.signal.received`. The shared
  inbound-signals dispatcher decides source eligibility and workflow routing;
  downstream workflows own task capture, replies, owner questions, retries,
  audit, and no-op decisions after routing.
