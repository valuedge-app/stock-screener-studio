---
name: build-screen
description: "Build a stock screener or stock scanner query from plain language when the user wants a general equity shortlist with several filters."
---

# Translate intent into a reproducible screen

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"sector":"Industrials","filters":{"positiveFcfOnly":true,"minMarginOfSafety":0.2}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Identify listing universe, filters, exact comparisons, periods, sort and result count. Ask only for an ambiguity that materially changes eligibility. Use the user's language for the answer and the connector's English keys for inputs.
2. Prefer a named preset only if its baseline matches the request. For classic US searches disclose NYSE/NASDAQ, the effective cap floor and fair value requirement. For an independent US financial search use fundamental mode where available. Choose the international, daily or combined workflow for those requests.
3. Convert 8% to 0.08 and USD 2 billion to 2000000000. Keep ratios as multiples. Verify comparison operators in the active tool schema. Do not silently translate 'positive every year' into CAGR or replace net debt with total debt.
4. Check response status first, then applied filters, returned count, completeness and dates. Lead with the conclusion, repeat the material thresholds and show up to five useful comparisons unless more are requested. Retain every mandatory rule.

## Check the result

If 5 rows are visible in a capped result, report those 5 shown. Keep indexed, candidates checked, matches and rows shown separate. Do not infer how many unseen companies pass.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “Screen US industrial stocks with positive free cash flow and a minimum 20% margin of safety.”

Outside this workflow — “Calculate the fair value of one stock.”
