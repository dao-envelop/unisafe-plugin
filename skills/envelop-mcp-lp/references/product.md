# What unisafe managers are, and the life of one

Read this when the human is meeting the product for the first time, when they ask what any of these
words mean, or when the thing they want is something **only the owner can sign**. The app is
https://unisafe.envelop.is.

## The one-paragraph version

A **Manager** is a smart-contract wallet deployed just for its owner, which is itself a singleton ERC-721
— one NFT, token id 1. Whoever holds that NFT controls the wallet: every token sitting on it and every
open Uniswap v4 position. (The marketing speaks of stablecoins because that is the Stable product; a
Volatile manager holds whatever its pools trade — ETH, WBTC, USDC.) It is non-custodial in the strict sense: no admin, no shared vault, no
one else who can move the funds. It holds an allow-list of hookless Uniswap v4 pools, provides liquidity
to them, and earns trading fees. A 10% protocol fee is taken **only from the fees earned** — there is no
deposit or withdrawal fee, and creating a manager costs nothing but gas.

## Two products, chosen at creation and never changed

The kind is on-chain (`ORACLE_TYPE()`: `3000` = Stable, `3001` = Volatile), not a naming convention —
`get_manager_config` reports it as `oracleType`.

| | **Stable** | **Volatile** |
|---|---|---|
| For | Pegged pairs (USDC/USDT…) | Any v4 pair (ETH/USDC…) |
| Range | One fixed range per pool, set when the manager is created | Chosen per allocation; several ranges per pool are fine |
| Positions | One per pool | Keyed by a salt the caller chooses; the app and this server derive it from the range (same range tops up, a different range opens a new position), but a recentered position keeps its old salt |
| Compounding | `reinvest` | none — compound by allocating the claimed fees |
| Repositioning | none — the range is frozen | `recenter`, and `moveLiquidity` into another of its pools |
| Feel | Lower-touch, steady fees | More control, more active |

A Stable manager whose price has left its fixed range takes no new two-sided deposits into that pool until
the price comes back (the app stops them; the contract would accept a one-sided add). That is by design, not
a fault — and it is the single biggest reason to reach for Volatile.

A third kind, `3002` (Open Volatile, pools with hooks), exists in the contracts but is **not deployed** on
any network and not supported by the app or these servers.

## The life of a manager

Ownership is the dividing line: **owner** does everything, an **operator** (which is what the local
server is) may only move liquidity around inside the manager. Owner steps need the owner's wallet to sign:
either in the browser (hand the human the link) or as an **unsigned transaction from the hosted server**
(`insight/prepare_*`) that the owner signs in their own wallet. Only the steps marked *browser only* have no
hosted tool.

| Step | Where | What happens | Who may |
|---|---|---|---|
| **Create** | browser — `/app` → **Create** (deep links `/app?create=stable`, `/app?create=volatile`, `/app?strategy=<slug>`); or `insight/prepare_create_manager` (any wallet sends it and pays gas, mainnet included); or `insight/quote_create_manager` → `insight/create_manager` (Envelop's relayer sends it, ≈$0.10 USDC through x402; Base, Arbitrum, Unichain) | Picks type, name, chain and up to **32 pools**; the factory deploys a clone and mints the NFT to the owner, with the protocol's price oracle already wired. Cost: gas, or the relayer's USDC price | anyone (the NFT goes to the chosen owner) |
| **Fund** | browser — `/manager/<chainId>/<address>/deposit`; or `insight/prepare_deposit` | A plain ERC-20 `transfer` onto the manager. No approval step; the balance sits **idle** until allocated | anyone can send funds in |
| **Allocate** | `/manager/<chainId>/<address>/allocate`, or `propose_allocate` here | Turns idle balance into positions — one **leg** per pool, all in a single transaction. A leg may pre-swap one side into the other so a single token can fund both | owner **or operator** |
| **Monitor** | `/manager/<chainId>/<address>`, or `list_positions` | Total value managed, how many positions are in range, the pool APR (plan) beside fees actually earned (fact), per-position **uncollected** fees, and on demand the impermanent loss versus having simply held | anyone (it is public chain data) |
| **Review earnings** | position card → *Load history*, or `insight/get_position_history` on the hosted server | What a position opened with and what it has earned **since**, plus the timeline of collects/reinvests/recenters. The only source of realised fees — uncollected fees are reset by every collect | anyone (it is public chain data) |
| **Collect / compound** | position card → Collect fees, or `propose_claim_fees` / `propose_reinvest` | `claimFees` moves earned fees to idle; `reinvest` (Stable) puts ~90% of them straight back into the same position | owner **or operator** |
| **Recenter** | position card → Recenter, or `propose_recenter` | Volatile only: remove → optional balancing swap → re-add at a new range, in one transaction | owner **or operator** |
| **Move** | `propose_move` (and `insight/rank_pools` / `insight/suggest_move` on the hosted server to decide) | Volatile only: free a position and re-deploy it in **another of the manager's pools**, in one transaction — instead of withdraw-then-allocate. Only into a pool the manager was created with. The move is funded by what the position frees: share one currency with the destination and only that side re-deploys, the other waits idle. A destination sharing **no** currency is reachable only on a manager created from v2.2 — the move then bridges through another of its pools (`bridge` in the plan); older managers refuse it | owner **or operator** |
| **Withdraw** | browser — `/manager/<chainId>/<address>/withdraw` (positions and idle); `insight/prepare_withdraw` for **idle balance only** | Idle goes out directly; positions are unwound and the other side swapped into the token they choose (that swap pays the pool's own fee). To any address | **owner only** |
| **Operators** | browser — `/manager/<chainId>/<address>/operators`; or `insight/prepare_set_operator` | `setOperator(addr, true/false)` | **owner only** |
| **Hand over / retire** | *browser only* — `/manager/<chainId>/<address>/operators`, Advanced mode, Danger zone | Transferring the NFT transfers the funds and the positions with it, and revokes every operator. "Burn" is a transfer to the dead address; the app allows it only once the manager is empty | **owner only** |

## Roles

- **Owner** — holds the NFT. Withdraws, sets operators, wires the price oracle, sets the NFT artwork
  descriptor, transfers or retires the manager. Everything an operator can do, they can do too.
- **Operator** — addresses the owner authorizes with `setOperator(addr, true)` from
  `/manager/<chainId>/<address>/operators` (or `insight/prepare_set_operator`). May `allocate` / `claimFees`
  on both kinds, `allocateFrom` / `reinvest` on Stable, `recenter` / `moveLiquidity` on Volatile — **one
  operation per transaction**. May **not** withdraw funds, add operators, change the oracle, or move the NFT.
  One owner transaction revokes them, and a transfer of the NFT revokes all of them. **This server is an operator** — that is the whole trust model, and it is
  why letting an agent drive is a bounded risk rather than an act of faith.
- **Treasury** — the protocol address that receives the 10% cut of earned fees. Fixed in the
  implementation; nobody sets it per manager.

## The price oracle (why an operator's action can be refused)

Every operator action that swaps **or adds liquidity** is checked against the manager's price oracle and
fails closed: the swap price within `maxDeviationBps` of the reference, the pool's spot price within
`maxSpotDeviationBps`, a Volatile range's midpoint within `maxMidOffsetBps`, and a fresh Chainlink feed for
**both** currencies (plus the sequencer being up, on L2s). The **owner's** own actions bypass it. Managers
are created with the protocol's oracle (one per network, run by Envelop) already wired; the owner can swap
it for another or unset it (`setPriceOracle`, on the Operators page) — unset, an operator can do nothing.
A missing feed is added by **Envelop** (the oracle's owner), not by the manager's owner. Within those
tolerances an operator's action can still cost a little slippage; that, gas and idle capital are the
bounded downside of authorizing one. Triage for each refusal is in [errors.md](errors.md).

## Money, and the plan-versus-fact pair

- No deposit fee, no withdrawal fee. Creating a manager costs gas only.
- **10%** of *earned trading fees* goes to the protocol treasury whenever they are realised — claim,
  reinvest, recenter, move or withdraw; the other 90%
  stays in the manager. The live number is the manager's `protocolFeeBps` — quote that, not this line, if
  they ask about their specific manager.
- The app shows **two** figures per manager, and they answer different questions. Say which one you mean:
  1. **Pool APR · plan** — the pools' trading fees over the last 24 hours (the Uniswap gateway's rolling
     figure), over their TVL, annualized, weighted across the manager's pools by the money in each. The
     window (`· 24h`) is the same on every network; it is responsive and jumpy — one large swap moves it.
     It describes the pools, not the user's positions.
  2. **Earned · fact** — fees this manager actually made **and kept**: already collected plus still
     accruing, **less the protocol fee**, in dollars, and the same amount annualized against what was
     put in. This is the answer to "how am I doing"; the plan is the answer to "what can I expect".
     The cut is subtracted from the uncollected part too — it is taken the moment anything realises
     those fees, so counting them whole would make the figure fall every time an operator worked. On a
     position card in Advanced mode the figure is broken out: unclaimed, collected, and the fee.
  A gap between them is information, not a fault: a position out of range earns nothing while the pool
  APR stays positive, and a position opened yesterday has barely earned.
- **`Earned` prefixed with `≥` is understated** — and only on managers created before contract v2.1
  (September 2026), whose `recenter` and `reinvest` realised accrued fees without emitting the amount. The
  money is not lost, the accounting is. The breakdown shows the gap as a `compounded` line with no amount,
  and the `fees vs impermanent loss` chart drops its net verdict on such a position. Say "at least", never
  quote it as exact. Managers created since v2.1 emit `FeesCollected` on every realisation and carry no `≥`.
- **The NFT card.** Managers created from v2.2 (October 2026) draw two figures: the open positions'
  liquidity at the live pool price and the unclaimed fees net of the 10% — no APR; a token it cannot price
  is marked unpriced. Older managers draw the previous card with a `~APR` of uncollected fees (it collapses
  after every claim, reinvest or recenter); the owner can switch with `setPositionDescriptor`. Point users
  at the site figures for returns.

## What a newcomer runs into

- **Chains**: Ethereum, Unichain, Arbitrum One and Base in production, plus Unichain Sepolia for testing.
  Funds must already be on the manager's chain — nothing here bridges.
- **The pool list is frozen at creation** (up to 32, hookless only). There is no add-a-pool flow; a manager
  that needs another pool is a new manager.
- **Managers are not upgradeable.** A manager keeps the contract version it was created with; features of
  a later version (the v2.2 move bridge, for one) reach only managers created after it.
- **A Stable manager's range is frozen too** — see above.
- **Tokens sent that belong to no configured pool** are not lost: they show up as recoverable idle and go
  out directly on withdrawal.
- **On testnets there is no pool discovery**, so pools have to be entered manually at creation.
- **Retiring a manager requires it to be empty**, and the NFT can never be sent to the zero address.
- **Lite vs Advanced mode** in the app changes only how much is shown — never what is called. The danger
  zone, raw ticks and per-position withdrawal sources exist only in Advanced.

## Strategies and the Watcher

- **Envelop Think Tank strategies** — tested liquidity strategies published at
  https://unisafe.envelop.is/strategies (and `insight/list_strategies` / `insight/get_strategy`): pair,
  network, backtest, the live paper run, a playbook, and the manager template to create one with
  (`/app?strategy=<slug>`, or `strategy` in `insight/prepare_create_manager` / `quote_create_manager`).
  Tested, not promised — never quote a backtest as an expected return.
- **The Envelop Watcher** — follows a manager's strategy and messages the owner in Telegram when it calls
  for a step. Mode `owner`: the owner signs each step; mode `agent`: the owner's own agent acts and the
  Watcher checks it. Envelop holds no key. Paid in USDC through x402 at the price `insight/watch_terms`
  returns (`priceUsdc` 0 = free beta); subscribing takes an EIP-712 signature by the manager's owner
  (`insight/watch_prepare` → `watch_subscribe`).

## Handing over to the browser

Deep links, with `<chainId>` and `<address>` from `get_status` / the manager page:

```
https://unisafe.envelop.is/app                                          all managers this wallet owns
https://unisafe.envelop.is/app?strategy=<slug>                          create a manager for a Think Tank strategy
https://unisafe.envelop.is/manager/<chainId>/<address>                  the manager itself
https://unisafe.envelop.is/manager/<chainId>/<address>/deposit          fund it
https://unisafe.envelop.is/manager/<chainId>/<address>/allocate         allocate by hand
https://unisafe.envelop.is/manager/<chainId>/<address>/withdraw         withdraw (owner only)
https://unisafe.envelop.is/manager/<chainId>/<address>/operators        operators, oracle, danger zone
```

Say plainly which of the two of you does the next step. "I can allocate that once you've authorized this
operator address on the Operators page" is the shape of a good answer; quietly failing at something only
the owner can do is not.
