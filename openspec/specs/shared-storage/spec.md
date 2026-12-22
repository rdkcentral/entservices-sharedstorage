# shared-storage Specification

## Purpose

Defines the externally observable behavior of the `org.rdk.SharedStorage` Thunder plugin: a JSON-RPC facade that stores key-value data per scope (device or account) by delegating to the PersistentStore and CloudStore plugins.

## Overview

The `org.rdk.SharedStorage` plugin exposes four interfaces over Thunder JSON-RPC: ISharedStorage (set/get/delete and the `onValueChanged` event), ISharedStorageInspector (keys, namespaces, sizes), ISharedStorageLimit (per-namespace limits) and ISharedStorageCache (cache flush).

## Description

The plugin does not store data itself. The `device` scope is served by `org.rdk.PersistentStore` and the `account` scope by `org.rdk.CloudStore`. Inspector and limit operations are available for the `device` scope only, and cache flush applies to PersistentStore only. API reference: `SharedStorage.md`; where it differs from the implementation, this spec follows the implementation (see Open Queries).

## Requirements

### Requirement: Plugin identity and configuration
The plugin SHALL be registered with callsign `org.rdk.SharedStorage` and SHALL be activated only after the `Platform` precondition is met. Its startup order SHALL default to 51 and be overridable at build time, and its execution mode SHALL default to `Off` and be overridable at build time.

#### Scenario: Default configuration
- **WHEN** the plugin is built with no overrides
- **THEN** the callsign is `org.rdk.SharedStorage`, the precondition is `Platform`, the startup order is 51 and the mode is `Off`

#### Scenario: Build-time override
- **WHEN** the startup order or mode is set at build time
- **THEN** the generated plugin configuration uses the supplied values

### Requirement: Scope selection and routing
Every storage operation that takes a `scope` SHALL accept only `device` or `account`. The `device` scope SHALL be served by `org.rdk.PersistentStore` and the `account` scope SHALL be served by `org.rdk.CloudStore`.

#### Scenario: Device scope
- **WHEN** a client calls `setValue` with scope `device`
- **THEN** the value is stored through `org.rdk.PersistentStore`

#### Scenario: Account scope
- **WHEN** a client calls `getValue` with scope `account`
- **THEN** the value is read through `org.rdk.CloudStore`

#### Scenario: Backing store not available
- **WHEN** a client calls `setValue`, `getValue`, `deleteKey` or `deleteNamespace` and the store for the requested scope was not found at configuration time
- **THEN** the call fails with a not-supported error and `success` is false

### Requirement: Set a value
`setValue` SHALL create or update the value of `key` in `namespace` for the given scope, with an optional `ttl` in seconds after which the entry expires. It SHALL return `success` true only when the backing store accepted the write.

#### Scenario: Value stored
- **WHEN** a client calls `setValue` with scope `device`, namespace `application`, key `language`, value `en-US` and ttl 3580
- **THEN** the response is `{"success": true}`

#### Scenario: Backing store rejects the write
- **WHEN** the backing store returns an error for `setValue`
- **THEN** the call fails with that error and `success` is false

### Requirement: Get a value
`getValue` SHALL return the stored `value` for `key` in `namespace` together with the remaining `ttl` (when the entry has one) and `success` true. When the key cannot be read, it SHALL return an error and `success` false.

#### Scenario: Existing key
- **WHEN** a client calls `getValue` for an existing key with ttl remaining
- **THEN** the response contains `value`, `ttl` and `success` true

#### Scenario: Missing key
- **WHEN** a client calls `getValue` for a key that does not exist
- **THEN** the backing store error is returned and `success` is false

### Requirement: Delete a key or namespace
`deleteKey` SHALL remove one key and its value from a namespace. `deleteNamespace` SHALL remove a namespace and every key it contains. Both SHALL return `success` true only when the backing store confirmed the removal.

#### Scenario: Key deleted
- **WHEN** a client calls `deleteKey` for an existing key
- **THEN** the response is `{"success": true}`

#### Scenario: Namespace deleted
- **WHEN** a client calls `deleteNamespace` for an existing namespace
- **THEN** the namespace and all its keys are removed and the response is `{"success": true}`

### Requirement: Value change notification
The plugin SHALL emit the `onValueChanged` event to registered JSON-RPC clients with `scope`, `namespace`, `key` and `value` whenever the PersistentStore or CloudStore plugin reports a value change.

#### Scenario: Change through setValue
- **WHEN** a client subscribes to `onValueChanged` and another client calls `setValue` successfully
- **THEN** the subscriber receives `onValueChanged` with the scope, namespace, key and new value

#### Scenario: Change originating in the backing store
- **WHEN** the CloudStore plugin reports a changed value
- **THEN** subscribers receive `onValueChanged` with the account scope

### Requirement: List keys and namespaces
`getKeys` SHALL return the list of keys in a namespace, and `getNamespaces` SHALL return the list of namespaces, each with `success` true. Both SHALL be supported for the `device` scope only.

#### Scenario: Device scope keys
- **WHEN** a client calls `getKeys` with scope `device` and namespace `application`
- **THEN** the response contains `keys` and `success` true

#### Scenario: Account scope unsupported
- **WHEN** a client calls `getKeys` or `getNamespaces` with scope `account`
- **THEN** the call fails with a not-supported error and `success` is false

### Requirement: Namespace storage sizes
`getStorageSizes` SHALL return a `storageList` with one entry per namespace holding its name (`ns`) and size (`size`), with `success` true. It SHALL be supported for the `device` scope only.

#### Scenario: Device scope sizes
- **WHEN** a client calls `getStorageSizes` with scope `device`
- **THEN** the response contains `storageList` and `success` true

#### Scenario: Account scope unsupported
- **WHEN** a client calls `getStorageSizes` with scope `account`
- **THEN** the call fails with a not-supported error and `success` is false

### Requirement: Namespace storage limits
`setNamespaceStorageLimit` SHALL set the maximum size in bytes of a namespace and return `success` true on acceptance. `getNamespaceStorageLimit` SHALL return the current limit in bytes. Both SHALL be supported for the `device` scope only.

#### Scenario: Set and get limit
- **WHEN** a client sets a limit of 1024 for namespace `application` in scope `device` and then reads it
- **THEN** `setNamespaceStorageLimit` returns `success` true and `getNamespaceStorageLimit` returns 1024

#### Scenario: Account scope unsupported
- **WHEN** a client calls either limit method with scope `account`
- **THEN** the call fails with a not-supported error

#### Scenario: Backing store unavailable
- **WHEN** a client calls either limit method with scope `device` and PersistentStore was not found at configuration time
- **THEN** the call fails with a general error

### Requirement: Flush cache
`flushCache` SHALL take no parameters and ask PersistentStore to write all pending cached entries to persistent storage. It SHALL return a null result on success and an error otherwise. It SHALL NOT affect the `account` scope.

#### Scenario: Cache flushed
- **WHEN** a client calls `flushCache` and PersistentStore flushes successfully
- **THEN** the result is null

#### Scenario: Backing store unavailable
- **WHEN** a client calls `flushCache` and PersistentStore was not found at configuration time
- **THEN** the call fails with a general error

### Requirement: Backing store discovery
At activation the plugin SHALL look up `org.rdk.PersistentStore` and `org.rdk.CloudStore` by callsign and subscribe to their change notifications. A missing store SHALL NOT prevent activation; it SHALL only make operations that need it fail.

#### Scenario: CloudStore not active
- **WHEN** the plugin activates while `org.rdk.CloudStore` is not available
- **THEN** activation succeeds, `device` scope operations work and `account` scope operations fail

### Requirement: Activation failure reporting
Activation SHALL fail with a non-empty error message when the implementation cannot be created, cannot be configured, or does not provide the inspector, limit or cache interfaces. A failed activation SHALL NOT leave the plugin reported as active.

#### Scenario: Implementation cannot be created
- **WHEN** the plugin implementation library fails to load
- **THEN** activation fails with the message "Couldn't create _store2 implementation instance"

#### Scenario: Normal activation
- **WHEN** all interfaces are available
- **THEN** activation succeeds and every documented method is callable over JSON-RPC

### Requirement: Deactivation on implementation failure
When the implementation runs out of process and its connection is lost, the plugin SHALL deactivate itself with a failure reason. On normal deactivation it SHALL unregister all JSON-RPC methods and release the implementation.

#### Scenario: Out-of-process crash
- **WHEN** the implementation process terminates unexpectedly
- **THEN** the plugin is deactivated with reason failure

#### Scenario: Normal deactivation
- **WHEN** the plugin is deactivated by the controller
- **THEN** its JSON-RPC methods are no longer available

## Architecture / Design

High-level architecture: two modules (components) built from `plugin/`, layered on top of two existing Thunder plugins.

- A plugin front end (`SharedStorage`, `plugin/SharedStorage.cpp` and `plugin/SharedStorage.h`) registers the JSON-RPC methods and forwards the `onValueChanged` event.
- An implementation library (`SharedStorageImplementation`, `plugin/SharedStorageImplementation.cpp` and `plugin/SharedStorageImplementation.h`) runs in the mode set by `PLUGIN_SHAREDSTORAGE_MODE` and implements all four interfaces.
- Build and runtime wiring: `plugin/CMakeLists.txt`, `plugin/SharedStorage.config`, `plugin/SharedStorage.conf.in`, `plugin/Module.cpp`, `plugin/Module.h`.
- The implementation resolves `org.rdk.PersistentStore` (IStore2, IStoreInspector, IStoreLimit, IStoreCache) and `org.rdk.CloudStore` (IStore2) by callsign during configuration.
- Store change notifications are queued to the worker pool and delivered to registered notification sinks.

```
JSON-RPC client
      |
      v
+------------------+     +--------------------------+
| SharedStorage    |---->| SharedStorageImpl        |
| (JSON-RPC front) |     |                          |
+------------------+     +--------------------------+
                           | device scope   | account scope
                           v                v
                 org.rdk.PersistentStore   org.rdk.CloudStore
```

## External Interfaces

| Interface | Methods / events |
| :-------- | :-------- |
| ISharedStorage | `setValue`, `getValue`, `deleteKey`, `deleteNamespace`, event `onValueChanged` |
| ISharedStorageInspector | `getKeys`, `getNamespaces`, `getStorageSizes` |
| ISharedStorageLimit | `setNamespaceStorageLimit`, `getNamespaceStorageLimit` |
| ISharedStorageCache | `flushCache` |

All methods are called as `org.rdk.SharedStorage.<method>` over Thunder JSON-RPC. Parameters and examples are in `SharedStorage.md`.

## Performance

No numeric performance targets are defined for this plugin. Observed characteristics of the implementation:

- Storage calls are synchronous pass-through calls to PersistentStore or CloudStore; the plugin adds no caching of its own, so call latency is that of the backing store (an account scope call goes to CloudStore).
- `onValueChanged` is delivered asynchronously: each store notification is submitted to the Thunder worker pool and then forwarded to registered sinks.
- Creation of the implementation uses the Thunder RPC communication timeout.
- `flushCache` is the only operation that forces PersistentStore cache contents to be written out.
- No performance test or benchmark exists in this repository; the L2 tests check functional results only. Targets for latency and throughput are listed in Open Queries.

## Security

Security analysis based on a review of the current implementation. No dedicated security requirement is defined by the plugin.

- Access control: the plugin performs no per-caller, per-namespace or per-scope authorization. Any client that can reach the JSON-RPC endpoint can read, write and delete every namespace in both scopes. Authentication and authorization, if any, come from the Thunder framework configuration outside this plugin.
- Input validation: the plugin only restricts `scope` to `device` or `account`. Namespace, key, value and ttl are passed unchanged to the backing store, which is responsible for validation and for enforcing storage limits.
- Data exposure: the plugin logs the namespace, key and value of every change notification at info level, so stored values can appear in logs.
- Threat summary: unauthorized access to stored data, tampering with stored values, and leakage of values through logs. Mitigations in this plugin: scope is validated, `account` scope depends on CloudStore availability, and inspector and limit operations are restricted to the `device` scope.
- Validation: the L2 tests do not include security tests; no security audit result is recorded in this repository.

## Versioning & Compatibility

- Versioning scheme: the plugin registers a three-part version (major 1, minor 0, patch 1) in `plugin/SharedStorage.cpp`; the implementation registers 1.0. `SharedStorage.md` states 1.0.0.
- Method names, parameters and result shapes are defined by the interface headers in the `entservices-apis` repository.
- Compatibility: the JSON-RPC surface is addressed by callsign `org.rdk.SharedStorage` and the method names in External Interfaces. No backward or forward compatibility guarantee is documented in this repository.
- Migration: no migration or upgrade procedure is documented; the plugin keeps no data of its own, so stored data stays in PersistentStore and CloudStore across plugin upgrades.

## Conformance Testing & Validation

- L2 tests: `Tests/L2Tests/tests/SharedStorage_L2Test.cpp` (device and account scope over JSON-RPC and COM-RPC, with PersistentStore and CloudStore activated). They cover `setValue`, `getValue`, `deleteKey`, `deleteNamespace` for both scopes and `getKeys`, `getNamespaces`, `getStorageSizes`, namespace storage limits and `flushCache` for the device scope.
- L2 build: `Tests/L2Tests/CMakeLists.txt` adds the test file when `PLUGIN_SHAREDSTORAGE` is set.
- How to run: the `L2-tests` GitHub workflow (`.github/workflows/L2-tests.yml`, called from `.github/workflows/tests-trigger.yml`) builds and runs the L2 tests with gcc and coverage; `Tests/README.md` explains running the same workflow locally with `act`.
- Results: pass or fail of the workflow run is the validation result; no results are stored in this repository.
- L1 tests: `Tests/L1Tests/CMakeLists.txt` exists and names `tests/test_UtilsFile.cpp`, which is not present in this repository.

## Covered Code

- plugin/SharedStorage.cpp:
    - SharedStorage::Initialize
    - SharedStorage::Deinitialize
    - SharedStorage::Information
- plugin/SharedStorage.h:
    - SharedStorage::Store2Notification::OnValueChanged
    - SharedStorage::RemoteConnectionNotification::Deactivated
- plugin/SharedStorageImplementation.h:
    - SharedStorageImplementation::Configure
    - SharedStorageImplementation::Register
    - SharedStorageImplementation::Unregister
    - SharedStorageImplementation::getRemoteStoreObject
    - SharedStorageImplementation::ValueChanged
    - SharedStorageImplementation::dispatchEvent
    - SharedStorageImplementation::Dispatch
    - SharedStorageImplementation::Job::Create
    - SharedStorageImplementation::Job::Dispatch
    - SharedStorageImplementation::SetValue
    - SharedStorageImplementation::GetValue
    - SharedStorageImplementation::DeleteKey
    - SharedStorageImplementation::DeleteNamespace
    - SharedStorageImplementation::GetKeys
    - SharedStorageImplementation::GetNamespaces
    - SharedStorageImplementation::GetStorageSizes
    - SharedStorageImplementation::SetNamespaceStorageLimit
    - SharedStorageImplementation::GetNamespaceStorageLimit
    - SharedStorageImplementation::FlushCache
- plugin/SharedStorageImplementation.cpp:
    - SharedStorageImplementation::Configure
    - SharedStorageImplementation::Register
    - SharedStorageImplementation::Unregister
    - SharedStorageImplementation::getRemoteStoreObject
    - SharedStorageImplementation::ValueChanged
    - SharedStorageImplementation::dispatchEvent
    - SharedStorageImplementation::Dispatch
    - SharedStorageImplementation::SetValue
    - SharedStorageImplementation::GetValue
    - SharedStorageImplementation::DeleteKey
    - SharedStorageImplementation::DeleteNamespace
    - SharedStorageImplementation::GetKeys
    - SharedStorageImplementation::GetNamespaces
    - SharedStorageImplementation::GetStorageSizes
    - SharedStorageImplementation::SetNamespaceStorageLimit
    - SharedStorageImplementation::GetNamespaceStorageLimit
    - SharedStorageImplementation::FlushCache
- plugin/SharedStorage.config:
    - callsign, preconditions, startuporder, root configuration
- plugin/SharedStorage.conf.in:
    - callsign, precondition, startuporder, root configuration
- plugin/CMakeLists.txt:
    - PLUGIN_SHAREDSTORAGE_MODE, PLUGIN_SHAREDSTORAGE_STARTUPORDER
- Tests/L2Tests/tests/SharedStorage_L2Test.cpp:
    - SharedStorageNotificationHandler::OnValueChanged
    - SharedStorageNotificationHandler::WaitForRequestStatus
    - SharedStorage_L2test::CreateSharedStorageInterfaceObject
    - SharedStorage_L2test::WaitForRequestStatus
    - SharedStorage_L2test::onValueChanged
    - SharedStorage_L2testDeviceScope::CreateSharedStorageInterfaceObject
    - SharedStorage_L2testDeviceScope::WaitForRequestStatus
    - SharedStorage_L2testDeviceScope::onValueChanged

---

## Open Queries

- `getNamespaceStorageLimit`: `SharedStorage.md` documents `result.storageLimit` but its example returns a bare integer. Which result shape is correct?
- `getStorageSizes`: `SharedStorage.md` lists the item key as `ns` but its example uses `namespace`.
- `onValueChanged`: `SharedStorage.md` says it fires on `setValue`; the implementation forwards every store change notification, including changes made by other store clients.
- Version: `SharedStorage.md` states 1.0.0 while the plugin registers 1.0.1.
- Security: should callers be restricted per namespace or scope? None is defined today.
- Should `account` scope be supported for inspector, limit and cache operations? They currently return a not-supported error or are not routed to CloudStore.
- No L1 test sources were found; is coverage expected there?
- Performance: what latency and throughput targets apply, and should a performance test be added?
- Security: the plugin logs stored values at info level; should values be redacted from logs?
- Compatibility: what backward and forward compatibility guarantees apply to the JSON-RPC API, and is a migration path needed for a future API change?

## References

- SharedStorage.md (API reference)
- https://github.com/rdkcentral/entservices-apis/tree/main/apis/SharedStorage/ISharedStorage.h
- https://rdkcentral.github.io/Thunder/

## Change History

- 2026-12-22 - openspec-templater - Restructured to match spec template.
- 2026-12-22 - openspec-coverage follow-up - Added header and test entries to Covered Code; documented performance, security, versioning and conformance details.
