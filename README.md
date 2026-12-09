# unisafe-insight — read-only Uniswap v4 LP manager data for your agent

[unisafe](https://unisafe.envelop.is) managers are non-custodial smart-contract wallets, each a single NFT,
that provide liquidity to Uniswap v4 pools and earn trading fees. **Stable** keeps one fixed range per
stablecoin pool; **Volatile** lets the owner choose ranges and recenter.

This is the read-only directory edition of the unisafe plugin. Its server is listed in the Claude directory: https://claude.ai/directory/connectors/unisafe. It connects one remote MCP server,
`https://unisafe.envelop.is/mcp/directory` (Streamable HTTP, no authentication), and one skill.

| Part | What it does |
|---|---|
| Server `unisafe-insight` | Five reads: `list_managers` (managers a wallet owns), `list_operators` (a manager's operators), `get_position_history` (positions, collected fees, events), `list_strategies` and `get_strategy` (Think Tank strategies) |
| Skill `unisafe-insight` | What a manager is, Stable vs Volatile, fees, roles, and how to read the server's answers |

Read-only: the server holds no keys, signs nothing, builds no transactions and takes no payments. Changes to a
manager — creating, funding, withdrawing, choosing operators — are made by its owner in the app at
https://unisafe.envelop.is.

The full edition — with transaction building, paid services and a local operator server — is described at [unisafe.envelop.is/agents](https://unisafe.envelop.is/agents).

[Privacy](https://unisafe.envelop.is/privacy) · [Terms](https://unisafe.envelop.is/terms) · License: MIT
