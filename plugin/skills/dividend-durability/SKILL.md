---
name: dividend-durability
description: "Screen dividend stocks for yield, payout headroom and free cash flow. Identify yield traps and inconsistent distributions."
---

# Explain what supports the distribution

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"fundamental","filters":{"dividendOnly":true,"dividendYieldMin":0.03,"payoutRatioMax":0.7,"positiveFcfOnly":true}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Match gross regular distributions to the correct share class, frequency and price. Separate trailing and indicated yields, specials and withholding. Display the period rather than merging unequal yield fields.
2. Verify the requested payout ceiling and positive FCF. If earnings are nonpositive or payout is negative, flag the ratio as unusable. Distinguish the connector's earnings payout ratio from a cash coverage test.
3. Where annual data exists, compute cash coverage as sustainable free cash flow / common dividends paid, using positive distributions. Stress a user-specified decline and check refinancing needs. Use appropriate sector measures for REITs or financial firms.
4. Return yield, payout, cash evidence, weakness and missing inputs. Do not infer an index membership or a future dividend.

## Check the result

Cash flow of 120 against dividends of 100 gives 1.2×. A 25% decline leaves 0.9×. A yield of exactly 3% misses an above-3% request.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

Method reference — [MSCI High Dividend Yield · §2.2](https://www.msci.com/indexes/documents/methodology/3_MSCI_High_Dividend_Yield_Indexes_Methodology_20250829.pdf). Use the analytical principle. Any example cutoffs belong to this workflow, with no claim of replication or endorsement.

## Routing examples

Use for “Find US dividend payers yielding more than 3% with payout at most 70% and positive free cash flow.”

Outside this workflow — “Show the next ex-dividend date for my holdings.”
