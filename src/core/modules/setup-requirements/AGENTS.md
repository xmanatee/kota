# Setup Requirements

- Keep `../setup-requirements.ts` as the public export surface.
- Do not add module-specific setup behavior here; modules own their own
  requirement declarations and capability probes.
