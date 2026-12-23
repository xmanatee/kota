# CLI Module

- The navigator reads and mutates runtime state exclusively through the
  `KotaClient` contract on `ModuleContext.client`. It must not import core
  module services, read `.kota/` files directly, or open its own daemon
  socket.
- Failures from the contract surface in-place. The navigator never falls
  back to a private local path when the daemon is reachable.
- Output flows through the `rendering` module's primitives and shared
  `TerminalTransport`. No bare `console.log` for operator-facing output;
  reserve `process.stderr` for diagnostic banners.
- Composition stays in typed TypeScript. Do not add a screen DSL or a
  template engine; new screens are functions over `RenderNode`.
- Backend nouns stay inside contributed surfaces instead of becoming a
  second CLI-only navigation model.
- Secrets values are never rendered. The screen lists names and sources
  only; the only mutation is removal.
