# Spec Delta

## Purpose

Defines the externally observable behavior of the `org.rdk.SharedStorage` Thunder plugin: a JSON-RPC facade that stores key-value data per scope (device or account) by delegating to the PersistentStore and CloudStore plugins.

## ADDED Requirements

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
