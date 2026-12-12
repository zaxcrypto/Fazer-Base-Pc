# Fazer System Architecture

This document summarizes Fazer's onchain and client architecture on **Base Mainnet (Chain ID 8453)**.

---

## 1. Execution & Account Abstraction

- **Coinbase Developer Platform (CDP) Smart Accounts:** Every Fazer user receives a deterministic smart account on Base Mainnet with no exposed seed phrases.
- **Gas Sponsorship:** User operations (sends, claims, swaps, and Morpho vault actions) are sponsored via CDP Paymaster so users never need to acquire ETH for gas.
- **Approval Boundary:** Outbound financial mutations require user step-up approval (Passkey WebAuthn assertion or intent-bound 6-digit Payment PIN, plus optional TOTP 2FA and server-verified App Lock).

---

## 2. Social Escrow & Claim-Anywhere Lifecycle

Fazer separates direct transfers to existing Fazer users (`pay` / `payWithAuthorization`) from escrowed transfers to recipients who have not yet linked their social account (`deposit` / `depositWithAuthorization`).

1. **Identity Binding:** Senders target immutable platform account IDs (X numeric user ID, Farcaster FID, GitHub user ID, Discord user ID, Telegram user ID, or verified email) rather than mutable display handles. The onchain recipient key is computed as `keccak256(platform || uint64 id || salt)` so deposits to the same recipient cannot be trivially correlated onchain.
2. **Escrow Hold:** Funds lock inside `FazerMultiEscrow` (supporting USDC, allowlisted B20 tokenized equities, and native ETH) or `DotsPayEscrow` (single-asset USDC) with a sender-selected refund window between `MIN_REFUND_DELAY` (1 day) and `MAX_REFUND_DELAY` (30 days).
3. **EIP-3009 Gasless Authorization:** Relayed `payWithAuthorization` and `depositWithAuthorization` calls bind the EIP-3009 `nonce` to `keccak256(TYPEHASH, address(this), block.chainid, ...intentFields)` so neither a mempool observer nor a relayer can tamper with recipient, amount, fee, or chain.
4. **Claim Settlement (EIP-712):** After the recipient proves account ownership via platform OAuth/OIDC/SIWF (and any optional sender-set claim password offchain), the claim signer issues a short-lived EIP-712 signature bound to `(depositId, recipient, destination, deadline, chainId, verifyingContract)`. Anyone may submit `claim(...)` onchain; the contract enforces `block.timestamp <= deadline` and `block.timestamp < d.refundAt`.
5. **Automatic Refund:** Once `block.timestamp >= d.refundAt`, claims permanently close and `refund(depositId)` returns 100% of `amount + fee` to `d.sender`. Refunds remain callable by anyone even while the contract is paused.

---

## 3. Protocol Fee & Solvency Guarantees

- **Protocol Fee:** 0.05% (5 bps) on Base Mainnet sends and swaps.
- **Onchain Fee Ceiling:** Enforced in contract code at `MAX_FEE_BPS = 100` (1% maximum) for direct `pay`/`deposit`, plus a flat `MAX_AUTH_GAS_FEE = 100_000` base-unit recovery allowance on EIP-3009 calls strictly capped below `total`.
- **Fee-on-Transfer Safety:** `FazerMultiEscrow` credits deposits using `balanceAfter - balanceBefore` and tracks `heldTotal[token]` across every deposit, claim, and refund so the contract balance can never fall below total outstanding obligations.

---

## 4. Tokenized Stocks, Swaps & Morpho Vaults

- **Swaps:** Base Mainnet swaps between USDC, ETH, and 12 live B20 tokenized equities (`AAPLc`, `AMZNc`, `CRCLc`, `GOOGLc`, `MCDc`, `METAc`, `MSFTc`, `NFLXc`, `NVDAc`, `SNDKc`, `SPCXc`, `TSLAc`) route via LI.FI with live market valuation and ERC-8021 builder attribution.
- **Morpho Vaults & Borrow Markets:** Users supply idle USDC into curated Morpho Blue yield vaults and access tokenized-stock collateral markets on Base Mainnet, verified via onchain multicall reads.

---

## 5. End-to-End Encrypted Messaging & Voice Calls

- **Client-Side Key Management:** Chat identity keys are provisioned client-side with WebCrypto and backed up as PIN-encrypted ciphertext.
- **Fail-Closed UI Gate:** Chat surfaces remain locked behind the PIN boundary until key readiness resolves, preventing inbox or thread metadata leakage.
- **Encrypted Voice Calls:** WebRTC audio calls negotiate per-conversation encrypted signaling payloads across Web and the Chrome Extension Orb.
