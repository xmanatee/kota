# Modules Runtime

Runtime-loaded declarations are decoded by `assertModuleDefinition` before
dependency sorting or lifecycle work. Keep top-level declaration shape there;
capability-specific validators own the contents of declared contributions.
Event schemas are decoded by the event contract, and module client factory
results are decoded from generated namespace and method descriptors before the
host consumes them; do not duplicate either shape in the loader.

@module-context.md

## Lifecycle Modes

- Long-lived `"runtime"` hosts use `loadRuntimeModules`, bind the host
  `EventBus`, clean owned listeners on every exit path, and let sessions borrow
  host state.
- Every loader host owns a complete lifecycle. Metadata-only commands loaders
  must unload after taking their snapshot, including failure paths; callers do
  not retain a loader merely to keep declarative contributions registered.
