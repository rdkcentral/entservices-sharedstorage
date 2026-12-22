# Proposal

## Why

The `org.rdk.SharedStorage` Thunder plugin has no OpenSpec specification. Its behavior (scope routing to PersistentStore/CloudStore, DEVICE-only inspector/limit APIs, lifecycle, configuration) lives only in code and a generated API doc.

## What Changes

- Add a single capability spec describing the externally observable behavior of the SharedStorage plugin, derived from the implementation, with `SharedStorage.md` as the API reference.
- No code changes.

## Capabilities

### New Capabilities
- `shared-storage`: JSON-RPC API (ISharedStorage, ISharedStorageInspector, ISharedStorageLimit, ISharedStorageCache), `onValueChanged` event, scope routing, error/result semantics, lifecycle and dependencies, and plugin configuration.

### Modified Capabilities

## Impact

- Documentation only: adds `openspec/specs/shared-storage/spec.md` once the change is synced or archived.
- Known `SharedStorage.md` vs code mismatches are recorded in the spec per the code behavior and are not fixed here.
