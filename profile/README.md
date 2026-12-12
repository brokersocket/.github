# Brokersocket

Hosted **MetaTrader 5, MetaTrader 4 and cTrader accounts** behind one **REST API**, with an **MCP server**, **TradingView alert hooks**, a **Trade copier** and **webhooks**.

Brokersocket runs your MT5 and MT4 accounts on its own hosts, each in its own terminal, and connects your cTrader accounts through cTrader's own API. Trade, read positions and history, and get prices and bars from Linux, macOS, Windows, serverless functions, or AI apps, with no Windows VPS and no terminal on your machine.

- **Website:** https://brokersocket.com
- **Dashboard:** https://app.brokersocket.com
- **Documentation & OpenAPI:** https://docs.brokersocket.com
- **MCP endpoint:** `https://mcp.brokersocket.com`

## What it covers

- **Accounts API:** one set of calls for MT5, MT4 and cTrader accounts. Each trade call is one trade request, sent once and answered with the platform's own result. Where MT4 and cTrader differ from MT5: [MT4 accounts](https://docs.brokersocket.com/mt4), [cTrader accounts](https://docs.brokersocket.com/ctrader).
- **Platforms:** MT5 and cTrader accounts connect straight away (cTrader with your cTrader ID). MT4 hosting is set up for a workspace on request.
- **[TradingView alerts](https://docs.brokersocket.com/tradingview):** a hook turns each alert into trades on up to 20 of your accounts.
- **[Trade copier](https://docs.brokersocket.com/trade-copier):** copy one account's trades to up to 20 others in your workspace, across platforms, sized for each.
- **[Webhooks](https://docs.brokersocket.com/webhooks):** a signed POST to your own server when a deal fills, a request settles, an account drops or an alert is refused.
- **[MCP server](https://docs.brokersocket.com/mcp):** let Claude, ChatGPT or any MCP app read and trade your accounts and set up hooks, copiers and webhooks, with the workspaces and scopes you approve.

## Official repositories

| Repository | Description | Install / Link |
| --- | --- | --- |
| [brokersocket-python](https://github.com/brokersocket/brokersocket-python) | Official Python SDK (sync + `asyncio`, Python 3.10+) for account, Trade copier and webhook calls | `pip install brokersocket` ([PyPI](https://pypi.org/project/brokersocket/)) |
| [brokersocket-node](https://github.com/brokersocket/brokersocket-node) | Official TypeScript & Node.js SDK (zero runtime deps, Node 22+ ESM) for account, Trade copier and webhook calls | `npm install brokersocket` ([npm](https://www.npmjs.com/package/brokersocket)) |
| [brokersocket-mcp](https://github.com/brokersocket/brokersocket-mcp) | Hosted MCP server setup for Claude, ChatGPT, Cursor, and other MCP apps, for MT5, MT4 and cTrader accounts | [MCP docs](https://docs.brokersocket.com/mcp) |
| [brokersocket-examples](https://github.com/brokersocket/brokersocket-examples) | Runnable Python, TypeScript, Cloudflare Worker, and TradingView alert examples | [Quickstart](https://docs.brokersocket.com/quickstart) |

See [SDKs](https://docs.brokersocket.com/sdks) for a first call in each language. The API is JSON over HTTPS, so plain HTTP works from any language too.

## Support

- SDK or example issues: open an issue in the matching repository.
- Account or billing questions: [support@brokersocket.com](mailto:support@brokersocket.com).
