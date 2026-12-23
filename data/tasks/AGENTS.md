# Tasks

## Task contract

- The filename (without `.md`) is the task id.
- The first level-one heading is the title.
- Active frontmatter contains `status: open` or `status: blocked`, a `priority`
  from `p0` through `p3`, and an optional `depends_on` list.
- Archived frontmatter contains only `status: done` or `status: dropped`.
- Use `depends_on` for hard task predecessors. A task waiting on dependencies
  remains `open`; do not duplicate dependency waits as blocked preconditions.
- `blocked` is reserved for a concrete external precondition described in a
  `## Blocked on` section, such as an owner decision, an unavailable local
  capability, or operator-controlled evidence.
- Preserve owner wording, observed evidence, research provenance, and urgency
  in the body.

## Queue rules

- Before creating a task, scan active tasks and related inbox items for overlap.
- Related task edits belong in one change. Move terminal files to `archive/`
  and keep their status aligned.
- Do not restore tracking anchors or a separate backlog. If an initiative is
  decomposed, archive or drop its tracking task and let its child tasks carry
  the work.
- Before publishing task-data changes, run the task validator.
