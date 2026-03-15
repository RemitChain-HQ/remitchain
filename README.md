# RemitChain

> **Open-source developer SDK and protocol for building non-custodial cross-border remittance corridors on the Stellar blockchain — targeting Africa.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stellar](https://img.shields.io/badge/Built%20on-Stellar-7D00FF)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/Contracts-Soroban%20%28Rust%29-orange)](https://soroban.stellar.org)
[![TypeScript](https://img.shields.io/badge/SDK-TypeScript-blue)](https://www.typescriptlang.org/)
[![Drips Wave](https://img.shields.io/badge/Drips-Stellar%20Wave-green)](https://drips.network/wave)
[![Contributors Welcome](https://img.shields.io/badge/Contributors-Welcome-brightgreen)](#contributing)

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [How RemitChain Works](#how-remitchain-works)
- [Supported Corridors](#supported-corridors)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Demo](#running-the-demo)
  - [Connecting to Testnet](#connecting-to-testnet)
- [SDK Usage](#sdk-usage)
  - [Initialize the Client](#initialize-the-client)
  - [Send a Remittance](#send-a-remittance)
  - [Resolve a Federation Address](#resolve-a-federation-address)
  - [Query Transaction Status](#query-transaction-status)
- [Smart Contracts](#smart-contracts)
  - [Escrow Contract](#escrow-contract)
  - [Settlement Contract](#settlement-contract)
  - [Building Contracts](#building-contracts)
  - [Running Contract Tests](#running-contract-tests)
- [SEP Anchor Integrations](#sep-anchor-integrations)
  - [SEP-24 — Interactive Deposit/Withdrawal](#sep-24--interactive-depositwithdrawal)
  - [SEP-31 — Cross-Border Payments](#sep-31--cross-border-payments)
- [Monetization Layer](#monetization-layer)
- [Roadmap](#roadmap)
- [Contributing (Drips Wave)](#contributing-drips-wave)
- [Security](#security)
- [License](#license)

---

## Overview

**RemitChain** is an open-source SDK and Soroban-based smart contract protocol that enables developers to build non-custodial, permissionless remittance applications on the Stellar network. It provides all the primitives you need — escrow contracts, DEX path payments, SEP-24/31 anchor integrations, and a Federation resolver — to ship production-grade cross-border payment corridors targeting Nigeria (NGN), Ghana (GHS), and Kenya (KES).

**This is infrastructure for builders.** If you are building:
- A diaspora remittance app
- An on-chain payroll system for African contractors
- A B2B cross-border settlement layer
- A fintech product that needs a Stellar payment backbone

...then RemitChain gives you everything except the UI.

---

## The Problem

Sending money from the UK, US, or Canada to Nigeria, Ghana, or Kenya is slow, expensive, and opaque.

| Problem | Reality |
|---|---|
| **Cost** | Average cost of sending $200 to Sub-Saharan Africa is **8.2%** — the highest corridor globally (World Bank, 2024) |
| **Speed** | Bank wires: 2–5 business days. Mobile money: same-day but high fx markup |
| **Custody** | Senders hand money to an operator and trust them to deliver |
| **Dev fragmentation** | No unified SDK for building on Stellar remittance corridors — every team starts from scratch |
| **Anchor opacity** | SEP-24/31 anchor integrations are undocumented, inconsistently implemented, and painful to test |

RemitChain addresses all five layers: it is non-custodial (funds flow via Soroban escrow, not an operator wallet), cheap (Stellar fees are fractions of a cent), fast (3–5 second settlement), transparent (every step is on-chain), and **developer-first** (a single TypeScript SDK wraps the entire flow).

---

## How RemitChain Works

A RemitChain transaction follows this flow:

```
Sender (Diaspora)
     │
     │  1. Submits payment via Next.js demo app
     ▼
Next.js App  ──  calls @remitchain/sdk
     │
     │  2. Locks USDC into Soroban Escrow Contract
     ▼
Soroban Escrow Contract (Stellar testnet / mainnet)
     │
     │  3. Triggers path payment: USDC → local stablecoin (e.g., NGNC)
     ▼
Stellar DEX (Path Payment Strict Send)
     │
     │  4. Executes off-ramp via SEP-24/31 anchor
     ▼
SEP Anchor (e.g., AnchorUSD, COWRIE for NGN)
     │
     │  5. Releases local currency to recipient's mobile wallet / bank
     ▼
Recipient (Nigeria / Ghana / Kenya)
```

All steps are non-custodial. The escrow contract enforces conditional release: funds only move to the anchor if the SEP-31 transaction is confirmed. If anything fails, the sender reclaims their USDC after a configurable timeout.

---

## Supported Corridors

| Corridor | Send Currency | Receive Currency | Anchor | Status |
|---|---|---|---|---|
| USA → Nigeria | USD / USDC | NGN | COWRIE / AnchorNGN | 🚧 In Progress |
| UK → Nigeria | GBP / USDC | NGN | COWRIE / AnchorNGN | 🚧 In Progress |
| USA → Kenya | USD / USDC | KES | Flutterwave Anchor | 📋 Planned |
| USA → Ghana | USD / USDC | GHS | TBD | 📋 Planned |
| Nigeria → Ghana | NGN / NGNC | GHS | Cross-anchor swap | 📋 Planned |

> Want to add a corridor? Open an issue or see the [Corridor Contribution Guide](docs/corridors.md).

---

## Architecture

```
remitchain/
├── contracts/          # Soroban smart contracts (Rust)
│   ├── escrow/         # Conditional escrow & timelock logic
│   └── settlement/     # Multi-hop settlement coordination
│
├── sdk/                # TypeScript SDK (@remitchain/sdk)
│   ├── client.ts       # Main RemitChain client
│   ├── federation/     # Stellar Federation resolver
│   ├── anchors/        # SEP-24 and SEP-31 anchor integrations
│   ├── payments/       # DEX path payment builder
│   └── types/          # Shared TypeScript interfaces
│
├── app/                # Next.js demo application
│   ├── app/            # App Router pages
│   │   ├── page.tsx        # Landing page
│   │   ├── send/           # Send remittance flow
│   │   └── status/         # Transaction tracker
│   └── components/     # Shared UI components
│
└── docs/               # Protocol documentation
    ├── corridors.md    # Corridor setup guide
    ├── anchors.md      # SEP anchor integration guide
    └── contracts.md    # Contract interface reference
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Smart Contracts** | [Soroban](https://soroban.stellar.org) (Rust) |
| **Blockchain** | [Stellar Network](https://stellar.org) |
| **SDK** | TypeScript + [@stellar/stellar-sdk](https://github.com/stellar/js-stellar-sdk) |
| **On/Off Ramps** | SEP-24 (interactive) + SEP-31 (cross-border) |
| **Stablecoin Swaps** | Stellar DEX path payments (USDC ↔ NGNC / KESC / GHSC) |
| **Address Resolution** | Stellar Federation Protocol |
| **Transaction Queries** | Horizon API |
| **Demo Frontend** | Next.js + TypeScript |
| **Contract Testing** | `soroban-sdk` test harness |
| **SDK Testing** | Jest + ts-jest |

---

## Getting Started

### Prerequisites

Ensure you have the following installed:

```bash
# Rust toolchain (required for Soroban contracts)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup target add wasm32-unknown-unknown

# Stellar CLI (soroban contract deploy, invoke, etc.)
cargo install --locked stellar-cli --features opt

# Node.js >= 18
node --version   # should print v18.x.x or higher
```

Verify your setup:
```bash
stellar --version   # Stellar CLI 21.x.x
rustc --version     # rustc 1.78.x or higher
node --version      # v18.x.x or higher
```

### Installation

```bash
# Clone the repository
git clone https://github.com/remitchain/remitchain.git
cd remitchain

# Install SDK and demo dependencies
npm install

# Build the SDK
npm run build --workspace=packages/sdk

# Build the Soroban contracts
cd contracts/escrow
cargo build --target wasm32-unknown-unknown --release
cd ../settlement
cargo build --target wasm32-unknown-unknown --release
cd ../..
```

### Running the Demo

```bash
# Start the Next.js demo app (connects to Stellar testnet by default)
npm run dev --workspace=app
```

Open [http://localhost:3000](http://localhost:3000) to view the demo.

The demo connects to Stellar Testnet by default. To fund a test wallet:
```bash
stellar keys generate alice --network testnet
stellar keys fund alice --network testnet
```

### Connecting to Testnet

Set your environment variables:

```bash
cp .env.example .env
```

```env
# .env
STELLAR_NETWORK=testnet
STELLAR_RPC_URL=https://soroban-testnet.stellar.org
STELLAR_HORIZON_URL=https://horizon-testnet.stellar.org
STELLAR_NETWORK_PASSPHRASE="Test SDF Network ; September 2015"

# Contract addresses (deployed on testnet — see docs/contracts.md)
ESCROW_CONTRACT_ID=CXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
SETTLEMENT_CONTRACT_ID=CXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

---

## SDK Usage

Install the SDK in your own project:

```bash
npm install @remitchain/sdk
```

### Initialize the Client

```typescript
import { RemitChainClient, StellarNetwork } from "@remitchain/sdk";

const client = new RemitChainClient({
  network: StellarNetwork.TESTNET,
  escrowContractId: process.env.ESCROW_CONTRACT_ID!,
  settlementContractId: process.env.SETTLEMENT_CONTRACT_ID!,
  horizonUrl: "https://horizon-testnet.stellar.org",
  rpcUrl: "https://soroban-testnet.stellar.org",
});
```

### Send a Remittance

```typescript
import { Asset } from "@stellar/stellar-sdk";

const result = await client.sendRemittance({
  senderKeypair: SenderKeypair,          // Stellar keypair of the sender
  recipientAddress: "jane*remitchain.io", // Federation address or G... address
  sendAsset: Asset.native(),             // or USDC
  sendAmount: "100",                     // Amount in asset units
  corridor: "USD_NGN",                   // Corridor identifier
  recipientBankCode: "057",              // GTBank Nigeria
  recipientAccountNumber: "0123456789",
  timeoutSeconds: 3600,                  // Escrow timeout: 1 hour
});

console.log("Transaction ID:", result.txHash);
console.log("Escrow Contract:", result.escrowId);
console.log("Estimated receive:", result.estimatedReceiveAmount, "NGN");
```

### Resolve a Federation Address

```typescript
const resolved = await client.federation.resolve("jane*remitchain.io");
// { stellarAddress: "GCEZWKCA5...", memo: "123456", memoType: "id" }

console.log("Stellar Address:", resolved.stellarAddress);
```

### Query Transaction Status

```typescript
const status = await client.getTransactionStatus(result.txHash);
// { status: "COMPLETED" | "PENDING" | "FAILED" | "REFUNDED", ... }

console.log("Status:", status.status);
console.log("On-ramp confirmed:", status.onRampConfirmed);
console.log("Off-ramp confirmed:", status.offRampConfirmed);
```

---

## Smart Contracts

All contracts live in `contracts/` and are written in Rust using the `soroban-sdk`.

### Escrow Contract

**Location:** `contracts/escrow/`

The escrow contract holds sender funds and conditionally releases them upon anchor confirmation. Key functions:

| Function | Description |
|---|---|
| `initialize(sender, amount, asset, timeout)` | Lock funds into escrow |
| `release(anchor_confirmation_hash)` | Release funds to anchor on confirmation |
| `refund()` | Return funds to sender after timeout |
| `get_status()` | Query current escrow state |

### Settlement Contract

**Location:** `contracts/settlement/`

Coordinates multi-hop settlement across corridors. Handles path payment routing between USDC and local stablecoins via the Stellar DEX.

| Function | Description |
|---|---|
| `execute_path_payment(from_asset, to_asset, amount, path)` | Execute Stellar DEX path payment |
| `register_corridor(corridor_id, anchor_sep31_url)` | Register a new corridor anchor |
| `get_exchange_rate(corridor_id)` | Query current DEX rate for corridor |

### Building Contracts

```bash
# Build escrow contract
cd contracts/escrow
cargo build --target wasm32-unknown-unknown --release

# Deploy to testnet
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/escrow.wasm \
  --source alice \
  --network testnet
```

### Running Contract Tests

```bash
cd contracts/escrow
cargo test

cd ../settlement
cargo test
```

---

## SEP Anchor Integrations

### SEP-24 — Interactive Deposit/Withdrawal

SEP-24 is used for individual user-facing on/off ramps (e.g., depositing NGN from a Nigerian bank account to receive NGNC on Stellar).

```typescript
import { Sep24Client } from "@remitchain/sdk";

const sep24 = new Sep24Client({
  anchorDomain: "anchor.example.com", // Anchor's home domain
  network: StellarNetwork.TESTNET,
});

// Start a deposit flow
const deposit = await sep24.deposit({
  assetCode: "NGNC",
  account: userStellarAddress,
});

// Redirect user to anchor's interactive UI
window.open(deposit.url);

// Poll for completion
const txStatus = await sep24.pollTransaction(deposit.id);
```

### SEP-31 — Cross-Border Payments

SEP-31 is used for the automated, non-interactive cross-border send leg (sender → anchor).

```typescript
import { Sep31Client } from "@remitchain/sdk";

const sep31 = new Sep31Client({
  anchorDomain: "anchor.example.com",
  network: StellarNetwork.TESTNET,
});

const payment = await sep31.send({
  amount: "100",
  assetCode: "USDC",
  assetIssuer: USDC_ISSUER,
  senderInfo: {
    firstName: "John",
    lastName: "Doe",
    email: "john@example.com",
  },
  receiverInfo: {
    firstName: "Jane",
    lastName: "Doe",
    bankAccountNumber: "0123456789",
    bankRoutingNumber: "057",
  },
});
```

Full anchor integration docs: [docs/anchors.md](docs/anchors.md)

---

## Monetization Layer

RemitChain is open-source and free to self-host. The protocol layer earns a small, transparent fee per transaction to fund development.

| Tier | Description | Price |
|---|---|---|
| **Open Source Core** | SDK, contracts, all integrations | Free forever |
| **Protocol Fee** | 0.1% on transactions routed through hosted settlement contract | Per-transaction |
| **RemitChain Cloud** | Hosted dashboard, corridor analytics, webhook management, SLA | $29–$199/mo |
| **Enterprise** | White-label SDK, dedicated anchor support, custom corridors | Annual contract |

Protocol fees are collected on-chain via the settlement contract and are fully auditable. Fee parameters are governance-controlled and configurable by self-hosters (set fee to 0 to opt out entirely).

---

## Roadmap

### Phase 1 — Foundation (Current)
- [x] Repository scaffold and monorepo structure
- [ ] Soroban escrow contract (deposit, release, refund)
- [ ] TypeScript SDK core (`RemitChainClient`, types, federation)
- [ ] SEP-24 anchor client implementation
- [ ] SEP-31 anchor client implementation
- [ ] React demo app (corridor selection, payment form)
- [ ] Stellar testnet deployment

### Phase 2 — Corridors
- [ ] USD → NGN corridor (COWRIE anchor)
- [ ] USD → KES corridor (Flutterwave anchor)
- [ ] USD → GHS corridor
- [ ] DEX path payment optimizer (best-rate routing)
- [ ] Multi-hop settlement via settlement contract

### Phase 3 — Developer Experience
- [ ] CLI tool: `remitchain send`, `remitchain status`, `remitchain corridors`
- [ ] Webhook system for anchor confirmations
- [ ] Rate caching layer (Horizon + DEX orderbook)
- [ ] Full API reference documentation (TypeDoc)

### Phase 4 — Scale
- [ ] RemitChain Cloud dashboard
- [ ] Protocol fee governance
- [ ] Additional corridors (EUR → NGN, CAD → KES, etc.)
- [ ] Mobile SDK (React Native)

---

## Contributing (Drips Wave)

RemitChain participates in the **Stellar Wave Program on [Drips Network](https://drips.network/wave)** — a monthly bounty sprint where contributors earn real rewards for merged pull requests.

### How It Works

1. Browse open issues tagged with `Stellar Wave` on this repository
2. Apply to an issue on the [Drips Wave app](https://drips.network/wave)
3. Wait to be assigned by the maintainer
4. Fork the repo, create a branch, and submit a PR
5. Once merged and resolved, earn points from the reward pool

### Issue Complexity & Points

| Label | Points | Type of Work |
|---|---|---|
| `trivial` | 100 pts | TypeScript types, docs, test stubs, minor fixes |
| `medium` | 150 pts | Anchor integrations, SDK utilities, React components |
| `high` | 200 pts | Soroban contracts, path payment logic, SEP flows |

### Good First Issues

If you are new to the codebase, look for issues tagged `good first issue` + `trivial`. These are scoped to self-contained files with clear acceptance criteria and no dependency on unmerged work.

### Development Setup

```bash
git clone https://github.com/remitchain/remitchain.git
cd remitchain
npm install
npm build
npm test
```

### PR Guidelines

- All PRs must target `main`
- Include tests for any new logic (contracts: `cargo test`, SDK: `jest`)
- Follow existing code style (contracts: `rustfmt`, SDK: `eslint` + `prettier`)
- Reference the GitHub issue number in your PR description: `Closes #123`
- Keep PRs focused — one issue per PR

Full contributing guide: [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Security

RemitChain contracts handle real funds on Stellar mainnet. Security is treated as a first-class concern.

- All Soroban contracts go through internal review before mainnet deployment
- Smart contract audit is planned prior to Phase 2 mainnet launch
- The escrow contract enforces strict timelock-based refunds — no admin key can arbitrarily move user funds
- Found a vulnerability? Please disclose responsibly via **security@remitchain.io** — do not open a public issue

---

## License

MIT License — see [LICENSE](LICENSE) for details.

The protocol fee module in `contracts/settlement/fee.rs` is licensed separately under a Business Source License (BSL 1.1), converting to MIT after 4 years. Self-hosters may set the protocol fee to 0% to operate fully open.

---

<p align="center">
  Built in Nigeria. For Africa. On Stellar.
</p>
