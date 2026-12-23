# Daemon Ops Module

- Service integration should stay user-level and directory-scoped. Do not require elevated
  privileges or create global machine state.
- A supervised restart does not rebuild an installed binary. Failed activation
  parks the supervisor, including after service relaunch. Changed executable
  code or an explicit `daemon start --retry-activation` after a successful
  project readiness probe permits another attempt. Documentation-only changes
  and ordinary service restarts do not unlock a failed target.
- This module contributes the status, scope, inbox, and continuity UI surfaces; capability modules own
  their sources. Never register demo/fixture surfaces in production.
- Command modules that need a short agent judgment use
  `client.sessions.runOneShot()`; they never call the runtime-only
  `ModuleContext.createSession()` capability. Do not embed mode-change flow
  into any other subcommand (e.g. approval resolution) — mode is a
  session-level control.
- Local lifecycle operations authenticate the published control identity and
  confirm its pid before signaling.

## Directory Scopes

Project dependency setup uses `workflow.preparation` in the selected scope's
trusted `.kota/config.json`. Egress is disabled unless the operator
explicitly configures `allowedEgressHosts`. Lifecycle-script and supply-chain
decisions remain with the project package manager policy.

For a standalone KOTA source checkout, use `["node", "scripts/check-dependencies.mjs"]` as the check and
pnpm install with `--frozen-lockfile --ignore-scripts --store-dir node_modules/.store`
as the command, keeping its writable cache inside the declared output. Include
`package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, and the readiness script
as inputs and
`node_modules` as the output. Add `--offline` when the run package cache is
prepared; otherwise authorize the required registry hosts explicitly. A missing
native binding is a setup failure: copied pnpm installations can be recreated
when store locations change, so copying does not establish native-build readiness.
Prepare the reviewed native build under the
existing pnpm policy. Agents never receive write access to host packages.

The existing integration journal owns interrupted output replacement; do not
edit daemon state or discard the retained writer to retry preparation. Use the
maintained `pnpm kota` entrypoint so an early tsx preload cannot strand
recovery.

The `kota scope` operator command and `?scopeId=` selector address
directory-backed scopes through the same owner. Do not reinvent selection per
command.

- Other CLIs that need to render a scope selector consume
  `client.scopes.list()`; do not call `getScopeRegistryProjection()` and
  `/scopes/active` separately just to splice them client-side.
- Cross-scope operations are an explicit opt-in (e.g.
  `events tail --all-scopes`) — never the default. New operator
  surfaces should follow the same shape rather than introducing a
  parallel "all scopes" or per-scope flag set.
- `drain` closes admission before `remove` stops hosting;
  removal never deletes the directory.
- Single-scope setups never render a selector. The presence threshold
  in `daemon-ops` views (e.g. the `Active scope` line in `kota
  status`) is "registry hosts more than one scope," so KOTA-on-itself
  remains a one-line experience.

## Presentation Boundaries

- The dashboard owns visual layout. The daemon core must not draw decorative
  rules, frames, or aligned columns in its log output. Anything emitted via
  `DaemonLogger` shows up inside the dashboard's activity section, so a
  `────` rule from core would render as a second nested frame.
- Stat grids must compute column widths from the widest entry in each column
  with at least two spaces of gap between value and the next label. Fixed
  `padEnd(N)` is forbidden for stat values, since cost/count growth silently
  collides values with the next label.
- Color marks state changes; counts and labels stay plain so terminal width
  calculation and non-TTY output remain reliable.
