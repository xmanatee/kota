# Module Testing

- Load modules through the production loader in the narrowest applicable mode,
  then call their public tool, route, command, event, or lifecycle surface.
- Keep test utilities to narrow adapters for typed external ports. Lifecycle
  coverage uses the production `ModuleLoader`; never introduce a second loader.
