---
name: price-cushion
description: "Find stocks below estimated fair value with a Graham-inspired margin of safety. Use for discount screens and distinguishing discount from upside."
---

# Measure the price cushion

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"filters":{"minMarginOfSafety":0.2}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Procedure

1. Set the minimum discount and eligible universe. If the user requests Graham's net-net calculation, identify the need for current assets, liabilities and shares instead.
2. Check the returned rules, including the classic screen's effective market cap floor and valid-estimate constraint. Use positive, contemporaneous, same-unit price P and fair value V. Suppress stale or currency-mismatched rows.
3. Calculate discount as 1 − P/V and potential upside as V/P − 1. Rank eligible rows by the requested measure. Show the price source date if known, the estimate update and the maximum qualifying price V × (1 − target).
4. Highlight the weakest estimate evidence and what could erase the cushion. Never infer a liquidation value from a model estimate.

## Check the result

At 80 versus 100, the discount is 20% and upside is 25%. At a 20% floor this is a boundary pass. Use unrounded numbers for eligibility.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

Method reference — [Columbia · Buffett on Graham & Dodd](https://business.columbia.edu/insights/chazen-global-insights/superinvestors-graham-and-doddsville). Use the analytical principle. Any example cutoffs belong to this workflow, with no claim of replication or endorsement.

## Routing examples

Use for “Screen for US companies at least 20% below estimated fair value. Show the threshold price for each.”

Outside this workflow — “Calculate net current asset value per share.”
