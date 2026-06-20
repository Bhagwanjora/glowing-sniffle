---
description: A timelocked safety path to recover funds.
---

# Emergency Exit

Emergency Exit is a safety mechanism that lets users withdraw funds from the shielded pool if normal operations are ever disrupted.

## Why It Exists
Privacy systems rely on supporting infrastructure (such as relayers). Emergency Exit ensures that even in a degraded state, your funds remain recoverable directly from the on-chain contract.

## How It Works
The `EmergencyExit` contract provides a withdrawal path governed by a timelock. It's a backstop, not an everyday flow — for normal use, [Unshield](shield-unshield-transfer.md) is the right path.

> The current emergency-exit controls and their timelock parameters are covered under [Security & Audits](../security/security-and-audits.md).
