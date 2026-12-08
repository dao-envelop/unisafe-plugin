---
name: unisafe-insight
description: Explains Envelop unisafe (unisafe.envelop.is) Uniswap v4 LP managers and reads them through the read-only unisafe-insight MCP server — what a Manager NFT is, Stable vs Volatile, fees, owner and operator roles, which managers a wallet owns, position history and collected fees, operators, and Think Tank strategies. Use on "unisafe", "manager NFT", "position history", "Think Tank strategy", "think-tank/", or any unisafe-insight tool call.
metadata:
  version: 1.0.0
  server: unisafe-insight (https://unisafe.envelop.is/mcp/directory)
---

# unisafe LP managers, read-only

The `unisafe-insight` server reads public data about unisafe managers. It is read-only: it holds no keys,
signs nothing, builds no transactions and takes no payments. Product details are in
[references/product.md](references/product.md).

## The product in short

- A **Manager** is a smart-contract wallet that is itself a single NFT. Whoever holds the NFT (the
  **owner**) controls the tokens and positions inside it. Non-custodial, no admin, no shared vault.
- It provides liquidity to a fixed list of up to 32 hookless Uniswap v4 pools, chosen when it is created,
  and earns trading fees. No deposit or withdrawal fee; 10% of *earned fees* goes to the protocol.
- **Stable** = one fixed range per pool. **Volatile** = ranges chosen per allocation, with recenter and
  moves between the manager's own pools.
- An **operator** is an address the owner allows to rebalance (allocate, recenter, move, claim, reinvest).
  The contract never lets an operator withdraw.
- Chains: Ethereum (1), Unichain (130), Arbitrum One (42161), Base (8453).

## Reading

| Question | Tool |
|---|---|
| Which managers does this wallet own? | `list_managers(owner)` |
| Who may operate this manager? | `list_operators(chainId, manager)` |
| What has a position earned, and when did it open? | `get_position_history(chainId, manager, salt?)` |
| Strategies | `list_strategies`, `get_strategy(id)` |

- Amounts are raw base units as decimal strings (USDC 1.5 = `"1500000"`).
- History answers carry `source` and `indexed_to_block`; an index behind the block in question says so.
- A backtest or paper run of a strategy is a test result, not a forecast. Live pool APRs are shown in the
  app, on each manager's page.
- An empty list is an answer; a source that cannot answer returns an error instead.

## Changes to a manager

Creating a manager, depositing, withdrawing and allowing or revoking an operator are the owner's actions in
the app; this server has no tool for them. The pages:

- all managers of a wallet, and creating one: https://unisafe.envelop.is/app
- a manager: `https://unisafe.envelop.is/manager/<chainId>/<address>` (deposit, withdraw and operators are
  on its pages)
- creating a manager for a Think Tank strategy: `https://unisafe.envelop.is/app?strategy=<slug>`

## What this edition does not include

Transaction building, rebalancing by an operator and the paid services belong to the full edition, described
at https://unisafe.envelop.is/agents; none of them is part of this plugin.
