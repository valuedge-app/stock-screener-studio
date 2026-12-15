---
name: quality-dimensions
description: "Screen for profitability, growth and balance sheet quality using dimensions from Quality Minus Junk research, with sector comparisons."
---

# Look for agreement across quality dimensions

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"fundamental","filters":{"operatingMarginMin":0.12,"revenueGrowthYoyMin":0.05,"debtEquityMax":0.7}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Define the industry group. Show operating profitability, sales expansion, leverage and, only when measured, distribution discipline in separate columns.
2. Treat negative equity and negative debt-to-equity as noncomparable for a low leverage claim. Reconcile the debt definition and check dilution before giving buybacks credit.
3. Where a sufficiently broad comparable sample is provided, show median and percentile within industry for each observed dimension. Reverse risk measures. Show the count, period and missing coverage per metric. Avoid a blended score if dimensions are missing.
4. Identify contradictions such as rising sales with deteriorating margins. The screen is a practical proxy. Do not label it the published long-short QMJ portfolio.

## Check the result

A debt/equity figure of −3 can pass a numerical ceiling while equity is impaired. Flag the sign and investigate before treating it as evidence of safety.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

Method reference — [AQR · Quality Minus Junk](https://www.aqr.com/Insights/Datasets/Quality-Minus-Junk-Factors-Daily). Use the analytical principle. Any example cutoffs belong to this workflow, with no claim of replication or endorsement.

## Routing examples

Use for “Look for profitable US firms with operating margin above 12%, revenue growth of at least 5% and a debt-to-equity ratio at most 0.7.”

Outside this workflow — “Compute the historical return of the published QMJ portfolio.”
