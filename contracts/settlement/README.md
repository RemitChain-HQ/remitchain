# contracts/settlement/

The settlement contract is the routing and swap layer of RemitChain. It maintains the corridor registry, executes Stellar DEX path payments to swap USDC for local stablecoins (NGNC, KESC, GHSC), and collects the optional protocol fee on each transaction.

It is called by the escrow contract after funds are conditionally released, but can also be used as a standalone path payment executor by SDK integrators who want DEX routing without the escrow layer.

---

## Table of Contents

- [Responsibility](#responsibility)
- [Corridor Model](#corridor-model)
- [Storage Layout](#storage-layout)
- [Public Interface](#public-interface)
  - [initialize](#initialize)
  - [register\_corridor](#register_corridor)
  - [execute\_path\_payment](#execute_path_payment)
  - [get\_exchange\_rate](#get_exchange_rate)
  - [get\_corridor](#get_corridor)
  - [set\_fee\_bps](#set_fee_bps)
- [Fee Model](#fee-model)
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

The settlement contract does three things:

1. **Registry** — Maintain an on-chain map of corridor IDs to their anchor SEP-31 URLs and output stablecoin asset addresses
2. **Swap** — Execute `PathPaymentStrictSend` on the Stellar DEX to convert USDC to the corridor's local stablecoin at the best available rate
3. **Fee** — Deduct an optional protocol fee (in basis points) from each transaction before forwarding the remainder to the anchor

---

## Corridor Model

A corridor represents a supported send → receive pair. Each corridor is identified by a `Symbol` (e.g. `USD_NGN`) and stores:

```rust
#[contracttype]
pub struct Corridor {
    pub corridor_id: Symbol,          // e.g. "USD_NGN"
    pub input_asset: Address,         // USDC token contract address
    pub output_asset: Address,        // NGNC / KESC / GHSC token contract address
    pub output_asset_issuer: Address, // Issuer of the output stablecoin
    pub anchor_sep31_url: String,     // e.g. "https://anchor.cowrie.finance"
    pub min_amount: i128,             // Minimum send amount in stroops
    pub max_amount: i128,             // Maximum send amount in stroops
    pub active: bool,                 // Can be deactivated without removal
}
```

Corridors are registered by the contract owner at deploy time and can be added later. Deactivated corridors (`active: false`) reject new payments but preserve their history.

---

## Storage Layout

```rust
#[contracttype]
pub enum DataKey {
    Owner,                      // Address  — contract owner (set at initialize, immutable)
    FeeBps,                     // u32      — protocol fee in basis points (default: 10 = 0.1%)
    FeeRecipient,               // Address  — where collected fees are sent
    Corridor(Symbol),           // Corridor — keyed by corridor_id Symbol
    CorridorList,               // Vec<Symbol> — ordered list of all registered corridor IDs
}
```

**Storage type:** `instance` for owner/fee/feelist; `persistent` for individual `Corridor` entries — corridor data must survive ledger expiry and be explicitly extended.

---

## Public Interface

### `initialize`

Sets the contract owner and initial fee parameters. Must be called once immediately after deployment.

```rust
pub fn initialize(
    env: Env,
    owner: Address,
    fee_bps: u32,
    fee_recipient: Address,
) -> Result<(), SettlementError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `owner` | `Address` | Contract owner. Only the owner may register corridors or update fees. |
| `fee_bps` | `u32` | Protocol fee in basis points. `10` = 0.1%. Set to `0` to disable fees entirely. |
| `fee_recipient` | `Address` | Stellar address that receives collected protocol fees. |

**Errors:** `AlreadyInitialised`

---

### `register_corridor`

Adds a new corridor to the registry. Owner-only.

```rust
pub fn register_corridor(
    env: Env,
    caller: Address,
    corridor: Corridor,
) -> Result<(), SettlementError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `caller` | `Address` | Must be the contract owner. |
| `corridor` | `Corridor` | Full corridor struct (see Corridor Model above). |

**Behaviour:**
- Requires `caller == owner` and `caller.require_auth()`
- Validates that `corridor_id` is not already registered
- Validates `min_amount > 0` and `max_amount >= min_amount`
- Appends `corridor_id` to `CorridorList`
- Extends the corridor's `persistent` storage TTL
- Emits `CorridorRegistered` event

**Errors:** `NotInitialised`, `UnauthorisedCaller`, `CorridorAlreadyExists`, `InvalidCorridorConfig`

---

### `execute_path_payment`

Executes a `PathPaymentStrictSend` on the Stellar DEX — swaps the input USDC amount for the corridor's local stablecoin and forwards the result (minus protocol fee) to the specified destination.

```rust
pub fn execute_path_payment(
    env: Env,
    caller: Address,
    corridor_id: Symbol,
    amount: i128,
    destination: Address,
    min_receive: i128,
) -> Result<i128, SettlementError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `caller` | `Address` | Must be the registered escrow contract or an authorised SDK caller. |
| `corridor_id` | `Symbol` | Corridor to route through, e.g. `USD_NGN`. |
| `amount` | `i128` | Input USDC amount in stroops. |
| `destination` | `Address` | Where the output stablecoin is sent (typically the SEP-31 anchor). |
| `min_receive` | `i128` | Minimum acceptable output amount — slippage guard. Transaction fails if DEX rate yields less. |

**Returns:** `i128` — actual amount of output stablecoin received after fee deduction.

**Behaviour:**
- Validates corridor exists and is active
- Validates `amount` is within `[min_amount, max_amount]` for the corridor
- Deducts `fee_bps` from `amount` and forwards the fee to `fee_recipient`
- Executes `PathPaymentStrictSend`: USDC → (DEX path) → output stablecoin
- Asserts received amount ≥ `min_receive`
- Emits `PathPaymentExecuted` event with input, output, and fee amounts

**Errors:** `NotInitialised`, `CorridorNotFound`, `CorridorInactive`, `AmountBelowMinimum`, `AmountAboveMaximum`, `SlippageExceeded`, `PathPaymentFailed`

---

### `get_exchange_rate`

Queries the current Stellar DEX orderbook to estimate the output amount for a given input on a corridor. Read-only — does not execute a swap.

```rust
pub fn get_exchange_rate(
    env: Env,
    corridor_id: Symbol,
    amount: i128,
) -> Result<i128, SettlementError>
```

**Returns:** Estimated output stablecoin amount in stroops for the given input, before fee deduction.

**Note:** This is an estimate based on current orderbook state. Actual output from `execute_path_payment` may differ slightly due to market movement between the quote and execution.

**Errors:** `CorridorNotFound`, `CorridorInactive`

---

### `get_corridor`

Returns the full `Corridor` struct for a given corridor ID. Read-only.

```rust
pub fn get_corridor(
    env: Env,
    corridor_id: Symbol,
) -> Result<Corridor, SettlementError>
```

**Errors:** `CorridorNotFound`

---

### `set_fee_bps`

Updates the protocol fee. Owner-only. Takes effect on the next transaction.

```rust
pub fn set_fee_bps(
    env: Env,
    caller: Address,
    fee_bps: u32,
) -> Result<(), SettlementError>
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `caller` | `Address` | Must be the contract owner. |
| `fee_bps` | `u32` | New fee in basis points. Max value: `100` (1%). Set to `0` to disable. |

**Errors:** `UnauthorisedCaller`, `InvalidFeeBps` (if > 100)

---

## Fee Model

Protocol fees are calculated as a percentage of the input USDC amount:

```
fee_amount = (amount * fee_bps) / 10_000
net_amount = amount - fee_amount
```

With the default fee of `10 bps` (0.1%):

| Send Amount | Fee (0.1%) | Net Forwarded |
|---|---|---|
| $100 USDC | $0.10 | $99.90 |
| $500 USDC | $0.50 | $499.50 |
| $1,000 USDC | $1.00 | $999.00 |

**Self-hosters can set `fee_bps = 0` at deploy time to operate with zero protocol fee.**

Fee collection is fully on-chain — every fee transfer is a separate Stellar operation visible in the transaction ledger.

---

## Error Codes

```rust
#[contracterror]
#[derive(Copy, Clone, Debug, Eq, PartialEq)]
pub enum SettlementError {
    AlreadyInitialised      = 1,  // initialize() called twice
    NotInitialised          = 2,  // Called before initialize()
    UnauthorisedCaller      = 3,  // caller is not the owner
    CorridorAlreadyExists   = 4,  // register_corridor() with duplicate corridor_id
    CorridorNotFound        = 5,  // Unknown corridor_id
    CorridorInactive        = 6,  // Corridor exists but active == false
    InvalidCorridorConfig   = 7,  // min_amount / max_amount misconfigured
    AmountBelowMinimum      = 8,  // amount < corridor.min_amount
    AmountAboveMaximum      = 9,  // amount > corridor.max_amount
    SlippageExceeded        = 10, // DEX output < min_receive
    PathPaymentFailed       = 11, // Stellar DEX path payment operation failed
    InvalidFeeBps           = 12, // fee_bps > 100
}
```

---

## Events

| Event | Topics | Data | Emitted by |
|---|---|---|---|
| `CorridorRegistered` | `["settlement", "corridor_registered"]` | `{ corridor_id, output_asset, anchor_sep31_url }` | `register_corridor()` |
| `PathPaymentExecuted` | `["settlement", "path_payment"]` | `{ corridor_id, amount_in, amount_out, fee_amount, destination }` | `execute_path_payment()` |
| `FeeUpdated` | `["settlement", "fee_updated"]` | `{ old_fee_bps, new_fee_bps }` | `set_fee_bps()` |

---

## File Structure

```
settlement/
├── src/
│   ├── lib.rs          # #[contractimpl] block — public interface
│   ├── storage.rs      # DataKey enum, Corridor struct, storage helpers
│   ├── payment.rs      # PathPaymentStrictSend execution logic
│   ├── corridors.rs    # Corridor registration, validation, lookup
│   ├── fee.rs          # Fee calculation and collection
│   └── errors.rs       # SettlementError enum with #[contracterror]
├── Cargo.toml
└── README.md           # This file
```

---

## Building

```bash
cd contracts/settlement

cargo build --target wasm32-unknown-unknown --release
```

Output: `target/wasm32-unknown-unknown/release/settlement.wasm`

Optimise before deployment:

```bash
stellar contract optimize \
  --wasm target/wasm32-unknown-unknown/release/settlement.wasm
```

---

## Testing

```bash
cd contracts/settlement
cargo test
```

### Test Coverage

| Test | Description |
|---|---|
| `test_initialize_success` | Owner, fee, and fee recipient stored correctly |
| `test_initialize_twice_fails` | Returns `AlreadyInitialised` |
| `test_register_corridor_success` | Corridor stored, appears in list |
| `test_register_corridor_duplicate_fails` | Returns `CorridorAlreadyExists` |
| `test_register_corridor_invalid_amounts_fails` | Returns `InvalidCorridorConfig` |
| `test_register_corridor_unauthorised_fails` | Non-owner returns `UnauthorisedCaller` |
| `test_execute_path_payment_success` | Swap executes, correct output returned |
| `test_execute_path_payment_fee_deducted` | Fee forwarded to fee_recipient |
| `test_execute_path_payment_slippage_fails` | Returns `SlippageExceeded` when output < min_receive |
| `test_execute_path_payment_inactive_corridor_fails` | Returns `CorridorInactive` |
| `test_execute_path_payment_below_minimum_fails` | Returns `AmountBelowMinimum` |
| `test_get_exchange_rate_returns_estimate` | Returns non-zero estimate for active corridor |
| `test_set_fee_bps_success` | Fee updated, new value stored |
| `test_set_fee_bps_above_max_fails` | Returns `InvalidFeeBps` when > 100 |
| `test_zero_fee_bps_no_deduction` | Full amount forwarded when fee_bps == 0 |

---

## Deploying

```bash
stellar contract deploy \
  --wasm contracts/settlement/target/wasm32-unknown-unknown/release/settlement.optimized.wasm \
  --source deployer \
  --network testnet
```

Then initialise immediately after deployment:

```bash
stellar contract invoke \
  --id $SETTLEMENT_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --owner GOWNER... \
  --fee_bps 10 \
  --fee_recipient GFEE_RECIPIENT...
```

---

## Invoking on Testnet

**Register a corridor:**

```bash
stellar contract invoke \
  --id $SETTLEMENT_CONTRACT_ID \
  --source owner-keypair \
  --network testnet \
  -- register_corridor \
  --caller GOWNER... \
  --corridor '{"corridor_id":"USD_NGN","input_asset":"GUSDC...","output_asset":"GNGNC...","output_asset_issuer":"GNGNC_ISSUER...","anchor_sep31_url":"https://anchor.cowrie.finance","min_amount":1000000,"max_amount":10000000000,"active":true}'
```

**Query exchange rate:**

```bash
stellar contract invoke \
  --id $SETTLEMENT_CONTRACT_ID \
  --source any-account \
  --network testnet \
  -- get_exchange_rate \
  --corridor_id USD_NGN \
  --amount 10000000
```

**Get corridor details:**

```bash
stellar contract invoke \
  --id $SETTLEMENT_CONTRACT_ID \
  --source any-account \
  --network testnet \
  -- get_corridor \
  --corridor_id USD_NGN
```

---

## Security Notes

- `register_corridor()` and `set_fee_bps()` are owner-only, enforced by `require_auth()` and an explicit `caller == owner` check. The owner address is set once at `initialize()` and cannot be changed.
- `execute_path_payment()` enforces a `min_receive` slippage guard — transactions revert if the DEX rate has moved adversarially between SDK quote time and on-chain execution.
- The `max_amount` per corridor limits single-transaction exposure while the protocol is unaudited.
- Fee basis points are capped at `100` (1%) by the contract — no configuration error can result in excessive fee extraction.
- This contract has **not been audited**. Do not use on mainnet with real funds until the audit is complete.
