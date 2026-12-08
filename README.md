# unisafe-insight — read-only Uniswap v4 LP manager data for your agent

[unisafe](https://unisafe.envelop.is) managers are non-custodial smart-contract wallets, each a single NFT,
that provide liquidity to Uniswap v4 pools and earn trading fees. **Stable** keeps one fixed range per
stablecoin pool; **Volatile** lets the owner choose ranges and recenter.

This is the read-only directory edition of the unisafe plugin. It connects one remote MCP server,
`https://unisafe.envelop.is/mcp/directory` (Streamable HTTP, no authentication), and one skill.

| Part | What it does |
|---|---|
| Server `unisafe-insight` | Managers a wallet owns, operators, position history and collected fees, pools ranked by 24h fee APR, move figures, USD prices and gas cost, Think Tank strategies, and unsigned owner transactions (create, deposit, withdraw idle funds, allow or revoke an operator) |
| Skill `unisafe-insight` | What a manager is, Stable vs Volatile, fees, roles, and how to read the server's answers |

The server holds no keys, signs nothing, sends no transactions and takes no payments. Every transaction it
builds comes back unsigned with a simulation, for the owner to sign in their own wallet.

The full edition — with a local operator server that signs rebalancing operations with the user's own
operator key — is described at [unisafe.envelop.is/agents](https://unisafe.envelop.is/agents).

[Privacy](https://unisafe.envelop.is/privacy) · [Terms](https://unisafe.envelop.is/terms) · License: MIT
