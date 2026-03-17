# contracts/escrow/

The escrow contract is the trust layer of RemitChain. It locks sender funds on-chain and enforces conditional release — funds only move forward to the settlement contract when a valid anchor confirmation is received, and automatically return to the sender if the timelock expires.

No admin key. No operator custody. No manual intervention required on either the happy path or the failure path.

---

## Table of Contents

- [Responsibility](#responsibility)
- [State Machine](#state-machine)
- [Storage Layout](#storage-layout)
- [Public Interface](#public-interface)
  - [initialize](#initialize)
  - [release](#release)
  - [refund](#refund)
  - [get\_status](#get_status)
- [Error Codes](#error-codes)
- [Events](#events)
- [File Structure](#file-structure)
- [Building](#building)
- [Testing](#testing)
- [Deploying](#deploying)
- [Invoking on Testnet](#invoking-on-testnet)
- [Security Notes](#security-notes)

---

## Responsibility

The escrow contract does exactly three things:

1. **Lock** — Accept USDC from the sender and hold it in the contract's Stellar account
2. **Release** — Forward funds to the settlement contract when presented with a valid anchor confirmation hash
3. **Refund** — Return funds to the sender if the anchor does not confirm delivery within the timeout window

Everything else — DEX swaps, anchor communication, corridor routing — lives in the settlement contract or the SDK.

---

## State Machine

Each escrow instance moves through exactly these states:

```
PENDING
   │
   │  escrow::release(confirmation_hash)
   ▼
RELEASED ──── (terminal)

PENDING
   │
   │  escrow::refund()  [only after timeout]
   ▼
REFUNDED ──── (terminal)
```

An escrow in `RELEASED` or `REFUNDED` state is immutable. Calling `release` or `refund` on a finalised escrow returns `EscrowAlreadyFinalised`.

---

## Storage Layout

All state is stored using `soroban_sdk::storage::instance()` with the following `DataKey` enum:

```rust
#[contracttype]
pub enum DataKey {
    Sender,              // Address  — original sender
    Recipient,           // Address  — SEP-31 anchor address
    Asset,               // Address  — USDC token contract address
    Amount,              // i128     — locked amount in stroops
    CorridorId,          // Symbol   — e.g. "USD_NGN"
    TimeoutLedger,       // u32      — ledger number after which refund is valid
    Status,              // EscrowStatus enum
    ConfirmationHash,    // Bytes    — anchor confirmation hash (set on release)
    SettlementContract,  // Address  — settlement contract to forward funds to
}
```

**Storage type:** `instance` — tied to the contract instance lifetime. Entries persist as long as the contract exists on the ledger.

---

## Public Interface

### `initialize`

Locks funds into the escrow. Must be called first. Can only be called once per contract instance.

```rust
pub fn initialize(
    env: Env,
    sender: Address,
    recipient: Address,
    asset: Address,
    amount: i128,
    corridor_id: Symbol,
    settlement_contract: Address,
    timeout_ledgers: u32,
) -> Result<(), EscrowError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `sender` | `Address` | Stellar address of the remittance sender. Must authorise this call. |
| `recipient` | `Address` | Stellar address of the SEP-31 anchor that will receive funds. |
| `asset` | `Address` | Contract address of the asset being locked (e.g. USDC issuer address). |
| `amount` | `i128` | Amount to lock, in stroops (1 XLM = 10,000,000 stroops). |
| `corridor_id` | `Symbol` | Corridor identifier, e.g. `USD_NGN`. Must be registered in the settlement contract. |
| `settlement_contract` | `Address` | Address of the RemitChain settlement contract. |
| `timeout_ledgers` | `u32` | Number of ledgers from now after which the sender may claim a refund. At ~6s per ledger, 600 ledgers ≈ 1 hour. |

**Behaviour:**
- Requires `sender` authorisation (`sender.require_auth()`)
- Transfers `amount` of `asset` from sender to the escrow contract's own address
- Sets escrow status to `EscrowStatus::Pending`
- Emits `EscrowInitialised` event

**Errors:** `AlreadyInitialised`, `InvalidAmount`, `InvalidTimeoutLedgers`

---

### `release`

Releases locked funds to the settlement contract for DEX swap and anchor delivery. Only callable while status is `Pending`.

```rust
pub fn release(
    env: Env,
    caller: Address,
    confirmation_hash: Bytes,
) -> Result<(), EscrowError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `caller` | `Address` | Must be the registered `recipient` (the SEP-31 anchor address). |
| `confirmation_hash` | `Bytes` | The anchor's confirmation hash proving intent to deliver. Stored on-chain for auditability. |

**Behaviour:**
- Requires `caller == recipient` and `caller` authorisation
- Forwards `amount` of `asset` to the settlement contract
- Calls `settlement::execute_path_payment()` with the corridor and amount
- Sets status to `EscrowStatus::Released`
- Stores `confirmation_hash` for on-chain audit trail
- Emits `EscrowReleased` event

**Errors:** `NotInitialised`, `EscrowAlreadyFinalised`, `UnauthorisedCaller`

---

### `refund`

Returns locked funds to the sender. Only callable after the `timeout_ledger` has passed and while status is `Pending`.

```rust
pub fn refund(
    env: Env,
    caller: Address,
) -> Result<(), EscrowError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `caller` | `Address` | Must be the original `sender`. |

**Behaviour:**
- Requires `caller == sender` and `caller` authorisation
- Checks `env.ledger().sequence() > timeout_ledger`
- Transfers `amount` of `asset` back to sender
- Sets status to `EscrowStatus::Refunded`
- Emits `EscrowRefunded` event

**Errors:** `NotInitialised`, `EscrowAlreadyFinalised`, `TimelockNotExpired`, `UnauthorisedCaller`

---

### `get_status`

Read-only query — returns the current escrow state. Safe to call at any time.

```rust
pub fn get_status(env: Env) -> Result<EscrowStatus, EscrowError>
```

**Returns:**

```rust
#[contracttype]
pub enum EscrowStatus {
    Pending,
    Released,
    Refunded,
}
```

**Errors:** `NotInitialised`

---

## Error Codes

```rust
#[contracterror]
#[derive(Copy, Clone, Debug, Eq, PartialEq)]
pub enum EscrowError {
    AlreadyInitialised    = 1,  // initialize() called on an already-initialised escrow
    NotInitialised        = 2,  // release/refund/get_status called before initialize()
    InvalidAmount         = 3,  // amount <= 0
    InvalidTimeoutLedgers = 4,  // timeout_ledgers == 0
    EscrowAlreadyFinalised = 5, // release or refund called after terminal state
    TimelockNotExpired    = 6,  // refund() called before timeout_ledger
    UnauthorisedCaller    = 7,  // caller does not match expected address
}
```

---

## Events

All events are emitted via `env.events().publish()` and are queryable through the Horizon API.

| Event | Topics | Data | Emitted by |
|---|---|---|---|
| `EscrowInitialised` | `["escrow", "initialised"]` | `{ sender, recipient, amount, corridor_id, timeout_ledger }` | `initialize()` |
| `EscrowReleased` | `["escrow", "released"]` | `{ sender, confirmation_hash }` | `release()` |
| `EscrowRefunded` | `["escrow", "refunded"]` | `{ sender, amount }` | `refund()` |

---

## File Structure

```
escrow/
├── src/
│   ├── lib.rs          # #[contractimpl] block — public interface
│   ├── storage.rs      # DataKey enum, EscrowStatus enum, storage helpers
│   ├── escrow.rs       # Core logic: lock, release, refund
│   └── errors.rs       # EscrowError enum with #[contracterror]
├── Cargo.toml
└── README.md           # This file
```

---

## Building

```bash
cd contracts/escrow

cargo build --target wasm32-unknown-unknown --release
```

Output: `target/wasm32-unknown-unknown/release/escrow.wasm`

To optimise the `.wasm` binary size (recommended before deployment):

```bash
stellar contract optimize \
  --wasm target/wasm32-unknown-unknown/release/escrow.wasm
```

Output: `target/wasm32-unknown-unknown/release/escrow.optimized.wasm`

---

## Testing

Tests live in `src/escrow.rs` under `#[cfg(test)]` using the `soroban_sdk::testutils` harness.

```bash
cd contracts/escrow
cargo test
```

### Test Coverage

| Test | Description |
|---|---|
| `test_initialize_success` | Happy path — funds locked, status is Pending |
| `test_initialize_twice_fails` | Second `initialize()` returns `AlreadyInitialised` |
| `test_initialize_zero_amount_fails` | `amount = 0` returns `InvalidAmount` |
| `test_release_success` | Happy path — funds forwarded, status is Released |
| `test_release_wrong_caller_fails` | Non-recipient caller returns `UnauthorisedCaller` |
| `test_release_after_release_fails` | Double release returns `EscrowAlreadyFinalised` |
| `test_refund_before_timeout_fails` | Early refund returns `TimelockNotExpired` |
| `test_refund_after_timeout_success` | Happy path — funds returned, status is Refunded |
| `test_refund_after_release_fails` | Refund on released escrow returns `EscrowAlreadyFinalised` |
| `test_get_status_uninitialised_fails` | Returns `NotInitialised` before `initialize()` |

---

## Deploying

```bash
# From repo root — ensure deployer account is funded
stellar contract deploy \
  --wasm contracts/escrow/target/wasm32-unknown-unknown/release/escrow.optimized.wasm \
  --source deployer \
  --network testnet
```

Save the returned contract ID to your `.env`:

```env
ESCROW_CONTRACT_ID=CXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

---

## Invoking on Testnet

**Initialize an escrow:**

```bash
stellar contract invoke \
  --id $ESCROW_CONTRACT_ID \
  --source sender-keypair \
  --network testnet \
  -- initialize \
  --sender GSENDER... \
  --recipient GANCHOR... \
  --asset GUSDC_ISSUER... \
  --amount 10000000 \
  --corridor_id USD_NGN \
  --settlement_contract $SETTLEMENT_CONTRACT_ID \
  --timeout_ledgers 600
```

**Query escrow status:**

```bash
stellar contract invoke \
  --id $ESCROW_CONTRACT_ID \
  --source any-account \
  --network testnet \
  -- get_status
```

---

## Security Notes

- `initialize()` is protected by `sender.require_auth()` — only the sender can initiate an escrow on their own behalf.
- `release()` is protected by `recipient.require_auth()` — only the registered anchor can trigger the forward.
- `refund()` is protected by `sender.require_auth()` — only the original sender can claim a refund.
- The timelock uses `env.ledger().sequence()` — manipulation-resistant and deterministic.
- The `confirmation_hash` is stored on-chain permanently, providing an immutable audit trail for every completed remittance.
- This contract has **not been audited**. Do not use on mainnet with real funds until the audit is complete.
