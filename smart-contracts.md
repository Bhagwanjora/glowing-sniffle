---
description: The on-chain contracts that hold and verify everything.
---

# Smart Contracts

Lacuna's on-chain logic is a small set of audited contracts. The current deployment is on the Ethereum **Sepolia** testnet.

## The Contracts
* **PrivacyPoolV2** — the shielded pool: holds deposits, accepts proofs, tracks nullifiers.
* **Groth16 Verifier(s)** — verify the zero-knowledge proofs for shield / transfer / unshield.
* **EmergencyExit** — timelocked safety withdrawal path.
* **Governance** — protocol governance controls.

Full addresses are listed under [Contract Addresses & Deployments](../resources/contract-addresses.md).

> Mainnet deployment follows the completion of the on-device-proving re-audit — see the [Roadmap](../resources/roadmap.md).
