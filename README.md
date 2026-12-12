# AlphaYou for Claude

Ask Claude about public filings: insider Form 4s, Congress disclosures, 13F holdings of hedge funds, or public Hyperliquid wallets. Answers keep the original sources, dates and coverage limits.

## Install

**Claude web or desktop**

1. Open Customize → Plugins → Discover, search AlphaYou and choose Add.
2. Open AlphaYou's Connectors tab. If `alphayou` says Not added, choose Connect → Continue, keep No sign-in selected, then Add.
3. Choose Connect again. Confirm Connected before starting a new chat. Installing the plugin alone does not connect its tools.

**Claude Code**

In Claude Code (2.1.275 or later), one command:

```
/plugin install alphayou --marketplace vanshb95/alphayou-claude-plugin
```

Or from your shell:

```
claude plugin marketplace add vanshb95/alphayou-claude-plugin
claude plugin install alphayou@alphayou
```

In Claude on the web or desktop, without the plugin: add `https://alphayou.net/api/mcp/market?utm_source=claude` as a custom connector in Claude's connector settings. No sign-in is needed.

## What you can ask

- A full stock overview: who is buying or selling, the latest earnings and guidance, recent SEC filings and the next earnings date, in one answer.
- Hedge fund 13F changes and AlphaYou's public fund scoreboard, with the window and benchmark.
- Smart money in a stock: funds (13F), Congress, insiders (Form 4), government contracts, influencers and tracked top traders, each with its own date and source link.
- Company facts from SEC filings: financials, reported earnings and management guidance, announced earnings dates and financial quality ratios.
- US macro data and weekly CFTC futures positioning for context.
- Hyperliquid research: rank and compare public wallets by their historical record, and inspect positions, observed activity and market context.

Try: "Show insider buying and selling in AAPL, with Form 4 filing links and dates", "Which hedge funds changed their NVDA holdings in the latest 13F filings?", "Rank Hyperliquid traders by Sharpe and show what the best three hold".

## What this plugin connects to

It adds one remote MCP server, `https://alphayou.net/api/mcp/market?utm_source=claude`, with 20 read-only tools. No sign-in, account, API key or credentials are needed. The `utm_source=claude` part only tells AlphaYou that the request came from Claude. It is not authentication.

## Skills and commands

Six skills tell Claude when to use the tools and how to present the answer: `stock-research`, `smart-money-check`, `fund-tracker`, `hyperliquid-wallet-research`, `company-filings-brief` and `market-brief`. Six commands start them directly: `/alphayou:research`, `/alphayou:smart-money`, `/alphayou:fund`, `/alphayou:wallet`, `/alphayou:compare-wallets` and `/alphayou:brief`.

Skills and commands are plain Markdown instructions. The plugin runs no scripts, hooks or local servers, and its only network destination is the AlphaYou server above.

## What is sent

Only what a question needs: stock tickers, research filters, public wallet addresses, asset names and comparison choices. AlphaYou records which tool was used, the ticker, whether the call succeeded, how long it took and that the request came from Claude. It does not record full chats, wallet addresses, emails or a persistent user identifier. See the [privacy policy](https://alphayou.net/legal/privacy).

## What it does not do

This is research only. It never connects a wallet, signs, trades, copies a trader, sets up alerts or gives personal advice or position sizing. Missing coverage is reported as unknown, never as zero. Nothing here is investment advice.

## Links

- Website and help: https://alphayou.net/connectors
- Privacy policy: https://alphayou.net/legal/privacy
- Terms: https://alphayou.net/legal/terms
- Support: info@alphayou.net

## License

MIT, see LICENSE. The license covers the files in this repository, not the AlphaYou service or its data.
