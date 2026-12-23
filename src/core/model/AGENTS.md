# Model

- Implementations (Anthropic SDK, OpenAI-compatible) live in
  `src/modules/model-clients/`. Avoid adding provider-specific implementation
  here; extend the registry through the module instead.
- `preset.ts` is the single shipped registry of presets. `authEnv: []` means
  the harness authenticates through its own local login state and its adapter
  readiness must expose a non-network auth probe. New model ids land here when
  a vendor releases a tier; do not duplicate the mapping at consumer sites.
- Unknown operator model ids need an explicit `modelOutputTokenLimits` entry
  instead of a fallback literal.
- Consumers should query the active preset via
  `mergePresetTiers(preset, overrides)` instead of importing
  `DEFAULT_MODEL_TIERS` directly.
