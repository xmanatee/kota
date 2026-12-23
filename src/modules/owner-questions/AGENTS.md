# Owner-Questions Module

The queue state and review gate live in `src/core/daemon/` as shared runtime
primitives. This module is the operator surface.

Workflow-authored dismissals use their owning workflow's synchronous successful
finalization hook and the queue's pending-only dismissal API. They retain the
question revision they observed, preserve newer or terminal owner responses,
and stage notification events through the run's transactional publication API.

Every answer surface — `kota owner-question answer/dismiss` (CLI/HTTP),
inline-keyboard buttons in Telegram, and free-form Telegram chat replies
that target the delivered owner-question message — calls the same
`OwnerQuestionQueue.answer(id, text, source)` API. New surfaces should pick
a distinct source label rather than reusing or aliasing an existing one
so answer-source attribution stays usable.
