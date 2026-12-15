---
name: near-matches
description: "Find stocks missing exactly one requested condition and show the smallest measured change on the correct side of a cutoff."
---

# Find one-rule misses without moving hard constraints

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Establish mandatory and relaxable predicates. Exact-match rows cannot reveal rejected firms. Use an authorized broader set that preserves hard constraints or request one controlled broader scan. Never infer hidden tickers.
2. Apply all tests to each visible row. Require every hard condition to pass, exactly one soft failure and no unknowns. For strict comparisons mark equality as a failure even at a gap of zero.
3. Report actual, operator, threshold and gap in the native unit. Compare gaps within the same metric. Do not rank a percentage-point gap against a multiple without a user-defined scale.
4. Label coverage, identify whether rows came from a partial page, and keep original matches separate. Do not save relaxed conditions as the original screen.

## Check the result

At PEG 1.00 with a strict <1 rule the row narrowly misses. A second missing leverage observation prevents a claim that exactly one condition failed.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “Show stocks missing exactly one condition. Never relax positive cash flow.”

Outside this workflow — “Broaden the universe to every exchange automatically.”
