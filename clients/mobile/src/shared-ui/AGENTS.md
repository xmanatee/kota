# Android Shared UI Renderer

- Derive navigation, availability, forms, confirmations, effects, and action
  semantics from the daemon-generated `ui.surface.v1` graph. Presentation and
  device affordances remain local.
- Execute every action through the central daemon context and
  `/ui/actions/execute`; do not call capability-specific routes from components.
- Key specialization to typed node or link kinds, never module names or surface
  ids.
