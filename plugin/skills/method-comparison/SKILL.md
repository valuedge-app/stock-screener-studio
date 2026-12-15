---
name: method-comparison
description: "Compare Graham, Buffett and Lynch inspired tests across the same stocks. Open the interactive comparison board for a shortlist and show the exact disagreements."
---

# Compare methods on one universe

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Reuse one disclosed universe. If asked to discover candidates first, use one supported screen for the user's mandatory scope. Avoid preselecting on all three tests when the purpose is to see disagreement. Disclose any selection bias. If scope is missing, offer a named example universe for approval.
2. Evaluate the example tests below or preserve the user's own thresholds. They are illustrative ValuEdge rules. Never present them as exact investor rules, recommendations or affiliations.
   - Price — at least 20% below positive same-unit fair value, using 1 − price / value.
   - Quality — ROIC > 15%, operating margin > 15%, FCF yield > 0.000001. Flag unsuitable sectors.
   - Growth — annual EPS growth ≥ 10%, positive PEG < 1. Label its denominator as unknown when necessary.
3. A failed observed condition rules out a conjunction. With no failures, any missing input leaves it unresolved. Count verified matches and unknowns separately. For each disagreement show the value, cutoff and next piece of evidence.
4. For visual requests, use Claude’s native artifact capability where available, following [Board instructions](references/board.md). For plain text show the same columns, dates and caveats. If the tests differ from the board's supported rules, use a tailored table instead. Do not create a second search to fill an absent field.

## Check the result

At 80 versus 100, ROIC of 16%, operating margin of 17%, FCF yield of 4%, annual EPS growth of 12% and PEG of 1.2, only growth fails. If PEG is absent, growth is unresolved.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “Apply the price, quality and growth tests to the same six companies. Where do they disagree?”

Outside this workflow — “Which stocks in the market outside this page also pass?”
