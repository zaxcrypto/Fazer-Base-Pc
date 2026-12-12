# Fazer Smart Contract Security Summary

This document summarizes our internal read-only smart contract security audit of Fazer's Base Mainnet escrow contracts (`FazerMultiEscrow.sol` and `DotsPayEscrow.sol`).

---

## Verification & Test Coverage

- **Verified Contracts (Base Mainnet - Chain ID 8453):**
  - `FazerMultiEscrow` (`0xB345EEb622aD2295a6fC5622b482c6ac5d84455F`) - verified on BaseScan (`v0.8.30+commit.73712a01`, 200 runs) and Sourcify.
  - `DotsPayEscrow` (`0x2dF9C51d9909Faa8b3e33fc1508ea316a1417FF4`) - exact-match verified on Sourcify (`solc 0.8.30`, 200 runs).
- **Automated Foundry Suite:**
  - `DotsPayEscrow.t.sol` (48 unit & fuzz tests)
  - `DotsPayEscrowInvariants.t.sol` (14 boundary & pause-proof refund invariants)
  - `FazerMultiEscrow.t.sol` (91 multi-asset, native ETH, FoT, EIP-3009, and red-team tests)
  - `FazerMultiEscrowInvariants.t.sol` (2 stateful invariant suites: 1,000 runs x 500,000 calls, 0 reverts)
  - `RedTeamEscrow.t.sol` (19 adversarial replay, front-run, malleability, and reentrancy tests)
  - **Total in this repo:** 174 tests, 0 failures, 0 skipped (235/235 across the full internal monorepo suite).

---

## Key Onchain Security Controls

- **Reentrancy & Transfer Safety:** `ReentrancyGuard` on all state-mutating external functions, strict Checks-Effects-Interactions ordering, and OpenZeppelin `SafeERC20`.
- **Signature & Replay Isolation:** EIP-712 domain separation binds `chainId`, `address(this)`, and distinct contract domain names (`"DotsPayEscrow"` vs `"FazerMultiEscrow"`). OpenZeppelin `ECDSA.recover` rejects high-`s` malleable signatures. EIP-3009 nonces bind all intent fields including chain and contract address.
- **Claim vs. Refund Non-Overlap:** `claim()` reverts when `block.timestamp >= d.refundAt`; `refund()` reverts when `block.timestamp < d.refundAt`. Refunds remain callable by anyone even while `paused()`.
- **Two-Step Ownership:** Both contracts inherit `Ownable2Step` so ownership cannot be accidentally transferred to an unowned address.

---

## Internal Audit Findings Summary

| Severity | Count | Summary |
|---|---|---|
| Critical | 0 | None found. |
| High | 0 | None found. |
| Medium | 1 | **M-1 (Centralization / Key Custody):** A single `claimSigner` key authorizes `claim()` for currently `Held` deposits before `refundAt` (cannot touch already-claimed, refunded, or expired deposits, and cannot pull user wallets). **Roadmap:** Transfer `owner` to a Safe multisig behind a timelock and migrate `claimSigner` to KMS/HSM custody prior to scaling TVL. |
| Low | 3 | **L-1:** Legacy `DotsPayEscrow` does not adjust for fee-on-transfer tokens on `pay`/`deposit` (non-issue for Base USDC; resolved in `FazerMultiEscrow._pullIn`). **L-2:** Native ETH `refund()` to a rejecting contract reverts (standard push-transfer behavior; does not affect other deposits). **L-3:** `MAX_AUTH_GAS_FEE` is fixed at `100_000` base units (bounded strictly below `total` and user-signed inside the EIP-3009 nonce). |
| Informational | 2 | **I-1:** Initial `Ownable2Step` owner is an EOA pending multisig handoff. **I-2:** `setClaimSigner` takes effect immediately for emergency key rotation. |

---

## Responsible Disclosure

To report a security vulnerability privately, please contact **hello@fazer.pro**. Please include reproduction steps, affected contract or component, and impact assessment. Do not disclose vulnerabilities publicly before coordinated remediation.
