---
name: session-scan
description: "Run an end-of-day technical stock scanner for US moving average crossings, RSI, volatility, volume and trend filters."
---

# Use the last completed US session

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"technical","technical_filters":{"priceSma200State":"crossed_above","relativeVolumeMin":1.5}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Procedure

1. Confirm US daily intent and a supported technical operator. State and crossing are different. An above request can include a fresh upward crossing. A crossing requires an observed transition on the session.
2. Keep RSI on 0–100, relative volume as a multiple, prices in their quotation units and percentage distances as fractions. Use the server's completed-session date and adjustment basis. Do not simulate intraday triggers.
3. Use technical filters alone. Avoid implicit valuation or market cap criteria. Check the session, missing observations, split adjustments and any paging limits before comparing.
4. Show symbol, session, exact state, observed metric and a reason to recheck. Do not claim predictive accuracy.

## Check the result

A stock above SMA200 for a week is in an above screen. Only a newly verified crossing qualifies for crossed_above. If technical mode is missing, state that explicitly.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “Find US stocks that crossed above their 200-day SMA on the last completed session with relative volume of at least 1.5.”

Outside this workflow — “Set an intraday trading stop.”
