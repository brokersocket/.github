# Brokersocket

Hosted **MetaTrader 5, MetaTrader 4 and cTrader accounts** behind one **REST API**, with **price streaming**, **TradingView alert hooks**, a **Trade copier**, **Rules**, a **Trade journal**, **Hosted EAs**, **webhooks** and an **MCP server**.

Brokersocket runs your MT5 and MT4 accounts on its own hosts, each in its own terminal, and connects your cTrader accounts through cTrader's own API. Trade, read positions and history, and get prices and bars from Linux, macOS, Windows, serverless functions or AI apps, with no Windows VPS and no terminal on your machine.

- **Website:** https://brokersocket.com
- **Dashboard:** https://app.brokersocket.com
- **Documentation & OpenAPI:** https://docs.brokersocket.com
- **MCP endpoint:** `https://mcp.brokersocket.com`

## What it covers

- **Platforms:** [MT5](https://docs.brokersocket.com/accounts), [MT4](https://docs.brokersocket.com/mt4) and [cTrader](https://docs.brokersocket.com/ctrader) accounts all connect straight away in the dashboard: MT5 and MT4 with your broker server, login and password, and cTrader with your cTrader ID.
- **[REST API](https://docs.brokersocket.com/api/place-an-order):** one set of calls for MT5, MT4 and cTrader accounts. Each trade call is one trade request, sent once and answered with the platform's own result.
- **[Price streaming](https://docs.brokersocket.com/price-streaming):** live bid and ask for up to 50 symbols per account over one WebSocket, pushed as the broker sends them.
- **[TradingView alerts](https://docs.brokersocket.com/tradingview):** a hook turns each alert into trades on up to 20 of your accounts.
- **[Trade copier](https://docs.brokersocket.com/trade-copier):** copy one account's trades to up to 20 others in your workspace, across platforms, sized for each, with a trace of every copy.
- **[Rules](https://docs.brokersocket.com/rules):** automatic position management (breakeven, trailing stops, profit ladders, default SL/TP, max hold time) and account risk guards (daily loss, daily profit, consistency, max drawdown, overtrading, trading hours) on MT5, MT4 and cTrader accounts.
- **[Trade journal](https://docs.brokersocket.com/journal):** permanent round-trip trades synced from connected MT5, MT4 and cTrader accounts, with initial risk, `Verified R`, MAE and MFE, playbooks, reports, exports and public track records.
- **[Hosted EAs](https://docs.brokersocket.com/hosted-eas):** run your own Expert Advisors around the clock on up to 15 charts per account, uploaded compiled or compiled from MQL source (MT5 and MT4 accounts only).
- **[Webhooks](https://docs.brokersocket.com/webhooks):** a signed POST to your own server when a deal fills, a request settles, an account drops, a rule triggers or locks, or an alert is refused.
- **[MCP server](https://docs.brokersocket.com/mcp):** let Claude, ChatGPT or any MCP app read and trade your accounts and manage hooks, Trade copiers, Rules, Trade journal, Hosted EAs and webhooks, with the workspaces and scopes you approve.

## Official repositories

| Repository | Description | Install / Link |
| --- | --- | --- |
| [brokersocket-python](https://github.com/brokersocket/brokersocket-python) | Official Python SDK (sync + `asyncio`, Python 3.10+) for account calls, price streaming, Trade copier, webhooks, Rules, Trade journal and Hosted EAs | `pip install brokersocket` ([PyPI](https://pypi.org/project/brokersocket/)) |
| [brokersocket-node](https://github.com/brokersocket/brokersocket-node) | Official TypeScript & Node.js SDK (zero runtime deps, Node 22+ ESM) for account calls, price streaming, Trade copier, webhooks, Rules, Trade journal and Hosted EAs | `npm install brokersocket` ([npm](https://www.npmjs.com/package/brokersocket)) |
| [brokersocket-mcp](https://github.com/brokersocket/brokersocket-mcp) | Hosted MCP server setup for Claude, ChatGPT, Cursor and other MCP apps, covering account calls, TradingView hooks, Trade copier, webhooks, Rules, Trade journal and Hosted EAs | [MCP docs](https://docs.brokersocket.com/mcp) |
| [brokersocket-examples](https://github.com/brokersocket/brokersocket-examples) | Runnable Python, TypeScript, Cloudflare Worker, and TradingView alert examples | [Quickstart](https://docs.brokersocket.com/quickstart) |

See [SDKs](https://docs.brokersocket.com/sdks) for a first call in each language. The API is JSON over HTTPS, so plain HTTP works from any language too.

## Support

- SDK or example issues: open an issue in the matching repository.
- Account or billing questions: [support@brokersocket.com](mailto:support@brokersocket.com).
