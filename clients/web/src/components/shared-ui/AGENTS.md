# Shared UI Renderer

- The daemon-generated `ui.surface.v1` graph owns navigation, availability,
  forms, confirmations, effects, and action semantics. Components here own
  browser layout, accessibility, and responsive behavior only.
- Execute actions through `/ui/actions/execute` and refresh the shared bundle;
  do not call capability-specific routes from view code.
- Keep specialized presentation keyed to typed node kinds, never surface ids
  or module names.
