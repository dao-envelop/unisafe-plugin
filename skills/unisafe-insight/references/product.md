# What unisafe managers are

The app is https://unisafe.envelop.is.

## The one-paragraph version

A **Manager** is a smart-contract wallet deployed for its owner, which is itself a singleton ERC-721 — one
NFT, token id 1. Whoever holds that NFT controls the wallet: every token on it and every open Uniswap v4
position. It is non-custodial: no admin, no shared vault, no one else who can move the funds. It holds a
list of hookless Uniswap v4 pools, provides liquidity to them and earns trading fees. A 10% protocol fee is
taken only from fees earned; there is no deposit or withdrawal fee, and creating a manager costs gas only.

## Two products, chosen at creation

| | **Stable** | **Volatile** |
|---|---|---|
| For | Pegged pairs (USDC/USDT…) | Any v4 pair (ETH/USDC…) |
| Range | One fixed range per pool, set at creation | Chosen per allocation; several ranges per pool |
| Compounding | `reinvest` | allocate the claimed fees |
| Repositioning | none — the range is fixed | `recenter`, and moves into another of its pools |

A Stable pool whose price has left its fixed range takes no new two-sided deposits until the price returns.

## Roles

- **Owner** (the NFT holder): creates, funds, withdraws, allows or revokes operators, sets the price oracle.
  Owner actions are signed by the owner's wallet — in the app, or as an unsigned transaction from the
  `prepare_*` tools of this server.
- **Operator** (an address the owner allowed): allocates idle balance, recenters, moves, claims and
  reinvests — one operation per transaction. The contract never lets an operator withdraw, change the
  oracle or add another operator. Operator swaps and adds are checked against a Chainlink price by the
  manager's oracle; the owner's own actions are not.

## Fees and the two figures

- **Pool APR · plan** — the pools' trading fees over the last 24 hours over their TVL, annualized and
  weighted by the money in each pool. It describes the pools, not the owner's positions, and moves with
  single large swaps.
- **Earned · fact** — fees this manager made and kept (collected plus accruing, less the protocol fee).
  This answers "how am I doing".
- A gap between them is expected: a position out of range earns nothing while the pool APR stays positive.
- `≥` in front of Earned marks managers created before contract v2.1 (September 2026), whose recenter and
  reinvest did not emit the realised amount: the figure is a lower bound.

## Things newcomers run into

- Chains: Ethereum, Unichain, Arbitrum One and Base. Funds must already be on the manager's chain.
- The pool list (up to 32) is fixed at creation; another pool means another manager.
- Managers are not upgradeable: a manager keeps the contract version it was created with.
- Tokens that belong to no configured pool show up as recoverable idle balance and go out on withdrawal.
- Retiring a manager requires it to be empty.

## Think Tank strategies

Tested liquidity strategies published at https://unisafe.envelop.is/strategies and through
`list_strategies` / `get_strategy`: pair, network, backtest, the live paper run, a playbook and the manager
template. A backtest is a test result, not an expected return.

## Links

```
https://unisafe.envelop.is/app                                          managers this wallet owns
https://unisafe.envelop.is/app?strategy=<slug>                          create a manager for a strategy
https://unisafe.envelop.is/manager/<chainId>/<address>                  the manager
https://unisafe.envelop.is/manager/<chainId>/<address>/deposit          fund it
https://unisafe.envelop.is/manager/<chainId>/<address>/withdraw         withdraw (owner only)
https://unisafe.envelop.is/manager/<chainId>/<address>/operators        operators and oracle
```
