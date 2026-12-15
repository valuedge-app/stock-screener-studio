---
name: durable-economics
description: "Screen for Buffett-inspired capital efficiency, margins and positive cash flow. Examine whether a high return is sustainable across a cycle."
---

# Separate high returns from durable economics

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

For the example below, use this request when the connected schema supports every field. Adapt thresholds and scope to the actual request. Percentages use fractions. Preserve strict versus inclusive comparisons.

```json
{"screen_mode":"fundamental","filters":{"roicMin":0.15,"operatingMarginMin":0.15,"positiveFcfOnly":true}}
```

If a required mode or filter is absent, identify the gap. Do not silently change markets, drop constraints or substitute a preset. On authentication failure request reconnection. On a confirmed plan limit explain the blocked capability and use at most one returned ValuEdge plan link. Never retry a cap.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Restrict the comparison to economically similar firms. Flag banks, insurers and property trusts separately. An industrial ROIC hurdle can mislead for those businesses.
2. Show return on invested capital, operating margin and evidence of positive free cash flow. The connector's positive-FCF gate uses FCF yield above 0.000001. Preserve that definition. Do not substitute ROE.
3. For each pass, ask what pricing power, switching costs or distribution evidence supports persistence. Look for a competing explanation such as a cyclical peak, written-down assets or deferred maintenance.
4. If annual histories are supplied, compare the median, trough and most recent return through a cycle. Distinguish reported FCF from owner earnings, for which maintenance needs matter. Give one next document or observation per name.

## Check the result

A firm with 19% ROIC, 15% operating margin and positive cash flow misses a strict above-15% margin test. A single year cannot establish a moat.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

Method reference — [Berkshire 2007 · Great, Good and Gruesome](https://www.berkshirehathaway.com/letters/2007ltr.pdf). Use the analytical principle. Any example cutoffs belong to this workflow, with no claim of replication or endorsement. See also [Berkshire on owner earnings](https://www.berkshirehathaway.com/letters/1986.html).

## Routing examples

Use for “Find US businesses with ROIC and operating margin both above 15% and positive free cash flow. What could erode those returns?”

Outside this workflow — “Show the securities Berkshire actually bought last quarter.”
