<div align="center">
  <img src="./assets/fazer-logo.svg" width="76" height="76" alt="Fazer Logo" />
  <h1>Fazer</h1>
  <p><strong>Built for payments and onchain finance on Base Mainnet (Chain ID 8453).</strong></p>
  <p>
    Send USDC, ETH, and tokenized stocks to social handles, swap live equities via Jumper / LI.FI and 0x, earn yield and borrow on Morpho Blue vaults, and chat or call with end-to-end encryption.
  </p>
  <p>
    <a href="https://fazer.pro">Live App</a> ·
    <a href="https://fazer.pro/docs">Docs</a> ·
    <a href="./docs/ARCHITECTURE.md">Architecture</a> ·
    <a href="./docs/SECURITY.md">Security</a> ·
    <a href="#verified-base-mainnet-contracts-chain-id-8453">Contracts</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Network-Base_Mainnet_(8453)-0000FF?style=flat-square" alt="Base Mainnet" />
    <img src="https://img.shields.io/badge/Smart_Accounts-Coinbase_CDP-111827?style=flat-square" alt="Coinbase CDP" />
    <img src="https://img.shields.io/badge/Swaps-LI.FI_%2B_0x_v2-111827?style=flat-square" alt="LI.FI and 0x" />
    <img src="https://img.shields.io/badge/Vaults-Morpho_Blue-111827?style=flat-square" alt="Morpho Blue" />
    <img src="https://img.shields.io/badge/Contracts-Verified_174_Tests-16a34a?style=flat-square" alt="Verified Contracts" />
  </p>
</div>

---

## Product Showcase (Base Mainnet)

| Home Wallet & Tokenized Stocks | Curated Morpho Vaults |
| :---: | :---: |
| <img src="./assets/01-home-wallet.png" alt="Fazer Home Wallet on Base Mainnet" width="100%" /> | <img src="./assets/02-vaults.png" alt="Fazer Morpho Vaults on Base Mainnet" width="100%" /> |
| **Social Payments by Handle** | **Swap USDC & Tokenized Stocks** |
| <img src="./assets/03-social-pay.png" alt="Fazer Social Pay on Base Mainnet" width="100%" /> | <img src="./assets/04-swap.png" alt="Fazer Swap on Base Mainnet" width="100%" /> |

---

## Quick Summary (For Users & AI Agents)

| Capability | Exact Implementation on Base Mainnet (`8453`) |
| --- | --- |
| **Wallet Infrastructure** | Coinbase Developer Platform (CDP) Smart Accounts with CDP Paymaster gas sponsorship; provider-managed server-coordinated keys (never exportable to browsers or extensions) |
| **Supported Assets** | Base `USDC` (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`), native `ETH`, and **246 live B20 Coinbase Tokenized Stocks** (e.g. `AAPL`, `NVDA`, `TSLA`, `GOOGL`, `MSFT`, `AMZN`, `META`, `NFLX`, `AMD`, `PLTR`, `ORCL`, `MSTR`, `NOW`, `CRCL`, `SNDK`, `SPCX`, `ANT`, `MCD`) |
| **Swap Engine** | Primary aggregator: **Jumper / LI.FI** (`https://li.quest/v1`) with **0x v2 AllowanceHolder** (`https://api.0x.org/swap/allowance-holder/price`) fallback; direct and 2-step stock-to-stock settlement via `USDC`; server-signed quotes, slippage and price-impact checks |
| **Vaults & Yield** | **Morpho Blue** curated vaults on Base Mainnet: supply `USDC` to earn yield, supply tokenized stocks as collateral, borrow `USDC`, repay debt, and withdraw collateral |
| **Social Payments** | Send `USDC`, `ETH`, or tokenized stocks to **X**, **Telegram**, **Discord**, **GitHub**, and **Farcaster** handles using deterministic onchain escrow keys, optional **claim passwords**, and automatic refund timers |
| **Chrome Extension** | **Side Panel only** wallet UI framed inside the isolated `fazer.pro` origin (zero private keys in extension), Passkey-first + 6-digit Payment PIN intent verification, and X profile pending-payment widget |
| **Orb and Mika** | Zero-polling **Web Push** notifications woken directly by Coinbase CDP webhooks for instant Base `USDC` and tokenized stock deposit alerts plus live Dynamic Island incoming call controls |
| **Chat & Voice Calls** | End-to-end encrypted (E2EE) direct messaging and WebRTC voice calling synchronized between the web app and the floating Orb with silent accept support |
| **Security Model** | Passkeys (WebAuthn), 6-digit Payment PIN, 2FA/2SV, App Lock, Fetch Metadata CSRF enforcement, strict per-user cache isolation, and verified Foundry escrow contracts |

---

## Core Features

### 1. Swap Engine (Exact Routing Stack)

Fazer executes Base Mainnet swaps between `USDC`, native `ETH`, and live B20 tokenized stocks using a dual-aggregator architecture:

- **Primary Router - Jumper / LI.FI (`li.quest/v1`)**: Quotes and routes Base Mainnet ERC-20 swaps across deep onchain liquidity sources.
- **Secondary Router - 0x v2 AllowanceHolder (`api.0x.org/swap/allowance-holder/price`)**: Provides indicative pricing and execution routing when used directly or for multi-hop paths.
- **2-Step Stock-to-Stock Settlement**: Swapping one tokenized stock directly for another (for example `NVDAc -> TSLAc`) settles cleanly through `USDC` when a single pool lacks sufficient depth.
- **Live Price Discovery**: Uses Coinbase's tokenized stock feed (`nav_price`) first, and automatically falls back to live cached LI.FI `/v1/token` pricing for stocks whose feed omits NAV so wallet balances, detail sheets, and swap screens stay accurate.
- **Safety Guards**: Quotes are signed server-side (`quoteToken`), enforced with configurable slippage limits, price-impact checks, and a `0.05%` mainnet protocol fee displayed transparently before confirmation.

### 2. Vaults & Yield (Morpho Blue on Base Mainnet)

Users can put idle `USDC` and tokenized stocks to work directly inside Fazer without leaving the wallet:

- **Earn Yield on USDC**: Deposit `USDC` into curated **Morpho Blue** vaults (such as Steakhouse and Gauntlet strategies) to earn continuous onchain yield.
- **Borrow Against Tokenized Stocks**: Supply supported B20 tokenized stocks as collateral and borrow `USDC` directly on Base Mainnet.
- **Manage Positions**: Repay borrowed `USDC`, withdraw collateral, and track live supply balances, borrow amounts, APY, and position health straight inside the wallet portfolio.
- **Unified Portfolio Accounting**: Active DeFi/vault positions are tracked alongside liquid wallet balances so total portfolio value reflects both held assets and deployed capital.

### 3. Social Payments & Password-Protected Claims

Pay anyone using the social identity they already use - no wallet address copy-paste required:

- **Supported Platforms**: **X (Twitter)**, **Telegram**, **Discord**, **GitHub**, and **Farcaster**.
- **Verified Numeric Identities (Never Handles Alone)**:
  - X uses the numeric user ID from `GET /2/users/me`.
  - Farcaster uses the FID verified with Sign In with Farcaster.
  - GitHub uses the numeric user ID from GitHub OAuth (`GET /user`).
  - Discord uses the user ID from Discord OAuth (`identify` scope).
  - Telegram uses the numeric ID verified via Log in with Telegram (OIDC).
- **Deterministic Escrow Keys**: Deposits are locked onchain under `keccak256(platform || uint64 accountId || 32-byte salt)`, keeping every deposit isolated and verifiable.
- **Instant Claim for Linked Accounts**: Recipients who already linked their social identity receive funds directly into their Fazer wallet.
- **Optional Claim Password Lock**: Senders can lock a payment behind a password requirement so even if a claim link is forwarded, only someone who knows the secret can claim it.
- **Automatic Refund Timers**: Unclaimed payments automatically become refundable after expiry, orchestrated by **Upstash QStash** (refunds remain functional even when escrow deposits are paused).

### 4. Chrome Extension (Side Panel + X Profile Widget)

The Fazer Chrome Extension brings onchain payments and alerts right alongside your browser without weakening key custody:

- **Side Panel Wallet (Zero Private Keys in Extension)**: The extension never stores seed phrases, private keys, or signing secrets. It frames Fazer's dedicated `/panel` and `/verify/[intentId]` views inside the isolated `fazer.pro` origin.
- **Intent-Bound Unified Verification**: Approving an extension-initiated action uses **Passkey-first (WebAuthn)** verification with a fresh intent-bound **6-digit Payment PIN** fallback inside the same isolated frame. Session cookies alone never authorize a spend.
- **X Profile Pending-Payment Card**: Viewing an X profile displays a clean **"Powered By Fazer"** card showing pending unclaimed payments and verified wallet state without running background polling loops.
- **Customizable Orb Site Controls**: Users manage built-in sites, custom domains (up to 50), or all-websites access directly inside the in-app Orb Websites drawer.

#### Meet Orb and Mika

Choose how Fazer appears on the sites you use. Orb keeps payment alerts compact. Mika adds a pixel-art companion whose gestures help you spot a deposit or follow a call while you keep browsing.

| Orb · Deposit alert | Mika · Incoming call |
| :---: | :---: |
| ![Orb showing a 5 USDC deposit](./assets/orb-receipt.png) | ![Mika with answer and decline buttons](./assets/mika-ring.png) |

#### Mika in action

| Idle | On a call |
| :---: | :---: |
| ![Mika resting on the Fazer logo at the right edge](./assets/mika-idle.png) | ![Mika wearing headphones next to the call timer and controls](./assets/mika-call.png) |
| Mika sits at the edge of your tab. Tap her for a flying kiss, drag her out of the way, or click the Fazer logo to open your wallet. | Answer a call from your tab. Mika puts on headphones, and the call bar shows who you’re talking to, how long you’ve been connected, and controls to mute or hang up. |
| **Funds received** | **Funds sent** |
| ![Mika raising a coin beside a 5 USDC receipt](./assets/mika-received.png) | ![Mika sitting quietly on the left after an outgoing payment](./assets/mika-sent.png) |
| When a USDC deposit arrives, Mika lifts a coin and the amount appears beside her. You can see what came in without opening the wallet. | After you send a payment, Mika stays quiet so a second alert won’t cover your page. Open **Activity** in your wallet to check the payment status. |

**Customize your companion** in **Settings > Extension**. Turn on **Floating Orb**, open **Customize**, and choose Orb or Mika. Mika starts at 80% size and adjusts from 60% to 100%. Choose **Orb Websites** to control where your companion appears.

#### Orb notifications and call controls

<div align="center">
  <img src="./assets/fazer-orb-demo.gif" alt="Fazer Floating Orb animated demo showing instant Base Mainnet USDC deposit, tokenized stock deposit, and incoming E2EE call" width="760" />
</div>

- **Zero Idle Polling**: The extension background worker never sits in a noisy polling loop. On Base Mainnet, **Coinbase CDP webhooks** (`POST /api/webhooks/cdp`) verify incoming ERC-20 transfer signatures, deduplicate internal Fazer flows, and immediately dispatch **Web Push** notifications to wake the Orb.
- **Asset-Aware Pills**: Instant pills show exact amounts, chain badges (`Base`), and real inline token logos for all **20 default Manage Assets tokens and stocks** (`USDC`, `ETH`, `AAPL`, `AMZN`, `AMD`, `ANT`, `CRCL`, `GOOGL`, `MCD`, `META`, `MSFT`, `MSTR`, `NFLX`, `NOW`, `NVDA`, `ORCL`, `PLTR`, `SNDK`, `SPCX`, `TSLA`), falling back cleanly to a circular **Fazer logo** for other catalog stocks.
- **Live Incoming Call Controls**: Incoming E2EE calls pop straight out of the Orb in a compact Dynamic Island pill with one-click Accept / Decline synced with the web app.

### 5. End-to-End Encrypted Chat & Voice Calls

- **E2EE Messaging**: Direct user-to-user messaging encrypted client-side before leaving the device.
- **WebRTC Voice Calls**: Low-latency voice calling integrated with the web app's top Dynamic Island and the extension's floating Orb.
- **Silent Accept & Lifecycle Sync**: Calls can be accepted without stealing tab focus, stale ring pills expire automatically, and hanging up on either side clears ringing/active states across all devices.

---

## Security & Architecture Highlights

- **Provider-Managed Smart Accounts**: Base Mainnet wallets are Coinbase CDP Smart Accounts. Private keys remain strictly inside provider infrastructure and are never exposed to the browser, client storage, or extension.
- **Defense-in-Depth Auth & Approvals**:
  - Passkey (WebAuthn) step-up bound to exact action/intent snapshots.
  - 6-digit Payment PIN with atomic per-user lockouts and rate limits.
  - Account Password (scrypt hash) with progressive lockout, 2FA/2SV, and App Lock.
  - Fetch Metadata CSRF guards in Next.js middleware (`proxy.ts`) protect every `/api` mutation.
- **Strict Data Isolation**: Client caches are scoped by both `userId` and `networkMode`, wiping sensitive state on sign-out or account switch so accounts never cross-contaminate.
- **Verified Webhook Integrity**: CDP, Circle, Discord (Ed25519), and Telegram webhook endpoints fail closed on missing or invalid signatures.

---

## Verified Base Mainnet Contracts (Chain ID 8453)

| Contract | Role | Base Mainnet Address | Verification |
| --- | --- | --- | --- |
| **FazerMultiEscrow** | Multi-Asset Escrow (`USDC`, Tokenized Stocks, Native `ETH`) | `0xB345EEb622aD2295a6fC5622b482c6ac5d84455F` | [BaseScan #code](https://basescan.org/address/0xB345EEb622aD2295a6fC5622b482c6ac5d84455F#code) · [Sourcify](https://repo.sourcify.dev/8453/0xB345EEb622aD2295a6fC5622b482c6ac5d84455F) |
| **FazerPay Escrow (Single-Asset)** *(on-chain identifier: `DotsPayEscrow`)* | Single-Asset `USDC` Escrow | `0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4` | [BaseScan #code](https://basescan.org/address/0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4#code) · [Sourcify (`exact_match`)](https://repo.sourcify.dev/8453/0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4) |
| **USDC (Base Mainnet)** | Settlement Stablecoin | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` | [BaseScan #code](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913#code) |

Compiler settings (`contracts/foundry.toml`): `solc 0.8.30`, EVM `cancun`, optimizer enabled (`200` runs).

---

## Core Base Mainnet Tokenized Stocks (B20 Equities)

Fazer supports **246 live B20 Coinbase Tokenized Stocks** on Base Mainnet (all sharing the pinned `0xb200...` contract prefix). Below are the 12 core reference contracts:

| Display Symbol | Token Symbol | Issuer / Equity | Base Mainnet Contract (8 decimals) |
| --- | --- | --- | --- |
| `AAPL` | `AAPLc` | Apple Inc. | `0xb200000000000000000000C2e324d24d7eEcd1fb` |
| `AMZN` | `AMZNc` | Amazon.com Inc. | `0xb200000000000000000000d9192b6B456483C2E8` |
| `CRCL` | `CRCLc` | Circle Internet Group Inc. | `0xB20000000000000000000019f6E7C675b73C2e4D` |
| `GOOGL` | `GOOGLc` | Alphabet Inc. | `0xb2000000000000000000002D0BA3164cc74f58B7` |
| `MCD` | `MCDc` | McDonald's Corporation | `0xb200000000000000000000d2f4cf2f7DEBB244BB` |
| `META` | `METAc` | Meta Platforms Inc. | `0xb2000000000000000000008bC8786B856E61707C` |
| `MSFT` | `MSFTc` | Microsoft Corporation | `0xB200000000000000000000Ab99cFa739E253872B` |
| `NFLX` | `NFLXc` | Netflix Inc | `0xb20000000000000000000058B8c947e44011dFE6` |
| `NVDA` | `NVDAc` | NVIDIA Corporation | `0xb20000000000000000000078ee7ce2fE4908108C` |
| `SNDK` | `SNDKc` | Sandisk Corporation | `0xb200000000000000000000397293Cb8cda9a10c5` |
| `SPCX` | `SPCXc` | Space Exploration Technologies Corp. | `0xb2000000000000000000007b9fcbd005511aCBd5` |
| `TSLA` | `TSLAc` | Tesla Inc. | `0xb2000000000000000000001e800a7f5189430cD0` |

---

## How to Verify Smart Contracts Locally

Requires [Foundry](https://book.getfoundry.sh/getting-started/installation).

```bash
git clone --recursive https://github.com/zaxcrypto/Fazer-Base-Pc.git
cd Fazer-Base-Pc/contracts
forge test
```

This compiles `DotsPayEscrow.sol` and `FazerMultiEscrow.sol` with `solc 0.8.30` and executes all **174 escrow tests** (unit, fuzz at 1,000 runs, red-team attack simulations, and 500,000-call stateful solvency invariants).

---

## Compliance & Availability

Fazer and tokenized stocks on Base are currently unavailable to U.S. users and restricted jurisdictions, enforced via a clear non-U.S. self-attestation flow and public risk disclosures on [fazer.pro](https://fazer.pro) and [fazer.pro/docs](https://fazer.pro/docs). Full public rollout across Web, Mobile App, Browser Extension, and Telegram Mini App will follow external security audits.

---

## Proprietary & License Notice

The Solidity smart contracts in `contracts/src/` are published under the MIT license (per their SPDX headers) and this repository is published for public verification, auditability, and transparency. The Fazer web application, mobile app, Chrome Extension, and backend services are proprietary software (**All Rights Reserved**).
