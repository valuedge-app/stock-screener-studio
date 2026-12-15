---
name: global-coverage
description: "Screen stocks by exchange outside the US or across supported global markets. Handle market cap currencies, listing units and limited coverage."
---

# Preserve the market and quote basis

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"market":"LSE","market_cap_currency":"GBP","filters":{"marketCapMin":2000000000}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Use the live market enumeration. Examples include LSE for London, TSX for Toronto, XETRA for Germany and GLOBAL for covered exchanges. Ask about ambiguous countries with multiple venues. Separate the listing exchange from business domicile.
2. For supported international requests specify USD, GBP or EUR capitalization units when requested. Use whole currency amounts. Keep pence and pounds distinct. Use provider-confirmed FX evidence and dates only.
3. Compare the actual market, FX basis and coverage with the request. Report missing prices or conversion evidence separately from a failed bound. Split listings by exchange and currency. Do not silently collapse depositary receipts or alternate share classes.
4. Label local closing dates and stale markets. Surface any unsupported venue or access limit instead of returning a substitute market.

## Check the result

A £2bn inclusive LSE floor uses 2000000000 in GBP even if the share trades in pence. A USD-only bound does not establish the GBP test.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “Screen London listings above a £2bn market-cap floor, including the boundary. Show FX dates.”

Outside this workflow — “Compare exchange rates for a trip.”
