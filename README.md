# Stock Screener Studio by ValuEdge

**Find stocks, compare competing investment criteria and understand what changed.** Start with a stock screen in plain language. Compare the same companies by estimated value, business quality and earnings growth, then see which assumptions change the shortlist.

## Try a question

- “Screen US industrial stocks with positive free cash flow at least 20% below estimated fair value. Show the applied rules and dates.”
- “Compare those results using price, quality and growth. Show an interactive board. What survives a 10% cut in estimated values?”
- “Find London listings above £2 billion in market value. Which currency and quote dates were verified?”
- “Show stocks that crossed above their 200-day average at the last completed US close with relative volume of at least 1.5.”
- “Compare these two snapshots. Which companies passed because of a price decline, and which passed because the estimate changed?”

## How it works

In Claude Code you can also install directly from the ValuEdge repository.

`/plugin install stock-screener-studio --marketplace valuedge-app/stock-screener-studio`

Install the plugin in Claude and sign in to Stock Screener – ValuEdge through the normal ValuEdge authorization screen for live research. Existing users can reuse the same connection. The remote connector provides the screen. The 24 skills organize criteria, challenge results and perform calculations on the evidence available to Claude.

**Build a screen.** Use fundamental, technical or hybrid US research where supported, or a supported international market. The connected tool determines available fields, markets, plan limits and page sizes. A limited preview is labeled as such. A completed-session signal is historical.

**Compare research methods.** Explore margin of safety, capital efficiency, earnings growth, reinvestment, balance sheet strength, dividend coverage and downside risk. The workflows draw on published investment research. Thresholds are illustrative unless specified. No investor endorses these screens. Some methods, including a full Piotroski score, Greenblatt ranking and calendar momentum, require additional comparable financial statements or return histories that a screen alone may lack.

**Inspect the evidence.** Ask for a comparison board on clients that support HTML output. Its local controls change the valuation haircut and discount threshold, isolate one-rule misses and compare dated snapshots. Missing observations remain distinct from failed tests. Other clients get the evidence table in text. The [board template](skills/method-comparison/assets/board.html) also works offline with its clearly fictional example or a compatible snapshot.

**Review changes.** Keep a portable recipe or an optional private snapshot for a later review. When a continuation is available, review the restored filters directly in ValuEdge. Saving and applicable alerts require separate user action in ValuEdge. The plugin itself does not operate a background service, send email, modify portfolios or place trades.

## Data and access

For live screens Claude sends structured public-market criteria such as the exchange, sector, filter values and pagination to [ValuEdge](https://valuedge.app/mcp/screener) using your authorized account. ValuEdge processes the request, connection and usage information to provide results and enforce account limits. Results are returned to Claude. Use the normal authorization flow and keep credentials, holdings and personal information out of filter values. The plugin requires no API keys or local installation scripts. The board makes no network requests and has no analytics. Files and artifacts you choose to save can contain your research. Keep them private.

A ValuEdge account is required for live screens. Some capabilities require a paid plan. You can use supplied financial figures for research checks without running a live screen. Model estimates are uncertain, coverage can be partial, and source dates can differ. This is educational investment research. It does not provide personalized financial advice, trade execution or guaranteed returns.

[Setup](https://valuedge.app/connect/stock-screener-mcp) · [Plans](https://valuedge.app/pricing) · [Privacy](https://valuedge.app/privacy) · [Terms](https://valuedge.app/terms) · [Support](https://valuedge.app/contact)

The MIT license covers the plugin files. Service access, trademarks and market data remain subject to their respective terms.
