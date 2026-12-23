# Util

- Keep lightweight legacy schema checks separate from explicit dialect validation.
  Network schema references are never fetched implicitly. Synchronous dialect
  compilation and validation need execution deadlines: serialized schema size
  does not bound reference expansion or regular-expression work.
