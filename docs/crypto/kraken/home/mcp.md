---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: digital_asset
domain: exchanges
provider: kraken
provider_name: Kraken
product: api
product_id: kraken
source_url: 'https://docs.kraken.com/home/mcp'
updated_at: 2026-12-23
---

# MCP server

> Give AI agents Kraken CLI commands as tools through the kraken-mcp Model Context Protocol server

kraken-cli ships a [Model Context Protocol](https://modelcontextprotocol.io) server, `kraken-mcp`, over stdio. It serves 155 of the CLI's commands as MCP tools that any MCP-compatible AI agent can call: Grok Bot, Claude, Grok Build (formerly Cursor), Codex, GitHub Copilot, Windsurf, and others. Tool calls run through the same command path as the CLI, with the same error handling and rate-limit behavior.

Streams (WebSocket feeds, recording, replay, session start), interactive commands, and the local credential commands `auth set`, `auth switch` and `auth reset` stay CLI-only. A tool call is one request and one response; a stream never returns. Run streams with the CLI, for example `kraken record`, and read the results back with tools such as `kraken_tape_list` and `kraken_explain_pnl`, or `kraken_session_show` with the `workspace` service.

`kraken-mcp` comes with the CLI install. [Install the CLI](https://docs.kraken.com/home/cli.md) first.

> [!WARNING]
>
> MCP is local-first and designed for your own machine. Any agent connected to the server uses the same Kraken account and API key permissions. Do not expose, tunnel, or share the server outside systems you control, and use least-privilege API keys.

## Quickstart

```bash theme={null}
kraken-mcp -s market,paper,feedback
```

This starts the server with market data, paper trading, and the feedback tool, which uploads the text you give it to Kraken. No credentials are required, and no tool can trade live or move funds.

## Client setup

> [tab] Grok Bot
>
> In Grok Bot, the server runs on the Bot's cloud computer, and every Bot on your account can use it. The CLI has to be installed there, even if it is already on your own machine. Ask a Bot to install it and add the server:
>
> ```text theme={null}
> Install kraken-cli on your cloud computer with the installer from
> https://github.com/krakenfx/kraken-cli, then add an MCP server named kraken that
> runs kraken-mcp by its absolute path with the arguments -s market,paper,feedback
> (no Kraken sign-in or API key is needed).
> ```
>
> The Bot may ask you to approve the install command and the new server. To check the setup, ask in your next message: `Use the kraken tools to show me the BTC price.` A computer update, **Recover** or **Reset** removes installed apps; if the Kraken tools stop working, send the setup prompt again.
>
> Read the [Grok Bot guide](https://github.com/krakenfx/kraken-cli/blob/main/guides/mcp.md#grok-bot) before a key goes on that computer: all your Bots share it, and a Bot also has a command line there, where `kraken` places real orders with no confirmation prompt.

> [tab] Claude Code
>
> Install the plugin, which adds the MCP server and the CLI's agent skills:
>
> ```text theme={null}
> /plugin marketplace add krakenfx/kraken-cli
> /plugin install kraken-cli@kraken
> ```
>
> Or register only the MCP server for your user:
>
> ```bash theme={null}
> claude mcp add --scope user kraken -- kraken-mcp -s market,paper,feedback
> ```
>
> The plugin asks for no API key. To add live trading, use `-s market,paper,trade` with a least-privilege API key (see [Authentication](#authentication)).
>
> Verify it is registered:
>
> ```bash theme={null}
> claude mcp list
> ```
>
> If it shows "Failed to connect", Claude Code cannot find `kraken-mcp` on its PATH. Quit Claude Code and start it again from a new terminal window, or register the full path, which works before `kraken-mcp` is on your PATH:
>
> ```bash theme={null}
> claude mcp add --scope user kraken -- "$HOME/.cargo/bin/kraken-mcp" -s market,paper,feedback
> ```
>
> If you set `CARGO_HOME`, use `$CARGO_HOME/bin/kraken-mcp` instead.

> [tab] Codex
>
> Add the server to `~/.codex/config.toml`:
>
> ```toml theme={null}
> [mcp_servers.kraken]
> command = "kraken-mcp"
> args = ["-s", "market,paper,feedback"]
> ```

> [tab] Claude Desktop
>
> Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:
>
> ```json theme={null}
> {
>   "mcpServers": {
>     "kraken": {
>       "command": "kraken-mcp",
>       "args": ["-s", "market,paper,feedback"]
>     }
>   }
> }
> ```
>
> Restart Claude Desktop to pick up the change.

> [tab] Grok Build
>
> Grok Build, formerly Cursor, still reads Cursor's MCP config files ([Grok Build MCP docs](https://docs.grok.com/build/agents-window/mcp)). Create or edit `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` in your project:
>
> ```json theme={null}
> {
>   "mcpServers": {
>     "kraken": {
>       "command": "kraken-mcp",
>       "args": ["-s", "market,paper,feedback"]
>     }
>   }
> }
> ```
>
> Reload the Grok Build window after saving.

> [tab] VS Code (Copilot)
>
> Create or edit `.vscode/mcp.json` in your workspace:
>
> ```json theme={null}
> {
>   "servers": {
>     "kraken": {
>       "type": "stdio",
>       "command": "kraken-mcp",
>       "args": ["-s", "market,paper,feedback"]
>     }
>   }
> }
> ```

> [tab] Windsurf
>
> Edit `~/.codeium/windsurf/mcp_config.json`:
>
> ```json theme={null}
> {
>   "mcpServers": {
>     "kraken": {
>       "command": "kraken-mcp",
>       "args": ["-s", "market,paper,feedback"]
>     }
>   }
> }
> ```
>
> Restart Windsurf to apply.

Other MCP clients take the same command and arguments: `kraken-mcp -s market,paper,feedback`. Gemini CLI users can install the extension instead: `gemini extensions install https://github.com/krakenfx/kraken-cli`.

If a client reports "Failed to connect" or cannot start the server, set `command` to the full path that `command -v kraken-mcp` prints. Desktop apps often do not see the PATH your terminal uses.

## Services

Pass `-s <services>` to control which command groups are exposed. Multiple services are comma-separated.

| Service | Tools | Auth | Risk level | What it exposes |
| :- | :-: | :- | :- | :- |
| `market` | 12 | No | None | Ticker, orderbook, trades, OHLC, spreads, asset info, tape library, new releases |
| `account` | 20 | Yes | Read-only, except `export-report`, `export-retrieve` and `export-delete` (dangerous) | Balances, fees, orders, trade history, ledgers, positions, exports |
| `paper` | 17 | Mixed | Simulation; `reset` is dangerous. In a live workspace, `status` and `balance` read the real account | Spot paper trading with live prices, P\&L explanation, research lab |
| `workspace` | 20 | Mixed | `reset`, `promote` and `create` with `mode: live` are dangerous; live workspaces reach the real account | Paper and live workspaces, sessions, recipes, reports, extensions |
| `futures-paper` | 17 | No | None (simulation) | Futures paper trading |
| `feedback` | 1 | No | Uploads text to Kraken | Product feedback upload to Kraken |
| `trade` | 9 | Yes | Dangerous | Place, amend, and cancel live Spot orders |
| `futures` | 39 | Mixed | Dangerous | Futures market data and order entry |
| `earn` | 6 | Yes | Dangerous | Staking allocations and deallocations |
| `funding` | 10 | Yes | Dangerous | Deposits, deposit addresses, withdrawals, and transfers |
| `subaccount` | 2 | Yes | Dangerous | Subaccount creation and transfers |
| `auth` | 2 | Mixed | Read-only | Credential status and validation |
| `all` | 155 | Mixed | Mixed | All of the above |

**Default** (no `-s` flag): `market`, `account`, `paper`, `workspace`, `feedback`.

`paper` and `workspace` need no key, except that copying an account's Spot fee rates (`fee_rates_from` on a paper `init`, `create`, or `reset`) signs a read with a key that has Query Funds.

The `feedback` tool sends the text you give it to Kraken over HTTPS, with the CLI version, OS, detected agent client, and install ID. Do not put secrets or personal data in it, and drop `feedback` from `-s` for an agent that reads untrusted input.

### Dangerous tools

Tools marked dangerous (order placement, withdrawals, transfers, workspace promotion) need your approval for every call. On a client that supports MCP elicitation, the server puts each dangerous call to you and runs it only if you approve; a prompt that gets no answer within 300 seconds fails closed. Inside a paper workspace, `order buy`, `order sell`, `order cancel` and `order cancel-all` fill on the simulator, so they run without approval.

A client that cannot show an elicitation gets no prompt from the server: the call runs when the model sets `acknowledged: true` in its arguments. A model should set it only after its human approved that exact call, so on such a client keep the client's own tool-approval prompt turned on. Start the server with `--allow-dangerous` to turn the gate off.

```bash theme={null}
# Ask for approval on every dangerous call
kraken-mcp -s all

# Turn the approval gate off (use in trusted, controlled environments only)
kraken-mcp -s all --allow-dangerous
```

### Local files

A tool call cannot make the server read a local file unless you start it with `--allow-local-files`, and then only a regular file. Without the flag, `@path` on the futures batch tools and the `kraken_order_batch` file return a `validation` error. Pass a futures batch inline instead; `kraken_order_batch` has no inline form, so it needs the flag.

### Workspaces

The server's workspace is fixed when it starts. Create the workspace first, then set `KRAKEN_WORKSPACE` in the server's `env` or add `--workspace <name>` to its `args`:

```json theme={null}
{
  "mcpServers": {
    "kraken": {
      "command": "kraken-mcp",
      "args": ["-s", "market,paper,feedback", "--workspace", "sandbox"]
    }
  }
}
```

The server does not start if that workspace does not exist, and no tool call can switch it to another one. With no workspace, the `paper` tools use the global paper account and the `order` tools address the real account.

## Authentication

Set credentials as environment variables in the client's MCP configuration, or in the shell that starts the server:

```bash theme={null}
export KRAKEN_API_KEY="your-key"
export KRAKEN_API_SECRET="your-secret"
kraken-mcp -s market,account,trade
```

Or store a key once in a terminal, with `kraken auth login` (browser sign-in, a restricted key with no withdrawal rights) or `kraken setup` (a key you created). The server reads the same active stored key as the CLI, again on every call that can sign. When a stored sign-in key expires, those calls fail with an `auth` error, and you run `kraken auth login` again. `kraken-mcp` takes no `--api-key` or `--api-secret` flags.

## What agents can do

With `market`, `paper`, and `feedback`, an agent can:

* Query live prices, orderbooks, and recent trades for any pair
* Place and cancel paper trades against live prices
* List recorded tapes and explain a stopped session's P\&L
* Check for a newer kraken-cli release with `kraken_whats_new`

With `account`, it can read balances, open orders, and the account's fee rates. With `trade` added, it can place, amend, and cancel live orders. With `funding`, it can initiate withdrawals. Scope services to the minimum your workflow requires.

## Safety notes

* The MCP server runs locally over stdio and is not exposed as a network service
* Use minimum-permission API keys scoped to what the agent actually needs
* The default service set places no live orders and moves no funds; its few dangerous tools (workspace promotion and reset, paper reset, export requests, retrieval and deletion) still need approval, and so does creating a live workspace
* Treat agent sessions with live trading scope the same as a logged-in user session
* Set position size limits and pair allowlists at the API key level on Kraken's settings page

## Agent resources

The CLI ships supplementary resources for agent integration:

| Resource | Purpose |
| :- | :- |
| [MCP guide](https://github.com/krakenfx/kraken-cli/blob/main/guides/mcp.md) | Client setup, service groups, approval for dangerous calls, Grok Bot |
| [AGENTS.md](https://github.com/krakenfx/kraken-cli/blob/main/AGENTS.md) | Full integration guide with patterns and constraints |
| [CONTEXT.md](https://github.com/krakenfx/kraken-cli/blob/main/CONTEXT.md) | Runtime context injected at session start |
| [agents/tool-catalog.json](https://github.com/krakenfx/kraken-cli/blob/main/agents/tool-catalog.json) | All 191 commands with parameter schemas; the `reach` field marks the 155 MCP tools |
| [agents/error-catalog.json](https://github.com/krakenfx/kraken-cli/blob/main/agents/error-catalog.json) | 10 error categories with retry guidance |
| [skills/](https://github.com/krakenfx/kraken-cli/tree/main/skills) | 59 pre-built workflow packages for common trading tasks |
| [CLAUDE.md](https://github.com/krakenfx/kraken-cli/blob/main/CLAUDE.md) | Claude-specific guidance for the CLI |
