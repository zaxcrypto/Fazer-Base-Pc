# Fazer - Public Smart Contracts & Technical Verification

**Fazer** ([fazer.pro](https://fazer.pro)) is an onchain social payment app built on **Base Mainnet (Chain ID 8453)**. 

<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/12bace69-d4a4-49fa-b6dd-2d6cfc11eaba" />

Users can send USDC or Base tokenized stocks to X, Discord, Telegram, Email, and GitHub handles with optional claim passwords and automatic refund timers, swap into tokenized equities via LI.FI, borrow and earn yield on Morpho vaults, message and call over end-to-end encrypted chat, and pay directly across X with the Fazer Chrome Extension and floating Fazer Orb - all powered by Coinbase Developer Platform (CDP) Smart Accounts and CDP Paymaster gas sponsorship.

This public repository contains Fazer's verified Base Mainnet escrow smart contracts, full Foundry unit/fuzz/red-team/invariant test suite, and technical architecture and security documentation for judges, auditors, and public verification.

- **Live App:** [https://fazer.pro](https://fazer.pro)
- **Technical Documentation:** [https://fazer.pro/docs](https://fazer.pro/docs)
- **Architecture Overview:** [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
- **Security Audit Summary:** [docs/SECURITY.md](./docs/SECURITY.md)

---

## Verified Base Mainnet Contracts (Chain ID 8453)

| Contract | Role | Base Mainnet Address | Verification |
|---|---|---|---|
| **FazerMultiEscrow** | Multi-Asset Escrow (USDC, Tokenized Stocks, Native ETH) | `0xB345EEb622aD2295a6fC5622b482c6ac5d84455F` | [BaseScan #code](https://basescan.org/address/0xB345EEb622aD2295a6fC5622b482c6ac5d84455F#code) · [Sourcify](https://repo.sourcify.dev/8453/0xB345EEb622aD2295a6fC5622b482c6ac5d84455F) |
| **FazerPay Escrow (Single-Asset)** *(on-chain identifier: `DotsPayEscrow`)* | Single-Asset USDC Escrow | `0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4` | [BaseScan #code](https://basescan.org/address/0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4#code) · [Sourcify (`exact_match`)](https://repo.sourcify.dev/8453/0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4) |
| **USDC (Base Mainnet)** | Settlement Stablecoin | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` | [BaseScan #code](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913#code) |

Compiler settings (`contracts/foundry.toml`): `solc 0.8.30`, EVM `cancun`, optimizer enabled (`200` runs).

---

## Integrated Base Mainnet Tokenized Stocks (12 Live B20 Equities)

| Display Symbol | Token Symbol | Issuer / Equity | Base Mainnet Contract (8 decimals) |
|---|---|---|---|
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
| `SPACEX` | `SPCXc` | Space Exploration Technologies Corp. | `0xb2000000000000000000007b9fcbd005511aCBd5` |
| `TSLA` | `TSLAc` | Tesla Inc. | `0xb2000000000000000000001e800a7f5189430cD0` |

---

## How to Verify Locally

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
