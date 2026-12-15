---
name: growth-vs-price
description: "Find growth at a reasonable price using a Lynch-inspired PEG and annual EPS growth screen. Test the earnings base and forecast horizon."
---

# Check what the PEG is comparing

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"fundamental","filters":{"pegRatioMax":1,"epsGrowthYoyMin":0.1}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Procedure

1. Label annual growth, trailing growth and forward estimates separately. Require positive PEG and meaningful positive base earnings. A percentage rebound from losses is unsuitable.
2. Confirm PEG < the cap and annual EPS growth ≥ the requested floor. Do not attribute the vendor's PEG denominator to historical growth unless documented.
3. If constructing a separate ratio with user-specified growth, divide P/E by growth in percentage points. State the period and distinguish it from reported PEG. Flag share count changes, tax reversals and one-off gains.
4. Group cyclicals, steady growers and early-stage businesses separately when evidence permits. Report which comparison fails under a lower growth assumption.

## Check the result

At 18× earnings and a chosen growth rate of 20%, the constructed PEG is 0.90. At 12% it becomes 1.50. A PEG of exactly 1 fails a below-one request.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

Method reference — [Fidelity · Investing Legends, Lynch section](https://www.fidelity.com/bin-public/060_www_fidelity_com/documents/learning-center/Presentation_Investing%20legends.pdf). Use the analytical principle. Any example cutoffs belong to this workflow, with no claim of replication or endorsement.

## Routing examples

Use for “Find US stocks with positive PEG below 1 and annual EPS growth of at least 10%. Flag weak comparisons.”

Outside this workflow — “List the holdings of Magellan.”
