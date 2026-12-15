---
name: reinvestment-room
description: "Find profitable compounders and evaluate whether retained capital can earn attractive incremental returns, inspired by Terry Smith."
---

# Measure the runway for reinvestment

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"fundamental","filters":{"roicMin":0.18,"revenueCagr3yMin":0.08,"positiveFcfOnly":true}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Pair a high ROIC with multi-year sales growth and positive FCF. Verify that growth measures annual compounding over three years rather than a single-year rate.
2. For available statements calculate ΔNOPAT / Δinvested capital across the same span. Report the reinvestment lag. Separate acquisitions, goodwill, foreign exchange and share repurchases. A small or negative capital change makes the estimate unreliable.
3. Estimate the reinvestment rate needed for steady growth as growth / incremental return. Compare it with cash retained after owner distributions. Label it an assumption if incremental returns are unavailable.
4. Present historical return, evidence of runway, price risk and the specific finding that would overturn the thesis.

## Check the result

Growth of 8% at a sustained 20% incremental return needs 40% reinvestment. A historic 20% ROIC alone does not verify the assumption.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

Method reference — [Fundsmith · NZZ interview, 2024](https://www.fundsmith.co.uk/news/2024/5553-the-market-nzz-valuation-is-not-as-important-as-quality/). Use the analytical principle. Any example cutoffs belong to this workflow, with no claim of replication or endorsement.

## Routing examples

Use for “Screen US companies with ROIC above 18%, three-year revenue CAGR of at least 8% and positive FCF.”

Outside this workflow — “Give me a dividend yield screen.”
