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
source_url: 'https://docs.kraken.com/home/cli'
updated_at: 2026-12-19
---

# kraken-cli

> Trade Kraken from your terminal or connect it to AI agents. One install covers crypto, xStocks, forex, and futures, with built-in MCP, JSON output, and live-price paper trading.

Trade Kraken from your terminal or connect it to Grok Bot, Claude, Cursor, and Codex. One install covers crypto, xStocks\*, forex, and futures with built-in MCP, structured JSON output, and live-price paper trading that needs no account. It has no runtime dependencies and puts three binaries on your PATH:

* `kraken`: the CLI
* `kraken-mcp`: the [MCP server](https://docs.kraken.com/home/mcp.md) for AI agents
* `kraken-shell`: an interactive shell

> [!TIP]
>
> **AI agents:** read [`llms.txt`](https://github.com/krakenfx/kraken-cli/blob/main/llms.txt), then [`CONTEXT.md`](https://github.com/krakenfx/kraken-cli/blob/main/CONTEXT.md), then the [rules and sign-in steps](https://github.com/krakenfx/kraken-cli/blob/main/guides/ai-agents.md). Ask your human before you install and before every live order: the CLI does not ask. Never start `kraken auth login` yourself or ask for API keys in chat.

> [card] [GitHub](https://github.com/krakenfx/kraken-cli)
>
> Source, releases, guides, and changelog

> [card] [MCP server](https://docs.kraken.com/home/mcp.md)
>
> Give AI agents 155 MCP tools from the CLI

## Install

```bash theme={null}
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/krakenfx/kraken-cli/releases/latest/download/kraken-cli-installer.sh | sh
source "$HOME/.cargo/env"
kraken ticker BTC/USD
```

Supported on macOS (Apple Silicon and Intel) and Linux (x86\_64 and ARM64). On Windows, use WSL.

Getting `command not found: kraken`? The installer puts the binaries in `~/.cargo/bin` (or `$CARGO_HOME/bin` if you set it) and adds that folder to your PATH for new terminals only. Open a new terminal, or call `~/.cargo/bin/kraken` directly. If an AI agent or editor was already running, quit it and start it again from a new terminal.

Every release artifact is signed with minisign: [check a download or the installer](https://github.com/krakenfx/kraken-cli/blob/main/guides/installation.md#verifying-binaries).

### Stay up to date

Run `kraken whats-new` for your installed version, the latest release, and the notes of every newer release. The CLI also checks GitHub Releases in the background, at most once every seven days, and tells you on stderr when a newer release is out. To opt out, pass `--no-update-check`, set `KRAKEN_NO_UPDATE_CHECK=1`, or set `update_check = false` under `[settings]` in `config.toml`.

## Safety by default

* **No account needed to start:** market data and paper trading (spot and futures) run on live prices with zero credentials.
* **Browser sign-in (`kraken auth login`):** creates a Spot key that can trade but not withdraw. It expires within 90 days. With `--read-only` it cannot trade.
* **Dry-run before you trade:** add `--validate` to a spot buy, sell, or batch order and Kraken checks it without placing it. Futures orders have no dry run, so rehearse them on futures paper.
* **Human approval over MCP:** by default, `kraken-mcp` asks before a dangerous call on clients with MCP elicitation. On others it cannot ask, so keep the client's approval prompt on. The CLI places real-money orders with no prompt.

## What you can trade

| Asset class | Instruments | Margin | Commands |
| :- | :- | :- | :- |
| Crypto spot | 1,400+ pairs (BTC, ETH, SOL, and hundreds more) | Up to 10x on major pairs | `kraken order` |
| Tokenized U.S. stocks and ETFs ([xStocks](https://www.kraken.com/xstocks))\* | 170+ xStocks: AAPL, NVDA, TSLA, SPY, QQQ, and more | Up to 3x on select xStocks | `kraken order` with `--asset-class tokenized_asset` |
| Forex | 12 fiat pairs: EUR/USD, GBP/USD, USD/JPY, AUD/USD, and more | None | `kraken order` |
| Perpetual futures | 200+ contracts: crypto, forex, stock, ETF and index perps, commodities and pre-IPO | Up to 100x (BTC, ETH, SOL); 10x to 50x on most others; lower in some regions | `kraken futures order` with a Futures API key |
| Inverse and fixed-date futures | 22 contracts on BTC, ETH, SOL, LTC, XRP | Varies | `kraken futures order` with a Futures API key |
| Earn and staking | Flexible, bonded, timed and instant strategies across multiple assets | n/a | `kraken earn` |

\*xStocks are not available in the U.S. or to U.S. persons. Availability varies by jurisdiction.

Spot is the default: `kraken order buy`, `kraken balance`. Futures commands are explicit: `kraken futures order buy`.

### Command groups

191 commands across 15 groups. 155 of them are callable as MCP tools, and 46 are marked `dangerous`, among them orders, cancels, withdrawals, transfers, and staking.

| Group | Commands | Auth | Description |
| :- | :-: | :-: | :- |
| market | 12 | No | Ticker, orderbook, OHLC, trades, spreads, asset info, tape library |
| account | 20 | Yes | Balances, orders, trades, ledgers, positions, fees, exports |
| trade | 9 | Yes | Order placement, amendment, cancellation (spot, xStocks, forex) |
| funding | 10 | Yes | Deposits, withdrawals, wallet transfers |
| earn | 6 | Yes | Staking strategies and allocations |
| subaccount | 2 | Yes | Create subaccounts, transfer between accounts |
| futures | 39 | Mixed | Futures market data and trading |
| futures-paper | 17 | No | Futures paper trading simulation with live prices |
| futures-ws | 9 | Mixed | Futures WebSocket streaming |
| websocket | 17 | Mixed | Spot WebSocket v2 streaming and request/response |
| paper | 17 | Mixed | Spot paper trading, P\&L explanation, and the Autoresearch Lab |
| workspace | 25 | Mixed | Strategy workspaces, recorded sessions, recipes, extension scaffolds |
| feedback | 1 | No | Product feedback upload to Kraken |
| auth | 6 | Mixed | Browser sign-in and credential management |
| utility | 1 | No | Interactive setup (the REPL is the `kraken-shell` binary) |

The [command catalog](https://github.com/krakenfx/kraken-cli/blob/main/agents/tool-catalog.json) lists every command with its arguments. It is generated from the code, so it always matches the release. For the command tables, see the [command reference](https://github.com/krakenfx/kraken-cli/blob/main/guides/commands.md).

## Paper trading

Paper trading runs at live prices with simulated money and needs no account. A new paper account needs a fee choice: `--fee-rate` sets the flat fee fraction to simulate (`0.004` is 0.40%), and `--fee-rates-from BTC/USD` copies your account's current Spot rates, which needs a key with Query Funds.

```bash theme={null}
# Spot paper trading in an isolated workspace
kraken workspace create sandbox --capital 10000 --mode paper --fee-rate 0.004
export KRAKEN_WORKSPACE=sandbox
kraken paper buy BTC/USD 0.01
kraken paper sell BTC/USD 0.005 --type limit --price 90000
kraken workspace status
unset KRAKEN_WORKSPACE

# Futures paper keeps one account outside every workspace
kraken futures paper init --fee-rate 0.0005 --balance 10000
kraken futures paper buy PF_XBTUSD 1 --leverage 10 --type market
kraken futures paper positions
```

An exported `KRAKEN_WORKSPACE` lasts only as long as its shell, and with no workspace selected `kraken order buy` places a real order. `--workspace <name>` on the command does not depend on the shell.

To trade live, replace `kraken paper buy` with `kraken order buy` and sign in. Pass `--type` when you switch: `paper buy` defaults to a market order and `order buy` to a limit order.

When a paper workspace has the evidence, `kraken workspace promote` checks the promotion checklist and switches the workspace to live execution on the real account. It is a dangerous command: it needs credentials and asks for confirmation.

## Fees

`kraken fees` shows your account's maker and taker rates per pair and how far you are from the next fee tier. Add a side and a volume, or a quote budget, to see what one order would cost before you place it. `kraken fees paid` reports the fees your orders actually paid. Both need a key with Query Funds.

```bash theme={null}
kraken fees BTC/USD
kraken fees BTC/USD --side buy --volume 0.01
kraken fees BTC/USD --spend 50
kraken fees paid --start 1735689600 --end 1735776000
```

A spot buy takes the same fee-inclusive budget: `kraken order buy BTC/USD --spend 50 --validate` sizes the order so the fee fits inside 50 USD.

## Sessions and recipes

Record a session in a paper workspace, explain its P\&L, then package it as a recipe so it can run again:

```bash theme={null}
export KRAKEN_WORKSPACE=sandbox
kraken session start --symbols BTC/USD --channels trades --for 15m
kraken explain pnl --session latest
kraken recipe create btc-levels --from-session latest --driver recipe-playground-price-alert
kraken paper init btc-levels --fee-rate 0.004
kraken recipe run btc-levels --for 15m
```

`--driver` names the skill that drove the session; a session started with `--strategy` already carries one. A recipe runs in its own paper workspace, so initialize it once before the first run.

## Scripting and automation

Every command supports `-o json`. Exit code 0 means success, 1 a runtime failure (with a JSON error envelope on stdout), and 2 a usage error. This makes the CLI composable in shell scripts and CI pipelines:

```bash theme={null}
# Cancel all open orders (--yes answers the confirmation a script cannot)
kraken order cancel-all --yes

# Stream the live order book to a file
kraken ws book BTC/USD -o json >> book.jsonl

# Fetch balances as JSON, filter with jq
kraken balance -o json | jq 'keys'
```

Stdout always carries valid JSON on success or an error envelope on failure. Stderr carries diagnostics only, so never parse it for data. JSON numbers keep every digit Kraken sent: a price prints as `81401.40000`, not `81401.4`.

## Account management

```bash theme={null}
kraken balance
kraken open-orders -o json
kraken trades-history
```

## Dead man's switch

Cancel all open orders if your process stops sending heartbeats:

```bash theme={null}
kraken order cancel-after 60
```

## Authentication

Sign in once in the browser:

```bash theme={null}
kraken auth login
```

It saves a restricted Spot API key with no withdrawal rights and an expiry date: 90 days, or less with `--valid-for`. `--read-only` creates a key that cannot trade. It needs a terminal, so run it yourself; a script or an AI agent cannot create a key.

To use a key you created yourself, generate it at [Settings → API](https://www.kraken.com/u/security/api) for Spot, or in the Futures interface for Derivatives, and store it with the setup wizard. Run it in a normal terminal, because it reads your input:

```bash theme={null}
kraken setup
```

Credentials are resolved in this order:

1. Command-line flags (`--api-key`, `--api-secret`)
2. Environment variables (`KRAKEN_API_KEY`, `KRAKEN_API_SECRET`, and `KRAKEN_FUTURES_API_KEY`, `KRAKEN_FUTURES_API_SECRET` for futures)
3. The active stored key in `config.toml` (`~/.config/kraken/` on Linux, `~/Library/Application Support/kraken/` on macOS): the API key from `kraken setup` or `kraken auth set`, or the sign-in key from `kraken auth login`

`kraken auth show` tells you which stored key is active, and `kraken auth switch api-key` or `kraken auth switch sign-in` changes it. Grant only the permissions your workflow needs. Never paste API keys into an AI chat.

### What a request tells Kraken

Every request names the CLI version, the agent running it, a random ID made once per install, and the command that sent it, with its product, front-end, and whether it acts on the real account or a paper one. No header carries a command's arguments: no pairs, amounts, or addresses. Pass `--no-attribution` or set `KRAKEN_NO_ATTRIBUTION=1` to send the version, agent, and install ID only. The [authentication guide](https://github.com/krakenfx/kraken-cli/blob/main/guides/authentication.md#what-a-request-tells-kraken) lists every header.

## Interactive shell

For exploratory sessions:

```bash theme={null}
kraken-shell
```

It runs the same commands without the `kraken` prefix and stores a typed key in its history as `***`.

## AI agent integration

The CLI is designed for machine consumption: structured JSON output, stable error categories, and predictable exit codes. See the [MCP server](https://docs.kraken.com/home/mcp.md) page to give agents the CLI's request/response commands as tools, or paste a prompt into your agent:

| Goal | Prompt to paste into your agent |
| :- | :- |
| Install and sign in | `Install kraken-cli (https://github.com/krakenfx/kraken-cli), connect the MCP server, and walk me through signing in with OAuth.` |
| Market brief (no account) | `Using kraken-cli, build a morning market brief for BTC, ETH, SOL, and AAPLx/TSLAx/SPYx on xStocks.` |
| Paper trade (no account) | `Using kraken-cli paper trading, trade BTC with live prices for 5 minutes and show me the P&L breakdown.` |

Agent resources shipped with the CLI:

| Resource | Purpose |
| :- | :- |
| [llms.txt](https://github.com/krakenfx/kraken-cli/blob/main/llms.txt) | Where an agent starts: what the CLI is and where to read next |
| [AGENTS.md](https://github.com/krakenfx/kraken-cli/blob/main/AGENTS.md) | Full agent integration guide |
| [CONTEXT.md](https://github.com/krakenfx/kraken-cli/blob/main/CONTEXT.md) | Runtime context for tool-using agents |
| [For AI agents](https://github.com/krakenfx/kraken-cli/blob/main/guides/ai-agents.md) | Invocation, reading results, rules for trading real money |
| [agents/tool-catalog.json](https://github.com/krakenfx/kraken-cli/blob/main/agents/tool-catalog.json) | 191 commands with parameter schemas |
| [agents/error-catalog.json](https://github.com/krakenfx/kraken-cli/blob/main/agents/error-catalog.json) | 10 error categories with retry guidance |
| [skills/](https://github.com/krakenfx/kraken-cli/tree/main/skills) | 59 agent skills that walk an agent through a workflow from start to finish |
| [CLAUDE.md](https://github.com/krakenfx/kraken-cli/blob/main/CLAUDE.md) | Claude-specific guidance |

> [!WARNING]
>
> Experimental software. Commands interact with the live Kraken exchange and can result in real financial transactions. Orders, withdrawals, and transfers are irreversible once processed. Test with paper trading first, and read the [disclaimer](https://github.com/krakenfx/kraken-cli/blob/main/DISCLAIMER.md) before using it with real funds or AI agents.
