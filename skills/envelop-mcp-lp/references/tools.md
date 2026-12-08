# Tool reference

Every amount is a **raw base-unit decimal string** (`"1000000"` = 1 USDC). Read `decimals` from
`get_manager_config` before sizing anything. Every result is JSON; bigints come back as decimal strings.

All chain-scoped tools take `chainId`. `execute_*` does **not** — the intent carries its own chain.
Except `get_pool_price`, every tool that takes a `manager` refuses one that isn't whitelisted for that
chain (`reason: "manager_not_whitelisted"`).

## Status

**`get_status`** — no params. `version`, config path, `operator`, `walletSource`, `walletDir`,
`walletError?`, `policy`, `intentTtlBlocks`, `frontend`, and `chains: [{ chainId, name, execute,
intentTtlBlocks, managers: [{ manager, label, type, authorized }], balance?: { wei, eth, symbol, gasPrice,
estimatedOps } }]` — `chains[].intentTtlBlocks` is that chain's live intent lifetime.
Two traps: when the server is unconfigured it returns `{ configured: false, next: [...] }` and **only
three tools exist at all** (see [setup.md](setup.md)); when there is no wallet, each chain has no
`balance` and an empty `managers` (authorization cannot be read without an address).

**`list_chains`** — no params → `[{ chainId, execute, rpcHost, rpcError?, managers }]`. Only the RPC
**host** is ever returned; the URL holds the human's provider key and stays server-side.

## Reads

| Tool | Params | Returns |
|---|---|---|
| `get_manager_config` | `chainId`, `manager` | `owner`, `protocolFeeBps`, `treasury`, `oracleType` (3000 = Stable, 3001 = Volatile; 3002 = Open Volatile exists in the contracts but is not deployed or supported here), `priceOracle`, `name`, `managed: [{ currency, decimals, symbol, idle }]`, `pools` |
| `list_positions` | `chainId`, `manager` | Compact salt-keyed list with amounts, **uncollected** fees, ticks and `sqrtPriceX96` — the salts are the inputs to recenter / move / claim / reinvest |
| `get_pool_price` | `chainId`, `currency0`, `currency1`, `fee` (pips: 500 = 0.05%), `tickSpacing`, `hooks?` | `{ poolId, hasSource, sqrtPriceX96, tick, lpFee, liquidity }`. `hasSource: false` means the chain has no `StateView` — allocate cannot size `minLiquidity` there |
| `oracle_status` | `chainId`, `manager` | `{ oracle, wired, maxDeviationBps, maxSpotDeviationBps, maxMidOffsetBps, feeds: [{ currency, aggregator, heartbeat }], sequencerUptimeFeed, sequencerGracePeriod, source }` — the guard on **every** operator swap and add: swap price, pool spot, range midpoint, and a feed per currency (a currency missing from `feeds` is a future `operator_no_oracle_feed`). Call it before any operator propose |

### What is deliberately NOT here any more

History, realised fees, operator lists and pool ranking live on the hosted server
**`envelop-lp-insight`** at **`https://unisafe.envelop.is/mcp`** (Streamable HTTP, no auth, no key),
which you connect alongside this one — see [setup.md](setup.md). It holds no key and cannot sign, so it
can be shared, cached and scaled; this server holds the key and does nothing else.

That split is the point rather than tidiness. After it, this process's operator tools make **no outbound
HTTP call except RPC**; only the autopilot tools (`get_brief`, `list_candidates`, `execute_candidate`) also
read prices and history from the hosted server — numbers that steer which step is proposed, never calldata.
So "a remote service cannot hand you calldata to sign" is a property of the architecture, not a promise. The remote service can suggest; every number
it suggests is re-derived here against chain state, put through the policy, simulated, and only then
signed.

Tools on that server are written below with an `insight/` prefix, to keep them apart from the ones this
server registers — the prefix is not part of their name.

| Question | What answers it now |
|---|---|
| Which managers does this wallet own? | `insight/list_managers` — every Stable and Volatile manager the address owns now, on every indexed chain, with the app link; the start when you know the owner, not the manager |
| What has this position earned since it opened? | `insight/get_position_history` — index first, then the Envelop oracle, then a log scan, with the source and the block it is current as of on every answer |
| Who are this manager's operators? | `insight/list_operators` — an ordered fold in the index instead of a log scan that can silently miss a revocation |
| What is a token worth, and what does an operation cost in gas? | `insight/get_prices` — token USD prices and the USD cost of a recenter, move, allocate, reinvest or claim at the chain's current gas price. Multiply `list_positions` amounts (raw base units ÷ 10^decimals) by these prices to value a portfolio |
| Which of this manager's pools pays best, and should I move? | `insight/rank_pools` and `insight/suggest_move` — new, and the reason the split was worth doing |

The hosted tools and their parameters:

| Hosted tool | Params | Returns |
|---|---|---|
| `insight/list_managers` | `owner` | `{ owner, source, managers[] }` — each row `chainId`, `manager`, `product` (`stable` / `volatile`), `implementation?`, `createdBlock?`, `url` (the manager's page in the app). Current owner only: a manager transferred away is the recipient's. Other Envelop wNFTs the wallet holds are left out. `[]` = owns none; an oracle that cannot answer is an error (HTTP 503), never `[]` |
| `insight/get_position_history` | `chainId`, `manager`, `salt?` | `{ source, indexed_to_block, degraded, positions[] }` — every position of the manager, or one by salt: `openedAt`, `poolId`, `lifetimeFees0/1`, `entryAmount0/1` (absent = unknown, never zero), `events[]` (`open`, `fees`, `reinvest`, `recenter`, `move`), `lives[]?` (the openings of a reopened salt, oldest first: `openedAt`, `closedAt?`, `closed`, `poolId`, `entryAmount0/1`, `lifetimeFees0/1`) |
| `insight/list_operators` | `chainId`, `manager` | `{ source, indexed_to_block, degraded, operators[], partial }` — `partial: true` only on the scan path, and it means a revoked operator may still be listed |
| `insight/rank_pools` | `chainId`, `manager` | `{ chainId, manager, ranked[], unranked[] }` — the manager's own pools by fee APR over the last 24 hours, best first. Each `ranked[]` row: `poolId`, `key`, `fee`, `tickSpacing`, `symbol0`/`symbol1`, `tvlUsd`, `feeAprPct` (annualised, %), `aprSource` — `gateway` (the Uniswap interface gateway's rolling 24h figure — the primary source) or `subgraph` (the last complete day, only for a pool the gateway does not list) — and `tick` (live). No multi-day average. `unranked[]` (`poolId`, `reason`) are the pools that could not be scored — a pool missing from the ranking is not a bad pool |
| `insight/get_prices` | `chainId`, `tokens?` (up to 50 addresses) | `{ prices, source, pricesUpdatedAt, native?, gas?, unpriced?, derived?, stale?, degraded? }` — `prices` is lowercase address → USD (the Uniswap gateway's map; address zero = the native token, priced as the chain's WETH); `gas` is `{ gwei, updatedAt, opsUsd? }` where `opsUsd` is the typical USD cost of `recenter`, `move`, `allocate`, `reinvest`, `claim` at that gas price — an estimate to weigh an action with before simulating it; `propose_*`'s `estimatedGas` replaces it. `source: "none"` = a chain the gateway does not serve (testnets); `stale` = a refresh failed and an earlier copy is served; `derived` = known stablecoins the gateway did not price, priced from a stablecoin they are pooled with |
| `insight/suggest_move` | `chainId`, `manager`, `salt`, `minGainPct?` (default 1) | The full ranking, a `hold` verdict with its reason, or the numbers for a move: destination pool, ticks, liquidity — plus `bridge` (`poolId`, `sell`, `buy`) when the destination shares no currency and the manager (v2.2) can bridge to it |
| `insight/list_strategies` | — | `{ fresh, generatedAt, ageHours, strategies[] }` — the Think Tank shelf (as on the landing and /strategies): each `id`, `slug`, `title`, `chainId`, `product`, `pools[]`, `paper` (the live paper run), `backtest`, `blocked` (null = may be started now, else why not), `links` (`app`, `managerTemplate`, `agentStrategy`, `agentStrategySha256`) |
| `insight/get_strategy` | `id` (`think-tank/<slug>` or slug) | The shelf entry plus `playbook`, `actions`, `rules` — `strategy.json` + `STRATEGY.md`, **only** when they hash to the shelf's sha256 (else `rules.ok: false` and the reason; use no copy of them) — and `template` (product, chain, pool keys a manager for it is created with) |
| `insight/watch_terms` / `watch_strategy` / `watch_status` | — / `id` / `chainId`, `manager` | The Watcher (Сторож): price and period (`priceUsdc` 0 = free beta), whether it can follow a strategy (`action` recenter or notify), a manager's watches and the current advice per position (`due` / `waiting`) |
| `insight/watch_prepare` | `kind` (`Watch` / `Unwatch` / `Bind`), `chainId`, `manager`, `strategy`, `positions?`, `mode?` (`owner` / `agent`) | EIP-712 `typedData` for the manager's **owner** (`signer` = ownerOf(1)) to sign within 10 minutes, and `next` — the tool to pass `{chainId, message, signature}` to |
| `insight/watch_subscribe` / `watch_cancel` / `watch_bind` | `chainId`, `message`, `signature` (`extend?` on subscribe) | The Watcher's answer. A paid Watch without payment is an error whose `structuredContent` is the x402 `PaymentRequired` plus `payUrl` and `payBody`: an x402 MCP client retries with `_meta["x402/payment"]`; anyone else POSTs `payBody` to `payUrl` and pays its HTTP 402 with an x402 wallet. A settled payment comes back in `_meta["x402/payment-response"]` |
| `insight/prepare_set_operator` | `chainId`, `manager`, `operator`, `allowed`, `from` | An **unsigned** transaction `{chainId, to, data, value}` + `simulation` (an `eth_call` from `from`: ok, or the revert by name) + `warnings` + `next`. Owner only — to hand a manager to this server, allow its operator wallet |
| `insight/prepare_deposit` | `chainId`, `manager`, `token` (0x0 = native), `amount` (raw), `from` | Same shape: a plain transfer to the manager, no approve |
| `insight/prepare_withdraw` | `chainId`, `manager`, `recipient`, `items[]` (`token`, `amount`), `from` | Same shape: idle balance out through the owner escape hatch. Liquidity inside positions is withdrawn in the app |
| `insight/prepare_create_manager` | `chainId`, `owner`, `from`, `strategy` **or** `product` + `pools[]`, `name?` | Same shape: `LPManagerFactory.createManagerNondeterministic`; anyone may send it, the NFT goes to `owner`; the new address is the `proxy` of the receipt's `EnvelopV2Deployment` event |
| `insight/quote_create_manager` | `chainId` (8453, 42161, 130), `owner`, `strategy` **or** `product` + `pools[]`, `name?` | Free. A creation **without gas of your own**: Envelop's relayer sends the create and the NFT goes to `owner` (explicit — the payer is never assumed to be the owner). `{quoteId, priceUsdc, amount, payment{networks, payTo}, expiresAt (≈2 min), owner, product, pools, relayer{address, balance, capacity}, cost{gas, l1FeeWei, costWei, ethUsd}, warnings, payUrl, next}`. Price = gas × 1.2 × fee + L1 fee, × 1.5, rounded up to the cent, at least **$0.10** (on these chains almost always exactly $0.10). Refused with nothing to pay when the create would revert, the relayer is out of gas there, or a limit is hit |
| `insight/create_manager` | `quoteId` | **Paid** (the quoted USDC, on Base or Arbitrum whatever the manager's chain). Without payment: an error whose `structuredContent` is the x402 `PaymentRequired` plus `payUrl` — an x402 MCP client retries with `_meta["x402/payment"]`, anyone else POSTs to `payUrl` and pays its HTTP 402 with an x402 wallet. Gas rose since the quote → a new `PaymentRequired`, nothing charged. Then the operation: `status` (`sent` / `done` / `failed`), `manager` (from the factory's `EnvelopV2Deployment` event), `txHash`, `appUrl`. One quote = one manager; calling again returns the same operation |
| `insight/get_operation` / `relayer_status` | `quoteId` / — | Free. A quote's state (`quoted`, `expired`, `paid`, `sent`, `done`, `failed` — a failure after payment is refunded by hand) / the relayer's address and, per chain, `balance`, `costUsd` of a typical create, `capacity` (creations of gas left) and `status` (`ok`, `low` < 5, `empty`, `paused`, `unavailable`) |

Every history and operators answer carries `source` (`graph` = the index, `oracle` = the Envelop history API,
`chain` = a log scan, `lens` = the contract's own view through UniLens, one call that cannot lag — the
operators of a v2.2 manager come from it) and `indexed_to_block`. An index that has not reached the block you care about has not
answered about that block; `degraded` lists the sources ahead of the answering one and why each declined.

A `move` event (a `propose_move`, on chain `moveLiquidity`) sits on both positions it touched: `direction: "out"` on the one the
liquidity left, `"in"` on the one it reached, each with `counterpartSalt` and the `liquidity` moved. A
position whose last event is a full `out` is empty — do not read its fees as still accruing. On a
`graph` answer the entry amounts come from the Envelop history API for the same salts; when that is slow
they are absent, not zero. The log scan declines on chains where the factory is too far back to scan
(Unichain, Base, Arbitrum) and says so in `degraded`.

The hosted server never signs. Its `prepare_*` and `watch_prepare` answers are for the manager's
**owner's** wallet — not for this server, whose key is an operator's and could not send them anyway
(owner-only calls revert with `NotOwnerNFT`). The one exception is a separate service behind it: Envelop's
relayer, whose own key sends exactly one kind of transaction — the create a paid quote names
(`quote_create_manager` → `create_manager`). It never sends anything else for anyone, and the hosted
server only hands it a `quoteId` and the payment. To create a manager on Ethereum mainnet, or with gas of
your own, use `prepare_create_manager`.

`insight/suggest_move` returns **numbers, never calldata**. Feed them to `propose_move` below, which
re-derives every one of them against chain state and puts them through the policy and the oracle guard.

### Two fee numbers, and the one people actually ask about

`fees0`/`fees1` from `list_positions` are **uncollected** fees: what the position holds right now,
claimable. Every `claim_fees`, `reinvest`, `recenter` and `move` resets them to zero.

`lifetimeFees0`/`lifetimeFees1` from `insight/get_position_history` are what the position has
**collected since it opened**: the sum of every `fees` event (each claim, reinvest, recenter and move).
They do **not** include what is uncollected right now. So lifetime can be smaller than the current
`fees0`/`fees1`, for example after a long stretch without a collection, and that is not a data error.
Everything the position has earned is **lifetime + uncollected**. For a salt that was closed and reopened
the lifetime figures cover every opening; the current opening's own figures are the last entry of `lives[]`
with `closed: false`.

So "how much has this position made?" is `insight/get_position_history`, always. Answering from
`fees0` is wrong by everything ever collected — on a manager that compounds weekly that is almost the
entire number.

### Cost

Every read here is one or two contract calls. The expensive ones — log scans over a manager's whole
history — are exactly the ones that moved to the hosted service, where an index answers them instead.

## Propose (build + simulate, never broadcasts)

All five return: `intentId`, `op`, `manager`, `managerType`, `functionName`, `estimatedGas`,
`createdBlock`, `ttlBlocks`, `executeEnabled`, a decoded `plan`, `spendByToken`, and a `next` line.
`warnings` appears when the simulation passed but the gas estimate did not come back (`estimatedGas` is
then `null`); `execute_*` estimates again before sending and refuses with `send_reverted` if that reverts.
It also appears, for an operator, when a pre-swap is expected to realize at or past the oracle's
`maxDeviationBps` below fair value — pool fee, price impact and the pool's offset from the reference
together (on a 1% pool the fee alone is the whole 100 bps budget). The simulation passed, but one block of
drift can turn it into `PriceOutOfBounds`; tell the human, and prefer a smaller swap or a deeper pool.
Show the human the `plan` before executing.

**`propose_allocate`** — `chainId`, `manager`, `legs[]` (1…`maxLegsPerCall`, default max 8),
`from?: { stable, amount }` (Stable only → `allocateFrom`; on Volatile it is refused with
`no_allocate_from`).

Each leg:

| Field | Required | Default |
|---|---|---|
| `currency0`, `currency1`, `fee`, `tickSpacing` | yes | — |
| `hooks` | no | zero address |
| `tickLower`, `tickUpper` | no | **Volatile:** a band of ±`tickSpacing * 100` around the spacing-snapped live tick. For an **operator** the band is centred on the oracle reference instead (the manager measures an operator's range midpoint against it) and may be one spacing wider to reach it. Both or neither, ordered, multiples of `tickSpacing` — else `invalid_range`. **Stable:** omit them. The manager mints at the range fixed for the pool at creation, which the plan's `tickLower`/`tickUpper` show; other ticks are refused with `stable_range_fixed`. When no read could name that range the plan shows `null` and the leg carries no `minLiquidity` floor |
| `amount0Desired`, `amount1Desired` | yes | — (raw base units, strings) |
| `slippageBps` | no | `policy.defaultSlippageBps` (50). **Stable:** bounds the pre-swap only; the no-swap `minLiquidity` floor tolerates at most 5 bps of price (a smaller `slippageBps` tightens it, a larger one does not loosen it) — for the owner that floor is the add's only price guard |
| `salt` | no | Volatile only — override the deterministic range salt to open a second position at the same range |
| `preSwap` | no | `{ zeroForOne, swapAmountIn }` — goes through the oracle guard. One the pool cannot absorb within the leg's price limit (or, for an operator, the oracle's spot bound) is refused with `pre_swap_too_large` |

**`propose_recenter`** (Volatile only) — `chainId`, `manager`, `salt`, `newTickLower?`, `newTickUpper?`,
`slippageBps?`, `autoBalance?`, `preSwap?`. Pass **both** ticks or neither: one alone is refused with
`invalid_range`, as are unordered or off-grid ticks. `autoBalance` sizes the balancing
swap under the leg's price limit and, for an operator, under the oracle's spot bound; when it had to cut
the swap the plan says `swapClamped: true` — the new range is only partly rebalanced, and another
recenter finishes the job. `propose_move` reports the same flag.

**`propose_move`** (Volatile only) — `chainId`, `manager`, `salt`, `toPoolId`, `tickLower?`,
`tickUpper?`, `liquidity?`, `toSalt?`, `slippageBps?`, `autoBalance?`, `preSwap?`.

Frees the position and re-deploys it in **another of the manager's pools**, in one transaction. Use it
instead of `withdrawTo` + `allocate`: that pair costs two transactions, two settlement passes and two
oracle checks at two different prices, and leaves the capital deployed nowhere in between.

`toPoolId` must be one of the manager's configured pools. That set is fixed when the manager is created
and cannot be added to — the contract reverts `UnknownPool` for anything else, so a "better pool" found
elsewhere on the chain is not a destination this operation can reach. Refused with `pool_not_configured`.

A move re-deploys what the position frees and nothing else. Where the two pools share one currency the
move works, but only that side re-deploys: the other is taken onto the manager's balance and sits idle
until it is allocated or swapped. The plan reports it under `idle` — worth repeating to the human,
because a "move" that carries 2% of a position is not what they pictured.

When the destination trades **none** of what the position frees (no shared currency, or an out-of-range
position sitting entirely in the currency the destination lacks), what happens depends on the manager's
code — the server reads it, you do not pass anything:

- **v2.2 managers** (created from 2026-10-21) **bridge**: the plan adds a swap in another of the manager's
  own pools that connects a currency the position holds to one the destination trades (single hop), runs
  it between the pull and the add, and encodes the four-argument `moveLiquidity`. The plan shows it under
  `bridge` (`poolId`, `sell`, `buy`, `amountIn`, `minOut`, `clamped`). The bridged side is declared at
  `minOut`; the other side of the position, and any part of the bridged side the bridge pool could not
  absorb inside its price limit (`clamped: true`), stay idle. The bridge never sells more than the
  position frees (`OperatorSwapExceedsHoldings`) and the destination's balancing swap never buys back
  what it sold (`OperatorSwapRoundTrip`). For an operator the bridge swap is judged by the oracle on the
  bridge pool, which needs feeds too. No connecting pool: `move_no_bridge_pool`.
- **older managers** cannot: refused with `move_no_shared_currency` (or `move_nothing_carried`). It takes
  two operations there.

Omit the ticks and the position keeps its current **width**, re-centred on the destination pool's price.
That needs the destination's live price; without one (no StateView on the chain) the call is refused with
`move_destination_price_unavailable` rather than sized against the source pool's price, which prices the
pair being left behind. `autoBalance` computes the pre-swap the destination range needs; it executes **in
the destination pool** and goes through the oracle guard like any other operator swap. Omit `liquidity`
to move the whole position. Moving into the pool the position is already in is refused with
`move_same_pool` — that is
what `recenter` is for.

**`propose_claim_fees`** — `chainId`, `manager`, `salt`. No swap, no oracle needed.

**`propose_reinvest`** (Stable only) — `chainId`, `manager`, `salt`, `slippageBps?` (the floor's price band, capped at 5 bps as on a Stable allocate leg).

`spendByToken` populates for **every** operation, and `policy.maxAmountPerTx` therefore bites on all of
them. What it measures is **how much moves in one transaction**, not how much leaves the manager — an
operator has no path outward at all, so a cap on outflow would bound a number that is always zero. What
is worth bounding is exposure: how much of the owner's capital one operator call picks up and puts down
somewhere else.

| Operation | What is counted |
|---|---|
| `allocate` | the deposit per side, plus any pre-swap input |
| `recenter` | the position's whole principal (the rebalancing swap sells part of it, so it is not added again) |
| `move` | the principal the source position frees — the same measure as recenter, so a full move and a recenter of one position weigh the same |
| `claim_fees`, `reinvest` | the accrued fees being collected or compounded |

## Execute

`execute_allocate` / `execute_recenter` / `execute_move` / `execute_claim_fees` / `execute_reinvest` — a single param,
`intentId`. Re-simulates at the current block, re-checks the manager whitelist, chain, amount caps and
rate limit, then broadcasts. A revert in the send's own gas estimate (the state moved after the
re-simulation) comes back as `send_reverted`: nothing was sent and the id is dropped, so re-propose.

Returns `{ chainId, op, manager, txHash, status, blockNumber, gasUsed, gasLimit, nonce, from, events }`
(`status: "submitted"` when the receipt did not arrive in time — the transaction is out; check it). `status: "reverted"`
means it landed and failed; `status: "pending"` means the receipt didn't arrive within 120 s — report the
`txHash` and check the explorer rather than re-broadcasting.

An intent dies on: execution, TTL expiry, `use_wallet`, or a server restart/reconnect. It is single-use
and process-local.

## Autopilot (engine)

The engine behind `envelop-mcp-lp run` (the executor a timer starts), exposed so a session can be the
one deciding. How to run it, the strategies and the session playbook: [autopilot.md](autopilot.md).
Every manager here must also be whitelisted in `chains.<id>.managers`; its strategy comes from
`autopilot.json`, or the default for its type (`envelop/follow-price` Volatile, `envelop/compound` Stable).

| Tool | Params | Returns |
|---|---|---|
| `get_brief` | `chainId`, `manager` | The engine's view: `strategy` (`id`, `version`, `sha256`, `objective`, `guidance` = STRATEGY.md), `positions[]` (`salt`, `inRange`, `tick`, `tickLower/Upper`, `valueUsd`, `feesUsd`, `feeUsdPerDay` = what this position has been earning, `hourlyVolatility`, `oracle`), `idle[]`, `fired[]` (signals, `mode` rule/judge), `holds[]` (why nothing was proposed), `candidates[]`, `budget` (`opsToday`/`opsPerDay`, `gasUsdToday`/`gasUsdPerDay`, `frozen`), `journal` (`path`, `lastSeq`) |
| `list_candidates` | `chainId`, `manager` | `candidates[]`: `candidateId` (stable hash of what it does), `action` (`recenter`, `allocate_idle`, `reinvest`, `claim`), `salt`, ticks, `signal`, `reason`, `costUsd`, `gainUsdPerDay`, `paybackDays`, `judge?` (a rule handed this one to a brain), and `holds[]` |
| `execute_candidate` | `chainId`, `manager`, `candidateId`, `why` | Rebuilds the view; only a candidate the engine still produces is proposed, re-simulated and sent — under the shared daily budget, the send lock and the breaker, the same path as `run`. `{ kind: "sent", tx, spentUsd }`, `{ kind: "unconfirmed", tx }` (no receipt in 120 s — not a success; the next executor pass settles it, nothing else is sent on that manager until then) or `{ kind: "not_sent", why }` (propose mode, budget, frozen, a send still unconfirmed, operator not set, gas ceiling). `why` goes into the journal |
| `get_journal` | `after?` (seq, default 0), `limit?` (≤ 500) | `{ path, events[], next, gap }` — `kind`: `decision`, `judge` (waiting for a brain), `sent`, `failed`, `notify`, `run`; each with `seq`, `t`, `source` (`run`/`mcp`), `chainId`, `manager`, `salt`, `action`, `reason`, `tx`, `error`, `candidateId` |
| `get_budget` | — | `lastPass`, `mode`, `brain`, and per manager in `autopilot.json`: `opsToday`, `gasUsdToday`, `budget`, `failures`, `frozen` |

## Wallet

`get_wallet`, `list_wallets`, `generate_wallet`, `import_wallet`, `use_wallet` — see
[wallet.md](wallet.md). One trap worth knowing here: `get_wallet` accepts a `chainId` and ignores it; it
always reports every chain.

## Setup

`setup_from_manager_url`, `setup_write_config` — see [setup.md](setup.md).
