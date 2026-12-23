# System Module

- This is the canonical home for clipboard, image-viewing, environment-discovery, and SQLite tools. Do not add these to `src/core/tools/`.
- Image-observation tools use `detail: "resized" | "original"` for fidelity.
  `resized` stays the default; `original` must return original bytes or fail
  when the declared safety limit is exceeded.
- Does not own shell execution, code REPL, or file I/O — those belong in `execution/` and `filesystem/`.
