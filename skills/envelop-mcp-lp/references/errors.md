# Triaging a failure

Every tool failure comes back as `isError` with a JSON body in one of three shapes:

```jsonc
{ "error": "<message>", "reason": "<one of the policy reasons below>" }       // refused before any RPC
{ "error": "<human copy>", "reason": "simulation_reverted", "errorName": "…",  // the chain refused it
  "selector": "0x…", "revertReason": "…" }                                   // (or "send_reverted")
{ "error": "<message>", "reason": "internal_error" }                          // config / RPC / keystore
```

`reason: "policy"` does **not** exist — if you were told it does, that guidance is stale.

The **hosted** server (`insight/*`) answers differently: a bad argument comes back as `{ "error", "status" }`
(no `reason`), a source that cannot answer as HTTP 503 or a tool error saying so, and a payment it needs as
an error whose `structuredContent` is the x402 `PaymentRequired` (see [tools.md](tools.md)).

`send_reverted` is the same revert caught one step later, in `execute_*`'s own gas estimate just before
signing: the state moved after the re-simulation. **Nothing was sent** and the intent is dropped — treat
it like `simulation_reverted` (read `errorName`), and re-propose only if the table below says retrying
can help.

On `simulation_reverted`, **`errorName` is the authoritative signal**: it is the decoded custom error from
the contract. `error` is human copy for the same thing and is deliberately generic for protocol
invariants nobody can act on. Quote `errorName` to the human, then act on the table below.

The server decodes a revert against every error a manager call can surface — the manager's own, the
oracle's, the PositionMath library's and Uniswap v4 core's — so `errorName` is missing only when none of
them matches. Then:

- `selector` is the revert's first four bytes. Quote it verbatim; it is how a human looks the error up.
- `revertReason` carries an `Error(string)` message (a token's `"STF"`, `"transfer amount exceeds
  balance"`) or a `Panic(0x..)` description. Neither is a custom error, so neither goes in `errorName`.
- Neither present: the call reverted with no data at all — or the server predates these two fields (they
  arrived after `@envelop/mcp-lp` 1.3.1). Either way, report `error` verbatim and stop.

## Policy reasons — refused locally, no gas spent

| reason | What it means | What to do |
|---|---|---|
| `manager_not_whitelisted` | The manager isn't in `chains.<id>.managers` | Ask the human, then add it with `setup_from_manager_url`. Never guess an address |
| `wrong_chain` | The intent belongs to another chain | Re-propose on the chain you actually mean |
| `no_legs` | `legs: []` | Build at least one leg |
| `too_many_legs` | More legs than `maxLegsPerCall` (default 8) | Report the limit. Don't split the call to dodge it |
| `amount_exceeds_cap` | A token amount is over `policy.maxAmountPerTx` for that token | Report it. Only the owner can raise the cap, in the config |
| `rate_limited` | `maxOpsPerHour` (default 20) reached on that chain | Wait. The window is rolling and per chain. With `engine.enabled: true` it is kept on disk and shared with the `run` executor, and neither a restart nor a wallet switch resets it; with the engine off it lives in memory and a restart clears it |
| `engine_disabled` | An autopilot tool with `engine.enabled: false` in the config | The engine's state is off; turn it back on to use `get_brief` and the rest |
| `candidate_gone` | `execute_candidate` with an id the engine does not produce now — the price, the state or the budget moved | `list_candidates` again and choose from what is there now |
| `candidate_refused` | The candidate's proposal was refused (any reason in this table, or a simulation revert) | Read the reason; holding is the default answer |
| `candidate_failed` | The send failed; after `breakerFailures` in a row the manager is frozen | Check the error and the tx; `envelop-mcp-lp autopilot unfreeze <chainId> <manager>` once it is understood |
| `execute_disabled` | `"execute": false` for that chain | Propose only. Broadcasting needs the human to flip it in the config and reconnect |
| `no_wallet` | A signing tool (`propose_*`, `execute_*`, `get_wallet`) with no keystore and no `OPERATOR_PRIVATE_KEY`; reads never raise it | See [wallet.md](wallet.md) — `generate_wallet` or `import_wallet` |
| `no_allocate_from` | `from` passed to a Volatile manager | Volatile draws from idle balances; drop `from` |
| `recenter_volatile_only` | `recenter` on a Stable manager | Stable positions hold a fixed range — use `allocate` / `reinvest` |
| `reinvest_stable_only` | `reinvest` on a Volatile manager | Compound via `allocate` instead |
| `position_not_found` | No open position with that salt | Re-read `list_positions`; the salt may be stale or from another manager |
| `no_price_source` | The chain has no `StateView` address, so `minLiquidity` can't be sized | Nothing to retry. Report that allocate is unavailable on that chain |
| `invalid_range` | Only one of `tickLower`/`tickUpper` (or `newTickLower`/`newTickUpper`), or a pair that is unordered, off the pool's `tickSpacing` grid, or past v4's tick bounds | Pass both ticks as multiples of `tickSpacing` with lower < upper — or neither, and let the server build the range |
| `stable_range_fixed` | Ticks on a Stable leg that are not the pool's fixed range. The manager mints at that range whatever the leg names | Omit the ticks; the message names the real range when it is known |
| `invalid_tick_spacing` | A leg's `tickSpacing` is not a positive integer | Do not guess it. Read the pool's real spacing from `get_manager_config` or `list_positions` and re-propose |
| `pre_swap_too_large` | An explicit `preSwap` would move the pool past the leg's own price limit (about twice `slippageBps` of price) or, for an operator, past the oracle's spot bound — the transaction would revert `SwapSlippage` or `SpotPriceOutOfBounds` | Swap at most the amount the message names and deploy the rest in a later operation. On `recenter`/`move`, `autoBalance` sizes the swap for you and reports a cut one as `swapClamped` |
| `positions_unavailable` | A volatile `allocate` could not read the manager's open positions | The read decides whether a leg opens a position or tops up the one already on that range, so it cannot be skipped. Retry; if it keeps failing, pass an explicit `salt` per leg (from `list_positions` to top up, or a fresh one to open) |
| `intent_not_found` | Unknown or already-consumed `intentId`, or one dropped by `send_reverted` | Re-propose. Intents are single-use and process-local |
| `intent_op_mismatch` | `execute_allocate` on a `recenter` intent (or similar) | Call the `execute_*` that matches the intent's `op` |
| `intent_expired` | More than `intentTtlBlocks` blocks (that chain's, see `get_status`) since the proposal | Re-propose and execute immediately — see the TTL note in SKILL.md |
| `intent_already_broadcast` | An earlier `execute_*` on this id already handed the transaction to a node — the response failed, not the send | **Stop.** The message carries the tx hash when one is known. Check that transaction: if it landed, the operation is done and re-doing it spends real money twice. Never re-execute this id, and do not re-propose until you know |

## Simulation reverts — read `errorName`

### The operator-swap guard (any pre-swap or bridge swap, in `allocate`, `recenter` or `move`)

| errorName | Meaning | Who unblocks it |
|---|---|---|
| `OperatorSwapGuardRequired` | No oracle is wired on the manager (the owner unset it — managers are created with the protocol's oracle), so operator swaps and adds are refused outright | The owner calls `setPriceOracle(<oracle>)`. Verify with `oracle_status` |
| `OperatorSwapUnverified` | The oracle is wired but a currency of the pair has no feed, the feed is stale, or (on an L2) the sequencer is down or just restarted. On a bridged `move` the pool it names can be the **bridge** pool | A missing feed: **Envelop** adds it (the protocol oracle's owner; `setFeed` is `onlyOwner` on the oracle) — or the manager's owner acts themselves (not gated) or wires another oracle. Stale feed or sequencer: wait, it clears on its own |
| `OperatorSwapExceedsHoldings` | (v2.2 managers) The swap sold more of the named currency than the manager holds plus what the same operation freed. An operator's swap volume is bounded by the manager's own funds | Swap less: size the pre-swap or bridge from what the manager actually holds (`get_manager_config` idle + the position's amounts). Do not split it into a loop of swaps to get around it |
| `OperatorSwapRoundTrip` | (v2.2 managers) The operation bought back a currency it had already sold earlier in the same transaction — e.g. a bridge X→Y followed by a destination pre-swap Y→X. Refused for operators in any form, including cycles through a third currency | Re-plan so the swaps run one way only; `propose_move` never builds such a chain itself. A genuine change of direction belongs in a separate operation (separate transaction) |
| `PriceOutOfBounds` | The pool price deviates from the oracle beyond `maxDeviationBps` | Nobody — this is the guard working. **Never retry in a loop.** Report it and stop |

### The oracle's checks on an operator's add (any `allocate`, `recenter`, `move` or `reinvest`)

| errorName | Meaning | What to do |
|---|---|---|
| `SpotPriceOutOfBounds` | The pool's spot price has drifted from the oracle reference past the spot bound, so an operator may not add liquidity | Nobody can fix it from here. **Never retry in a loop.** Wait for pool and feeds to converge, or tell the human the owner can act (the owner is not gated) |
| `PositionOffReference` | The range's midpoint is too far from the oracle reference | Omit `tickLower`/`tickUpper` so the server centres the range on the reference; see the policy reasons at the end of this file |
| `OperatorOpsPerTx` | More than one operator action in one transaction | Send each operation on its own |

Call `oracle_status` **before** proposing anything with a pre-swap; it returns the wired oracle and
`maxDeviationBps` (`null` if the read failed).

### Sizing and position reverts

| errorName | What to change |
|---|---|
| `MinLiquidityNotMet`, `PoolLiquidityBelowMin` | Price moved past the slippage bound — re-propose (fresh price) or raise `slippageBps`. On a Stable leg or reinvest the band is capped at 5 bps and raising does not loosen it: re-propose at the fresh price |
| `SwapSlippage`, `SwapMinOut` | The pre-swap hit its price limit — smaller `swapAmountIn`, or wider slippage |
| `PriceLimitAlreadyExceeded` | Uniswap v4's own check: the pool had already moved past the pre-swap's price limit before it started. Re-propose at the fresh price; if the pool is far from the reference, report that instead of retrying |
| `TickNotMultipleOfSpacing`, `InvalidTickRange`, `TickOutOfRange` | The range is malformed: a bound off the pool's `tickSpacing`, lower ≥ upper, or a bound past the usable ticks. Fix the ticks, or omit them and let the server build the range |
| `CurrencyNotSettled` | Uniswap v4: the unlock left a token unpaid — the amounts didn't balance. Re-propose with fresh amounts; if it repeats, report it verbatim |
| `NotDeposited` | The manager doesn't hold enough of that stable — the human deposits first |
| `RangeMismatch` | Topping up an existing position needs its **exact** range from `list_positions` |
| `SaltCollision` | A position with that range already exists — top it up, or choose another range |
| `UnknownPool` | The pool isn't configured on this manager — re-read `get_manager_config` |
| `UnknownPosition` | The salt is no longer open — re-read `list_positions` |
| `UnmanagedStable` | That currency isn't one of the manager's managed stables |
| `DeltaExceedsLiquidity` | Pulling more liquidity than the position holds |
| `ZeroAmount`, `ZeroDelta`, `ZeroLiquidity` | The amounts round to nothing on-chain — size up |
| `NotAuthorized`, `NotOwnerNFT` | The operator isn't authorized on that manager — owner runs `setOperator(addr, true)` on that chain |
| `OwnableUnauthorizedAccount` | An owner-only function of the oracle or the factory. No operator can pass it — report it to the human |
| `PoolUninitialized` | The pool has no price yet (never initialized on Uniswap v4) — nobody can add to it; report it |
| `UnexpectedStableSpend` | `allocateFrom` (Stable) spent a stable it was not told to — re-propose; if it repeats, report it verbatim |
| `NoLegs` | The call carried no legs — build at least one |
| `AmountNotDelivered` | (owner `withdrawTo`) the conversion swaps delivered less than asked — withdraw less, or into the token the manager holds |

Anything else (`ReentrancyGuardReentrantCall`, `NotPoolManager`, `UnknownOp`, `FailedCall`, …) is a
protocol invariant: it means the call was malformed, not that the human did something wrong. Report the
`errorName` verbatim and stop — do not improvise a workaround.

## internal_error — usually config, RPC or keystore

The message is specific; read it rather than retrying. **From an `execute_*` it can arrive after the
transaction was already sent** — the id is then marked broadcast; check the chain before anything else
(see SKILL.md: a failure is not proof that nothing happened). The common ones:

- `No RPC URL for chain <id>` — the config has neither `rpcUrl` nor a resolvable `rpcUrlEnv`. The URL
  carries the human's provider key, so it is never bundled: ask them for it, or for the env var name.
- `Chain <id> is not configured in <path>` — the tool's `chainId` isn't in the config at all.
- `Chain <id> has no UniLens address` / `No UniLens address for chain <id>` — this build doesn't know the
  chain; it needs `chains.<id>.addresses.lens` in the config.
- Keystore messages (`Cannot unlock …`, `… is not a readable Web3 Secret Storage v3 keystore`, `… claims
  address X but decrypts to Y`) — see [wallet.md](wallet.md). Never work around one by asking for a raw key.
- Malformed arguments (a non-integer amount string, a bad address, a 31-byte salt) surface as MCP
  protocol errors, not this envelope — fix the argument and call again.

## Reporting

Say which chain and manager, what was refused, and the one action that unblocks it — naming who must take
it (you, the human, or the manager's owner). A `reason` or `errorName` quoted verbatim is worth more to
them than a paraphrase.

## Operator range and the oracle reference — policy reasons on `propose_allocate` / `propose_move` / `propose_recenter`

Since task_054 the manager compares an operator's range **midpoint** against the oracle reference and
rejects anything past `maxMidOffsetBps` (10 bps on every chain today). The pool tick is **not** that
reference — they agree only while the pool tracks the feeds, and the moment they stop agreeing is the
moment a recenter or a move is worth making. The server centres an operator's default range on the
reference for you — in allocate as well as in recenter and move; the owner keeps the pool price, because
the oracle does not measure them.

| `reason` | What happened | What to do |
|---|---|---|
| `operator_no_oracle_feed` | The oracle has no feed for one of the pool's currencies, so `checkOp` returns "no opinion" — which an operator's swap or add reads as a refusal. Nothing an operator does in that pool can succeed. | Report the currency by name. The feed is added by **Envelop**, the owner of the protocol oracle (`setFeed` is `onlyOwner` on the oracle) — the manager's owner cannot add it, but can operate in that pool themselves (not gated) or wire another oracle. Do not retry. |
| `operator_range_off_reference` | The range's midpoint sits further from the reference than the bound allows. With caller-supplied ticks, they are the cause. Without them, the pool's `tickSpacing` is: the midpoint can only land on a multiple of it, so on a wide-spacing pool no range an operator can build may be inside a 10 bps bound. | Omit `tickLower`/`tickUpper` and let the server centre it. If it still refuses, say so plainly — the owner is not measured against the bound and can do the operation. |
| `operator_position_off_reference` | A Volatile `allocate` leg would top up an existing position (adopted by range) whose midpoint has drifted past the bound. A top-up re-adds on the position's own range, and the manager measures it like any other operator add. | `propose_recenter` that position first — it centres it on the reference — then allocate onto it. Or pass an explicit `salt` to open a separate position. |
| `operator_oracle_stale` | A feed of the pool's pair has not updated within its heartbeat (measured on chain time). The oracle then returns "no opinion", and an operator's swap or add fails closed as `OperatorSwapUnverified` — on every operation in that pool, allocate, recenter and move alike. | Say which currency's feed is stale and retry later: a Chainlink feed writes a round at least once per heartbeat, so this clears on its own. If it persists, the feed is broken — the owner can still act (the owner is not gated). |
| `operator_spot_off_reference` | The pool itself trades further from the reference than `maxSpotDeviationBps`. The manager checks spot on every operator add, Stable and Volatile, after any pre-swap in the same call — without one pushing back, it reverts `SpotPriceOutOfBounds` whatever the range or the amount. | Wait for pool and feeds to converge and re-propose, or say plainly that the owner can do it (the owner is not gated). A `preSwap` toward the reference is passed to the simulation, which decides. |

## Cross-pool move (`propose_move`) — more policy reasons

| `reason` | What happened | What to do |
|---|---|---|
| `move_volatile_only` | `moveLiquidity` was proposed on a Stable manager. Stable holds each position between bounds fixed at init and has no cross-pool operation. | Say so. There is no equivalent on Stable. |
| `pool_not_configured` | The destination is not one of this manager's pools. The set is fixed when the manager is created and cannot be added to — the contract reverts `UnknownPool` for anything else. | Read `get_manager_config` and pick from `pools`. A better pool found elsewhere on the chain is not reachable, and saying so is the honest answer. |
| `move_same_pool` | The destination is the pool the position is already in. | Use `propose_recenter` — changing a position's range inside its pool is what that is for. |
| `move_no_shared_currency` | The destination trades neither of the position's two currencies, and this manager was created **before v2.2**, so its `moveLiquidity` has no bridge swap. A move funds its add out of what the position frees, so there is nothing to pay with — the unlock would die settling a token the manager holds none of. | Pick a destination that shares a currency. Changing pair entirely takes two operations on this manager. A manager created from v2.2 can do it in one (see `move_no_bridge_pool`). |
| `move_no_bridge_pool` | (v2.2 managers) The destination trades neither of the position's currencies, and none of the manager's other priced pools connects a currency the position holds to one the destination trades, so there is no single-hop bridge. | Say so: the bridge can only run in a pool fixed into the manager at creation. Pick another destination, or do it in two operations. |
| `move_nothing_carried` | The position (out of range) holds only the currency the destination does not trade, so the move would re-deploy nothing; on a v2.2 manager no bridge pool reaches the destination either. | `propose_recenter` inside its own pool, or pick a destination that trades what it holds. |
| `move_swap_exceeds` | The balancing pre-swap is larger than what the move carries on that side. | Let `autoBalance` size it, or pass a smaller `preSwap`. |
| `move_round_trip` | The balancing pre-swap would buy back the currency the bridge sold — `OperatorSwapRoundTrip` on chain. The planner never builds this from `autoBalance`; it shows up only with a hand-written `preSwap`. | Drop the `preSwap` (or flip it); a bridged move swaps one way only. |
| `move_zero_liquidity` | What the move carries cannot be added to the chosen range — the add would mint zero liquidity and revert `ZeroLiquidity`. | Pass `autoBalance: true`, or widen / re-centre the range. |
| `move_nothing_to_move` | `liquidity` is zero or more than the position holds. | Read `list_positions` and pass at most the position's liquidity (or omit it). |
| `move_destination_price_unavailable` | The destination's live price could not be read (this chain has no StateView configured), and the add cannot be sized without it. | Say the chain is missing a price source. Do not fall back to the source pool's price — it prices the pair being left behind. |

A move between pools that share **one** currency does work, but only that side re-deploys. The other
lands on the manager as an idle balance and stops earning until it is allocated or swapped. The plan
reports it under `idle`; that is worth telling the human rather than leaving in the JSON. A bridged move
(`bridge` in the plan) is the same: one side of the position is bridged, the other stays idle.

A bridged move's bridge swap is an operator swap in the **bridge** pool, so an operator also needs live
feeds for both of that pool's currencies — `operator_no_oracle_feed` / `operator_oracle_stale` then name
the bridge pool.
