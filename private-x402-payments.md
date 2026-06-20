---
description: A privacy layer over the x402 payment standard.
---

# Private x402 Payments

x402 is a payment standard that lets clients and autonomous agents pay for resources directly over HTTP, reviving the long-reserved `402 Payment Required` status code. It's ideal for machine-to-machine and AI-agent payments — but x402 payments settle on public chains.

Lacuna adds privacy on top: agents and services can pay through the shielded pool, so the payment settles without exposing the payer, the amount, or the relationship between counterparties.

## What This Enables
* Confidential pay-per-use API and data access.
* Private machine-to-machine settlement at scale.
* Agents that transact without broadcasting their strategy.

```ts
// A private x402 payment from an agent
await wallet.payX402({
  endpoint: "https://api.example.com/resource",
  amount: "5",
  token: "USDC",
});
```

Lacuna is infrastructure here: any agent or service can integrate private x402 payments via the [SDK](../developers/sdk.md).
