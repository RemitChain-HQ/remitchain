# contracts/

This directory contains all Soroban smart contracts for the RemitChain protocol, written in Rust and compiled to WebAssembly for deployment on the Stellar network.

---

## Overview

RemitChain's on-chain logic is split across two contracts, each with a single, well-scoped responsibility:

| Contract | Path | Responsibility |
|---|---|---|
| **Escrow** | `escrow/` | Lock sender funds, enforce conditional release, handle timelock refunds |
| **Settlement** | `settlement/` | Execute Stellar DEX path payments, coordinate multi-hop corridor routing |

The two contracts work together but are deployed independently. The escrow contract calls the settlement contract to execute the swap after funds are locked. Neither contract holds admin keys or has upgrade authority — all logic is immutable once deployed.

---

## Architecture

```
contracts/
├── escrow/
│   ├── src/
│   │   ├── lib.rs          # Contract entry point, public interface
│   │   ├── storage.rs      # State types and storage keys
│   │   ├── escrow.rs       # Core lock / release / refund logic
│   │   └── errors.rs       # Contract error codes
│   ├── Cargo.toml
│   └── README.md
│
├── settlement/
│   ├── src/
│   │   ├── lib.rs          # Contract entry point, public interface
│   │   ├── storage.rs      # Corridor registry, rate cache
│   │   ├── payment.rs      # DEX path payment execution
│   │   ├── corridors.rs    # Corridor registration and lookup
│   │   ├── fee.rs          # Protocol fee calculation and collection
│   │   └── errors.rs       # Contract error codes
│   ├── Cargo.toml
│   └── README.md
│
└── README.md               # This file
```

---

## How the Contracts Interact

A RemitChain transaction triggers both contracts in sequence:

```
1. Sender calls escrow::initialize()
        │
        │  USDC locked in escrow
        ▼
2. Escrow contract holds funds
        │
        │  On anchor confirmation → calls settlement::execute_path_payment()
        ▼
3. Settlement contract executes USDC → NGNC/KESC/GHSC swap on Stellar DEX
        │
        │  Local stablecoin sent to SEP-31 anchor
        ▼
4. Anchor confirms delivery → escrow::release() finalises state
        │
        │  If timeout reached without confirmation
        ▼
5. escrow::refund() returns USDC to sender
```

The settlement contract is also callable independently — SDK integrators can use it as a standalone path payment executor without going through escrow.

---

## Prerequisites

```bash
# Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# WASM compilation target
rustup target add wasm32-unknown-unknown

# Stellar CLI
cargo install --locked stellar-cli --features opt

# Verify
stellar --version    # 21.x.x or higher
rustc --version      # 1.78.x or higher
```

---

## Building All Contracts

From the repo root:

```bash
# Build escrow
cd contracts/escrow
cargo build --target wasm32-unknown-unknown --release

# Build settlement
cd ../settlement
cargo build --target wasm32-unknown-unknown --release
```

Compiled `.wasm` files are output to each contract's `target/wasm32-unknown-unknown/release/` directory.

---

## Running All Tests

```bash
# Test escrow contract
cd contracts/escrow && cargo test

# Test settlement contract
cd contracts/settlement && cargo test

# Run all contract tests from repo root
cargo test --manifest-path contracts/escrow/Cargo.toml
cargo test --manifest-path contracts/settlement/Cargo.toml
```

---

## Deploying to Testnet

Each contract is deployed separately. You will need a funded Stellar testnet account:

```bash
# Generate and fund a deployer account
stellar keys generate deployer --network testnet
stellar keys fund deployer --network testnet

# Deploy escrow contract
stellar contract deploy \
  --wasm contracts/escrow/target/wasm32-unknown-unknown/release/escrow.wasm \
  --source deployer \
  --network testnet

# Deploy settlement contract
stellar contract deploy \
  --wasm contracts/settlement/target/wasm32-unknown-unknown/release/settlement.wasm \
  --source deployer \
  --network testnet
```

Save the returned contract IDs in your `.env` file:

```env
ESCROW_CONTRACT_ID=CXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
SETTLEMENT_CONTRACT_ID=CXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

---

## Security Model

**No admin keys.** Neither contract has an owner, admin, or upgrade authority. Once deployed, the logic is immutable.

**Non-custodial by design.** The escrow contract holds funds in the contract's own account on Stellar. No private key has unilateral access to those funds — release requires a valid anchor confirmation hash, and refund requires the timelock to have expired.

**Explicit error codes.** Every failure path returns a named error code from `errors.rs` rather than panicking. This makes failures auditable on-chain.

**Audit status.** Contracts are currently unaudited — a third-party audit is planned before mainnet deployment. Do not deploy to mainnet with real funds until the audit is complete.

---

## Contract Standards

All contracts follow Stellar's official Soroban contract standards:

- State is stored using `soroban_sdk::storage` with explicit `DataKey` enums
- All public functions are annotated with `#[contractimpl]`
- Error types use `#[contracterror]` with explicit integer codes
- Events are emitted for all state-changing operations using `soroban_sdk::events`
- No `std` — contracts are `#![no_std]` compatible

---

## Further Reading

- [Escrow Contract README](escrow/README.md) — full interface, storage layout, and test guide
- [Settlement Contract README](settlement/README.md) — full interface, corridor registry, fee logic, and test guide
- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Stellar CLI Reference](https://developers.stellar.org/docs/tools/stellar-cli)
