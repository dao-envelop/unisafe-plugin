---
name: setup-autopilot
description: Set up the envelop-mcp-lp autopilot (the local run executor) for the user's unisafe managers — strategy, mode, password storage, notifications, schedule. Use when the user asks to set up, install or configure the autopilot, or runs /setup-autopilot. Needs the local envelop-mcp-lp server; without it, offer the cloud executor instead (envelop-mcp-lp skill, references/executor.md).
---

Set up the LP autopilot (envelop-mcp-lp ≥ 1.6; Think Tank strategies ≥ 1.7) with the user, step by step. Read the skill's
`references/autopilot.md` first (MCP resource `envelop-mcp-lp://skill/references/autopilot.md` if the
skill is not installed). Ask one question at a time and wait for the answer; never invent an address.

1. **Managers.** Call `get_status`. For each whitelisted manager with our operator authorized, propose a
   strategy by type: `envelop/follow-price` for Volatile, `envelop/compound` for Stable. Show
   `get_brief` for one of them so the user sees what the engine sees and would do.
   If the user came with an Envelop Think Tank strategy (`think-tank/<slug>`, from
   unisafe.envelop.is/strategies): list the manager's positions in the strategy's pool
   (`list_positions`), ask which of them the strategy should run (all, or chosen ones), then
   `npx @envelop/mcp-lp strategy add think-tank/<slug> --manager <0x…> [--salts …] --mode propose`.
   Other positions of the manager stay the user's.
2. **Mode.** Recommend `propose` for the first day (simulate and report, never send), then `live`.
3. **Brain.** `rules` (default), `session` (this kind of session decides `judge` events through
   `execute_candidate`), or `api` (their own Anthropic key in an env var; daily call cap). Do not offer
   a subscription `claude -p`.
4. **Keystore password** — the user's choice, explain the trade-off: the OS store
   (`npx @envelop/mcp-lp autopilot password`, then `"wallet": { "passwordStore": "os" }` in the MCP
   config), a 0600 password file (`wallet.passwordFile`, the answer on a headless Linux box), or no
   password only with their explicit consent.
5. **Notifications.** Optional Telegram: a bot token and chat id in a 0600 file with `TG_TOKEN=` and
   `TG_CHAT=` lines; never print the token back.
6. **Write** `autopilot.json` (path from the skill: `~/.config/envelop-mcp-lp/autopilot.json`, or
   `%APPDATA%\envelop-mcp-lp\autopilot.json`). Show it before writing.
7. **Try it:** `npx @envelop/mcp-lp run --once` and read the result with the user (`autopilot status`).
8. **Schedule:** `npx @envelop/mcp-lp autopilot install [--rpc-env <file with *_RPC_URL=…>]`, then on
   Linux suggest `loginctl enable-linger $USER`. Show `autopilot status` after the first timer run.

Remind the user: an operator can never withdraw; the autopilot only recenters, allocates idle and
reinvests within the strategy's budget, and `autopilot uninstall` or the stop file ends it at once.
