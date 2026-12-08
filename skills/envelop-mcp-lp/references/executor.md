# The cloud executor — when nothing of the user's can hold an operator key

Envelop's relayer can run a manager on a strategy **as its operator**, for owners who cannot run the
local `envelop-mcp-lp` server: claude.ai chat, a phone, any agent that only has the hosted URL. It is the
same engine as the local `run` executor (strategy rules; what the rules leave to judgement goes to a
model; anything uncertain is held), running on Envelop's server with Envelop's key.

It is an operator like any other: allocate, recenter, move, claim, reinvest — **never withdraw**. The
owner ends it with one transaction (`setOperator(<executor>, false)`) or a signed stop. All tools below are
on the **hosted** server (`envelop-lp-insight`), written `insight/<name>` in this skill.

## The owner's path

| Step | Tool | Who acts |
|---|---|---|
| 0. Read the terms | `insight/executor_terms` | — free: operator address, chains (1, 8453, 42161, 130), price, top-up limits, conditions |
| 1. A manager | existing, or `insight/quote_create_manager` → `insight/create_manager` | the relayer creates it; x402 payment |
| 2. Allow the operator | `insight/prepare_set_operator` with `operator` = the executor's address | the **owner** signs and sends the transaction |
| 3. Sign the mandate | `insight/executor_prepare` → typed data | the **owner** signs EIP-712 within 10 min (no gas) |
| 4. Turn it on | `insight/executor_subscribe(chainId, message, signature)` | — returns `telegram`: a t.me link for the owner to get notes (acted, held, stopped); hand it to the human, it is shown only once |
| 5. Add credit | `insight/executor_topup(chainId, manager, amountUsdc)` | x402: `_meta["x402/payment"]`, or POST the `payUrl` and pay its 402 |
| 6. Follow it | `insight/executor_status(chainId, manager)` | — free |
| Stop | `insight/executor_cancel` (no signature → Revoke typed data; with it → stopped) | the **owner** signs |

- `executor_prepare` takes `strategy`: `envelop/compound` for a Stable manager, `envelop/follow-price` for a
  Volatile one, or a Think Tank id `think-tank/<slug>` that fits the manager. The manager's type is read from
  its implementation on chain — do not guess it. It also returns whether the executor is already an operator;
  if not, step 2 comes first, and `executor_subscribe` refuses until it is mined.
- Message fields come back as decimal strings. Sign them as the integers they are (uint fields as bigint),
  and pass the `message` object back **unchanged** with the signature.
- Limits in the mandate are the owner's: `maxOpsPerDay` (default 6, the strategy's own budget may be lower),
  `maxUsdcPerDay` (default 2), `days` (default 90, at most 366).

## Money

- Credit belongs to the manager it was paid for, is spent only on that manager's operations, and **is not
  refunded**. Anyone may pay it — an agent with an x402 wallet, for instance.
- Each **sent** operation is charged its actual gas × 1.5 (at least a per-chain minimum: about $0.02 on L2s,
  $0.50 on Ethereum). A reverted send is charged too. A reserve is taken at signing and settled against the
  receipt.
- Without enough credit for one operation the executor only observes and says so in `executor_status`.
- Gas on Ethereum is dollars, not cents: say so before recommending it for a small manager.

## When it stops by itself

`executor_status.why` names it: the manager changed owner, the owner revoked the operator, the mandate
expired or was revoked, the strategy was withdrawn or changed (its files no longer hash to what was signed —
the owner signs a new mandate). Its `notes` show the engine's recent decisions and refusals.

## What not to do

- Never ask the owner for a private key: every owner step is a wallet signature.
- Do not call `executor_topup` without telling the human the amount and that it is not refundable.
- Do not run the local server's operator on the same manager at the same time as the executor: two
  operators following different rules fight over the same positions. Pick one.
