# Anchored Filesystem I/O

Callers own authorization, allowed directories, filename selection, content
formats, and domain transitions.

- Directory traversal and leaf operations stay in the isolated helper process.
  Preserve no-follow opens, directory identity checks, and working-directory
  anchoring together; pathname validation alone is not a replacement.
- An anchored directory can be renamed during an operation. Leaf operations
  remain attached to that directory, not a replacement at its former pathname.
  This is not an atomic beneath-root guarantee against relocation of that inode.
- Reads carry verified metadata snapshots; conditional writes and removals
  compare those snapshots before mutation. These are optimistic checks, not
  atomic compare-and-swap against other writers.
- Cross-directory moves install then remove, with snapshot-checked compensation.
  They are not atomic transactions; failed cleanup may retain a temporary or
  quarantined entry rather than remove an entry whose identity is uncertain.
- Retain the source-embedded subprocess while Node lacks the required relative
  directory-descriptor operations. Unsupported no-follow platforms fail closed.
- Daemon record and configuration stores retain their own stricter ownership,
  permissions, and lifecycle contracts; do not merge them by weakening those rules.
- Safety tests belong here for shared mechanics and beside domain callers for
  distinct semantic entry points. Do not duplicate the helper in callers.

## Private publication

`publishPrivateFile` is the stricter credential-writing boundary. It does not
reuse relocatable anchored mutations. The Linux helper walks from `/` without
following symlinks and requires administrator-owned, non-writable ancestors above
the destination directory. This prevents unprivileged writers from moving that
directory or its root; privileged host administrators remain trusted.

Changed-target snapshot checks catch intervening edits but are not atomic
compare-and-swap: a final racing leaf replacement is replaced as an entry, never
dereferenced. Callers requiring conditional updates must not treat this API as a
transaction or optimistic lock. The helper receives content over stdin and
returns only redacted status.
