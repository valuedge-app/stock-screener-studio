---
name: combined-screen
description: "Build a hybrid US stock screen that requires both fundamental conditions and completed-session technical signals for each listing."
---

# Require both sets of conditions on the same row

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"hybrid","filters":{"roicMin":0.15,"minMarginOfSafety":0.2,"positiveFcfOnly":true},"technical_filters":{"priceSma200State":"above"}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Split the request into financial and daily technical predicates. Verify that both sets are supported in hybrid mode. Keep the requested US session and identify all date bases.
2. Use one hybrid request. Never intersect two truncated result pages as a substitute. Never carry the legacy market cap floor into an independent search unless applied.
3. Verify financial metrics and technical state against the same listing. Distinguish the close used for a technical test from the fair value price. Show their dates separately and flag material time skew.
4. Return a two-part reason per row. Preserve a missing date, incomplete set, entitlement gate or unavailable mode as its own outcome.

## Check the result

A 20% discount can meet the inclusive floor while ROIC of 15% misses a strict above-15% test. A missing SMA is not a confirmed downward signal.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “US stocks with ROIC over 15%, at least 20% below fair value, positive FCF and above the 200-day SMA.”

Outside this workflow — “Show only the latest RSI of one symbol.”
