# unisafe — Uniswap v4 liquidity for your agent

[unisafe](https://unisafe.envelop.is) managers are non-custodial smart-contract wallets, each a single NFT,
that provide liquidity to Uniswap v4 pools and earn trading fees. **Stable** keeps one fixed range per
stablecoin pool; **Volatile** lets you choose ranges and recenter. This plugin lets an agent explain them,
read them and operate them.

## What is inside

| Part | What it does | Where it works |
|---|---|---|
| Skill `envelop-mcp-lp` | The product, the roles, fees, deep links; how to operate safely; every tool and error | everywhere |
| Hosted server `envelop-lp-insight` (`https://unisafe.envelop.is/mcp`, no key) | Which managers a wallet owns, position history and realised fees, operators, which pool pays best, Think Tank strategies, the Watcher, unsigned owner transactions, a manager created for USDC — and the **cloud executor**, which runs a manager on a strategy as its operator for prepaid USDC | everywhere, including claude.ai chat |
| Local server `envelop-mcp-lp` (`npx @envelop/mcp-lp`, Node 20+) | Signs as **your** operator: allocate, recenter, move liquidity, claim fees, reinvest; the autopilot | Claude Code, Cowork on desktop |
| Skill `setup-autopilot` | Walks you through running the local autopilot on your managers | where the local server runs |

## Safety

An operator — the local server, or the cloud executor — can only rebalance liquidity inside a manager. It can
**never withdraw**, change the price oracle or add another operator: the manager contract enforces that, and
its swaps and adds are checked against a Chainlink price. The owner revokes an operator with one transaction.
Never paste a private key into a chat: the local server keeps its key in an encrypted keystore on your machine,
and every owner action is a wallet signature.

## Install

```
/plugin marketplace add https://unisafe.envelop.is/.claude-plugin/marketplace.json
/plugin install unisafe@envelop
```

In claude.ai: Customize → Plugins → Add, with the same marketplace URL; then connect the
`envelop-lp-insight` connector it lists.

[Privacy](https://unisafe.envelop.is/privacy) · [For agents](https://unisafe.envelop.is/agents) · License: MIT
