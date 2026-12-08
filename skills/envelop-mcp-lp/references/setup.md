# Installing, connecting and configuring the servers

There are two, and they are connected differently:

| | `envelop-mcp-lp` | `envelop-lp-insight` |
|---|---|---|
| What | The operator: builds, checks, simulates and **signs** | Reads only: history, realised fees, operators, pool ranking |
| Holds | The operator key and your RPC URL | Nothing of yours |
| Runs | **Locally**, as a stdio process on the human's machine | **Hosted**, `https://unisafe.envelop.is/mcp`, Streamable HTTP, no auth |
| Works from | Desktop and CLI clients that can launch a process | Any MCP client, phones and claude.ai included |

The plugin (below) registers both. Everything else in this file is about the local one unless it says
otherwise, because the hosted one has no config: connect it and it works.

## Where the local server can run at all

The local server is a **process speaking stdio**. Three things have to be true on the machine the human
is talking to you from:

1. the client can start a local process for an MCP server (not only reach remote HTTP ones);
2. Node ≥ 20.9 is installed;
3. the operator keystore and the RPC endpoint are reachable **from that same machine**.

- **Linux, macOS, Windows** — all fine, desktop or CLI clients; `npx` works on Windows through npm's
  shims. Windows specifics worth knowing: the default config lands in
  `%USERPROFILE%\.config\envelop-mcp-lp\config.json` and keystores in `%USERPROFILE%\.foundry\keystores`
  — and **file modes do not apply on Windows**. The server writes keystores and configs `0600`, but NTFS
  ignores that, so the "an empty keystore password is fine, the file permissions protect it" reasoning
  is **false there**: on Windows, give the keystore a real password.
- **Phones and tablets, or any client that can only connect to remote MCP servers** — the local server
  cannot run there, so its tools will simply not exist. That is a property of the client, not a fault to
  debug. The **hosted** server does work there, so history, earnings, operators and pool ranking are
  still answerable; for anything that signs, guide the human through the app (see
  [product.md](product.md)) — never suggest working around it by sending you a private key.
- **Cloud IDEs and sandboxes** — the process would start *inside the sandbox*, where the human's config,
  keystore and RPC env do not exist, so it boots unconfigured. Don't upload an operator key into a
  sandbox to make it work; run the server where the key already lives.

## When no envelop-mcp-lp tool exists at all

The server isn't connected yet — that's an install step for the **human**, not something you can fix with
a tool call. Hand them the shortest route for their client, and stay useful meanwhile: everything in
[product.md](product.md) works with no tools at all, and on claude.ai or a phone the server *cannot* be
installed, so the product half is the whole job (see the constraints above).

**Claude Code — one plugin, skill and both servers together:**

```
/plugin marketplace add https://unisafe.envelop.is/.claude-plugin/marketplace.json
/plugin install unisafe@envelop
```

Claude Code does **not** auto-update a third-party marketplace by default — only Anthropic's own. Turn it
on once: `/plugin` → **Marketplaces** → `envelop` → **Enable auto-update**. Without that, update by hand —
in your shell `claude plugin marketplace update envelop` then `claude plugin update unisafe@envelop`, or in
a session `/plugin marketplace update envelop` then **Update now** on the plugin in `/plugin` → Installed —
and finish with `/reload-plugins` (no restart needed). Either way a new plugin arrives only when its
`version` moves, i.e. on a package release.

The local server inside the plugin is different: it is started as `npx -y @envelop/mcp-lp` with no version,
and `npx` checks the registry on **every start** and fetches a newer release when there is one — so the
server is current after each reconnect even when the plugin is not. The cost of that check: if the GitLab
registry is unreachable, the local server does not start at all, even with the package in the npx cache
(`npm error code ECONNREFUSED` / `ENOTFOUND` in the client's MCP log). That is an outage upstream, not a
broken install — say so, and suggest retrying later.

(`https://gitlab.com/envelop/protocol-v2/stablelp-ui.git` works as the marketplace too — same catalog, same
plugin.) It carries the local server's command and the hosted server's URL, so nothing else is needed; if
they had already added a server by hand, one of the two registrations should go or every tool appears
twice.

**The hosted server by hand** — on any client that speaks Streamable HTTP, no registry and no install:

```bash
claude mcp add --transport http envelop-lp-insight https://unisafe.envelop.is/mcp
```

```toml
[mcp_servers.envelop-lp-insight]          # Codex, ~/.codex/config.toml
url = "https://unisafe.envelop.is/mcp"
```

Clients with a "remote MCP server" or "custom connector" field (claude.ai, Claude Desktop, phone apps)
take that URL directly; there is nothing to authenticate.

**Registering the local server by hand** — still supported, and the only route on clients with no plugin system.
It ships as **`@envelop/mcp-lp`** in the stablelp-ui project's **GitLab npm Package Registry** — it is
**not** on npmjs.org, so a bare `npx -y @envelop/mcp-lp` 404s. The `@envelop` scope has to be pointed at
that registry once. The project is public: no token, no `npm login`.

```bash
npm config set @envelop:registry https://gitlab.com/api/v4/projects/83757781/packages/npm/
claude mcp add envelop-mcp-lp -- npx -y @envelop/mcp-lp   # per project scope; run it where you work
claude mcp list                                            # ✔ Connected
```

Codex (`~/.codex/config.toml`) — same registry line first, then:

```toml
[mcp_servers.envelop-mcp-lp]
command = "npx"
args = ["-y", "@envelop/mcp-lp"]
```

Use the **`@envelop:`-scoped** form above. Don't suggest `npx --registry=<gitlab url>` as a shortcut: it
points every package at GitLab and the install dies fetching a transitive dep's tarball (`404 … is not in
this registry`).

- Package page — https://gitlab.com/envelop/protocol-v2/stablelp-ui/-/packages
- Source + full README — https://gitlab.com/envelop/protocol-v2/stablelp-ui/-/tree/master/mcp
- Released on a `mcp-v<version>` tag by CI; `npm view @envelop/mcp-lp version` (with the scope configured)
  tells you the latest published version.

The published binary is a single self-contained file with zero runtime dependencies — only Node ≥ 20.9 is
required, nothing is cloned or compiled.

## Installing this skill somewhere else

If the human wants this skill in another agent (Codex, Cursor, Copilot, Gemini CLI):

```bash
npx skills add https://unisafe.envelop.is   # add --agent codex, -g for user scope
```

To update it later: `npx skills update envelop-mcp-lp`. The command takes the bare site URL — the CLI finds
the skill through the site's `/.well-known/agent-skills/index.json`; a direct zip URL is refused by current
`skills` versions.

On claude.ai or Claude Desktop it is a manual upload: download https://unisafe.envelop.is/skills/envelop-mcp-lp-latest.zip
and add it under Skills. The
folder inside is named `envelop-mcp-lp` because the uploader requires the directory name to match — don't
suggest renaming it. `-latest.zip` is always the current version (older versions stay under `/.well-known/agent-skills/` for
the discovery index); the npm tarball carries the skill of its own release, which can be older. Claude Code users should take the plugin instead (above) — with auto-update enabled for the
`envelop` marketplace it is the only route that keeps the skill current without anyone re-running a command.

If you have a server but no installed copy of this skill, it is also served **as MCP resources** by both
servers — the same files under two schemes:

| Connected to | Entry point | A reference such as `references/product.md` |
|---|---|---|
| `envelop-mcp-lp` (local) | `envelop-mcp-lp://skill/SKILL.md` | `envelop-mcp-lp://skill/references/product.md` |
| `envelop-lp-insight` (hosted) | `envelop-lp-insight://skill/SKILL.md` | `envelop-lp-insight://skill/references/product.md` |

Each server's `instructions` string points at its own copy. The hosted one matters most: a phone or a
claude.ai session has no plugin, no zip and no local process, so those resources are the only manual it
can reach. Whichever you read, it matches the version that server is running.

## Unconfigured mode: three tools, and that's the whole surface

If `get_status` returns `configured: false`, the package is installed but knows nothing user-specific.
Only `setup_from_manager_url`, `setup_write_config` and this reduced `get_status` are registered — the
read and write tools are **absent**, not broken. Say that plainly instead of reporting the server as
faulty; it is the normal state of a fresh install. `walletError` at this stage likewise just means
`generate_wallet` hasn't run yet.

## The first-run interview

**Ask the human — never invent these values:**

1. **A manager page link**, e.g. `https://unisafe.envelop.is/manager/42161/0x6072…264b`. It carries the
   chain id, the manager address and the app origin in one paste. Ask them to open the manager in the app
   and copy the URL.
2. **An RPC endpoint for that chain.** It usually contains their provider key, which is exactly why it is
   not shipped with the package. Offer the alternative: keep it in the MCP client's env and pass
   `rpcUrlEnv: "<VAR_NAME>"` instead of the URL.
3. **Whether to allow broadcasting** (`execute`). Default to `false` — propose-only — until they say yes.

Then:

```
setup_from_manager_url  →  show the draft  →  setup_write_config  →  human reconnects (/mcp)  →  get_status
```

Once configured, the read tools — `get_manager_config`, `list_positions`, `get_pool_price`,
`oracle_status` — work **before any wallet exists**: show the human their manager first, then create the
operator key. Only `propose_*`, `execute_*` and `get_wallet` answer `no_wallet` until `generate_wallet` or
`import_wallet` has run.

`setup_from_manager_url` verifies the manager on-chain and reports owner / name / Stable-vs-Volatile and
whether an oracle is wired. Without an RPC it still parses the URL but returns `verified: false` and
`missing: ["rpcUrl"]`. Repeat it for further managers or chains — it merges into the same draft.

**The draft lives in this process only.** If the client reconnects between the two calls, it is gone and
`setup_write_config` has nothing to write — re-run `setup_from_manager_url`, or pass the full `config`
object explicitly. The file is written 0600 in a 0700 directory, and the RPC URL is redacted to
`https://<host>/… (key hidden)` in every response.

## Config shape

Found in this order: `$MCP_CONFIG` → `--config <path>` → `./envelop-mcp-lp.json` → 
`~/.config/envelop-mcp-lp/config.json`.

```jsonc
{
  "wallet": {                          // optional; see wallet.md
    "dir": "~/.foundry/keystores",
    "active": "envelop-mcp-lp-….json",
    "password": "",                    // "" is a valid, supported choice
    "passwordFile": "/abs/path"
  },
  "policy": {
    "maxOpsPerHour": 20,               // per chain, rolling hour, execute only
    "maxLegsPerCall": 8,
    "defaultSlippageBps": 50,
    "maxAmountPerTx": { "<lowercased token address>": "<base units>" }   // keys MUST be lower case: a checksummed key is silently ignored
  },
  "intentTtlBlocks": 200,              // global; ~50 s on Arbitrum, ~40 min on Ethereum
  "frontend": { "origin": "https://…", "enabled": false },   // advisory only, never calldata
  "chains": {
    "42161": {
      "rpcUrl": "https://…",           // or "rpcUrlEnv": "ARBITRUM_RPC_URL"
      "execute": false,
      "intentTtlBlocks": 2400,         // optional; overrides the global for this chain (~10 min here)
      "managers": [{ "address": "0x…", "type": "stable" | "volatile", "label": "…" }],
      "addresses": { "lens": "0x…", "stateView": "0x…", "fromBlock": 123 }   // only if this build lacks them
    }
  }
}
```

`execute` is per chain and defaults to `false`. Changing the config needs a reconnect to take effect —
the server reads it at boot.

**`maxAmountPerTx` is empty by default, and empty means no amount cap** — only the manager whitelist and
`maxOpsPerHour` are in force. Where it is set it bounds **every** operation: what one transaction picks
up and puts down, per token (the table in [tools.md](tools.md) says what is counted for each).
`setup_from_manager_url` returns `uncappedTokens`, the manager's managed tokens with their decimals, so
the choice can be put in front of the human before `execute` is turned on.

### Environment variables worth knowing

| Variable | Default | What it does |
|---|---|---|
| `MCP_CONFIG` | search order above | Explicit config path |
| `OPERATOR_KEYSTORE_PASSWORD` | — | Keystore passphrase; highest precedence |

`ENVELOP_API_URL` and `RPC_BUDGET_RPS` are gone with the reads they served: this server no longer scans
logs or calls the Envelop API, so there is nothing to pace and nothing to point elsewhere. If a provider
answers 429 now, it is the RPC URL itself that needs changing.

## On-chain prerequisites the human must do themselves

Per chain, from the owner wallet in the app (manager → Operators / Oracle):

1. `setOperator(<operator address>, true)` — until then every write fails closed with `NotAuthorized`.
2. Fund the operator address with gas **on that chain**.
3. The price oracle: managers are created with the protocol's oracle wired, and every operator swap **and
   liquidity add** needs it plus a fresh feed for **both** currencies of the pair. A missing feed is
   added by Envelop (the oracle's owner), not by the manager's owner.

You can check 1 and 3 yourself with `get_status` (`authorized`) and `oracle_status`.
