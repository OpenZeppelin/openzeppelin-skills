---
name: upgrade-stellar-contracts
description: "Upgrade Stellar/Soroban smart contracts using OpenZeppelin's upgradeable module. Use when users need to: (1) make Soroban contracts upgradeable via native WASM replacement, (2) implement the Upgradeable trait and storage migrations, (3) implement atomic upgrade-and-migrate patterns with an Upgrader contract, (4) ensure storage key compatibility across upgrades, or (5) test upgrade paths for Soroban contracts."
license: AGPL-3.0-only
metadata:
  author: OpenZeppelin
---

# Stellar Upgrades

## Contents

- [Soroban Upgrade Model](#soroban-upgrade-model)
- [Using the OpenZeppelin Upgradeable Module](#using-the-openzeppelin-upgradeable-module)
- [Access Control](#access-control)
- [Upgrade Safety](#upgrade-safety)

## Soroban Upgrade Model

Soroban contracts are **mutable by default**. Mutability refers to the ability of a smart contract to modify its own WASM bytecode, altering its function interface, execution logic, or metadata. Soroban provides a **built-in, protocol-level mechanism** for contract upgrades — no proxy pattern is needed.

A contract can upgrade itself if it is explicitly designed to do so. Conversely, a contract becomes immutable simply by not provisioning any upgrade function. This is fundamentally different from EVM proxy patterns:

| | Soroban | EVM (proxy pattern) | Starknet |
|---|---|---|---|
| **Mechanism** | Native WASM bytecode replacement | Proxy `delegatecall`s to implementation contract | `replace_class_syscall` swaps class hash in-place |
| **Proxy contract needed** | No — the contract upgrades itself | Yes — a proxy sits in front of the implementation | No — the contract upgrades itself |
| **Storage location** | Belongs to the contract directly | Lives in the proxy, accessed via delegatecall | Belongs to the contract directly |
| **Opt-in to immutability** | Don't expose an upgrade function | Don't deploy a proxy | Don't call the syscall |

One advantage of protocol-level upgradeability is a significantly reduced risk surface compared to platforms that require proxy contracts and delegatecall forwarding.

The new implementation only becomes effective **after the current invocation completes**. This means if migration logic is defined in the new implementation, it cannot execute within the same call as the upgrade. An auxiliary `Upgrader` contract can wrap both calls to achieve atomicity (see below).

## Using the OpenZeppelin Upgradeable Module

OpenZeppelin Stellar Soroban Contracts provides an `upgradeable` module in the `contract-utils` package with these components:

| Component | Use when |
|-----------|----------|
| **`Upgradeable`** trait | Exposing the `upgrade(e, new_wasm_hash, operator)` entry point on the contract |
| **`UpgradeableClient`** | Calling `upgrade` on another contract (e.g., from an `Upgrader`, governance or multisig contract) |
| **`upgrade()`** | Replacing the current contract's WASM inside your `upgrade` implementation |
| **`get_schema_version()` / `set_schema_version()`** | Tracking the storage schema version, e.g., to stop a migration from running twice |

Implement the `Upgradeable` trait directly with `#[contractimpl]` and call `upgradeable::upgrade()` inside it. There are no derive macros and no `Migratable` trait: the upgrade derive macros and their internal traits were removed in v0.7.0. If the project pins an older release, read the installed `stellar-contract-utils` source before generating code.

### Upgrade only

Guard `upgrade` with an access control macro from `stellar-macros`. The `operator` parameter is the invoker of the upgrade and is the account checked by the macro:

```rust
use soroban_sdk::{contract, contractimpl, Address, BytesN, Env, Symbol, Vec};
use stellar_access::access_control::AccessControl;
use stellar_contract_utils::upgradeable::{self as upgradeable, Upgradeable};
use stellar_macros::only_role;

#[contract]
pub struct MyContract;

#[contractimpl]
impl Upgradeable for MyContract {
    #[only_role(operator, "manager")]
    fn upgrade(e: &Env, new_wasm_hash: BytesN<32>, operator: Address) {
        upgradeable::upgrade(e, &new_wasm_hash);
    }
}

#[contractimpl(contracttrait)]
impl AccessControl for MyContract {}
```

`#[only_role]` checks the role and calls `operator.require_auth()`. With `Ownable` instead of `AccessControl`, use `#[only_owner]`, which requires the stored owner's authorization.

### Upgrade and migrate

Migration is deliberately not standardized into a trait. Add your own `migrate` function to the **new** version of the contract, with its own access control, and use the schema version to guard against double invocation. The old type must still be defined in the new code so the stored data can be read:

```rust
use soroban_sdk::{contractimpl, contracttype, symbol_short, Address, Env, Symbol};
use stellar_contract_utils::upgradeable;
use stellar_macros::only_role;

#[contracttype]
pub struct ConfigV1 {
    pub rate: u32,
}

#[contracttype]
pub struct Config {
    pub rate: u32,
    pub active: bool,
}

const CONFIG_KEY: Symbol = symbol_short!("CONFIG");

#[contractimpl]
impl MyContract {
    #[only_role(operator, "migrator")]
    pub fn migrate(e: &Env, operator: Address) {
        assert!(upgradeable::get_schema_version(e) < 2, "already migrated");

        let old: ConfigV1 = e.storage().instance().get(&CONFIG_KEY).unwrap();
        e.storage().instance().set(&CONFIG_KEY, &Config { rate: old.rate, active: true });

        upgradeable::set_schema_version(e, 2);
    }
}
```

This eager pattern fits bounded data such as config in instance storage. For unbounded persistent data (balances, per-user entries), migrate **lazily**: store a version marker next to each entry and convert old entries on first read, writing them back in the new format. Adding a new field as an `Option` avoids a migration, because since `soroban-sdk` 28 a missing field reads as `None`. Until `migrate` runs, the new code reads old-format data, so prefer the atomic pattern below.

### Atomic upgrade and migration

Because the new implementation only takes effect after the current invocation completes, migration logic in the new contract cannot run in the same call as the upgrade. An auxiliary `Upgrader` contract wraps both calls atomically:

```rust
use soroban_sdk::{contract, contractimpl, symbol_short, Address, BytesN, Env, Val};
use stellar_access::ownable;
use stellar_contract_utils::upgradeable::UpgradeableClient;
use stellar_macros::only_owner;

#[contract]
pub struct Upgrader;

#[contractimpl]
impl Upgrader {
    pub fn __constructor(e: &Env, owner: Address) {
        ownable::set_owner(e, &owner);
    }

    #[only_owner]
    pub fn upgrade_and_migrate(
        e: &Env,
        contract_address: Address,
        operator: Address,
        wasm_hash: BytesN<32>,
        migration_data: soroban_sdk::Vec<Val>,
    ) {
        let contract_client = UpgradeableClient::new(e, &contract_address);
        contract_client.upgrade(&wasm_hash, &operator);
        e.invoke_contract::<()>(&contract_address, &symbol_short!("migrate"), migration_data);
    }
}
```

`#[only_owner]` (with `Ownable` from the `access` package) guards `upgrade_and_migrate`. The target contract still runs its own checks: `upgrade` checks `operator`, and `migrate` checks the account passed in `migration_data`.

If a rollback is required, the contract can be upgraded to a newer version where rollback-specific logic is defined and performed as a migration.

> **Examples:** See `examples/upgradeable/` in the [stellar-contracts repository](https://github.com/OpenZeppelin/stellar-contracts) for full working examples: `v1`/`v2` (eager migration), `lazy-v1`/`lazy-v2` (lazy migration) and `upgrader` (atomic upgrade and migrate). The [upgradeable docs](https://docs.openzeppelin.com/stellar-contracts/utils/upgradeable) describe the migration patterns.

## Access Control

The `upgradeable` module deliberately does **not** embed access control itself. You must enforce authorization inside your `upgrade` implementation (and any `migrate` function), e.g., with `#[only_role]` or `#[only_owner]`. Forgetting this allows anyone to replace your contract's code.

Common access control options:
- **Ownable** — single owner, simplest pattern (available in the `access` package)
- **AccessControl / RBAC** — role-based, finer granularity (available in the `access` package)
- **Multisig or governance** — for production contracts managing significant value

## Upgrade Safety

### Caveats

The framework structures the upgrade flow but does **not** perform deeper checks:

- The new contract's **constructor will not be invoked** — any initialization must happen via migration or a separate call
- There is **no automatic check** that the new contract includes an upgrade mechanism — an upgrade to a contract without one permanently loses upgradeability
- **Storage consistency is not verified** — the new contract may inadvertently introduce storage mismatches

### Storage compatibility

When replacing the WASM binary, existing storage is reinterpreted by the new code. Incompatible changes corrupt state:

- **Do not remove or rename** existing storage keys
- **Do not change the type** of values stored under existing keys
- **Adding** new storage keys is safe
- Soroban storage uses explicit string keys (e.g., `symbol_short!("OWNER")`), so key naming is critical — unlike EVM sequential slots, there is no ordering dependency

### Version tracking

The `upgradeable` module does **not** embed a binary version in the WASM metadata. To follow SEP-49, add it yourself with `soroban_sdk::contractmeta!(key = "binver", val = "2.0.0");` and keep it in sync with the crate version. Track the storage layout separately with `set_schema_version()` / `get_schema_version()`, which store a `u32` in instance storage.

### Testing upgrade paths

Before upgrading a production contract:

- [ ] **Deploy V1** on a local Soroban testnet (e.g., `stellar-cli` with local network)
- [ ] **Write state with V1**, upgrade to V2, and verify that all existing state reads correctly
- [ ] **Verify new functionality** works as expected after the upgrade
- [ ] **Confirm access control** — only authorized callers can invoke `upgrade`
- [ ] **Check that V2 includes an upgrade mechanism** — otherwise upgradeability is permanently lost
- [ ] **Verify storage key compatibility** — ensure no removals, renames, or type changes to existing keys
- [ ] **Test atomic upgrade-and-migrate** using the `Upgrader` pattern if migration is needed
- [ ] **Manual review** — there is no automated storage compatibility validation for Soroban; guard `upgrade` and `migrate` with access control, use the schema version against repeated migrations, and rely on testnet testing
