---
name: empty-diagnosis
description: "Diagnose an empty stock screen or identify the binding filter while keeping mandatory conditions and market scope fixed."
---

# Separate an empty result from an incomplete search

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

## Evidence gate before answering

Read the actual field names. Build the first line from the following rules, even for a short answer.

- Count the visible rows. If resultSetComplete is false, missing, contradicted by a preview, or there is another page, lead with “N shown · total matches unconfirmed”. In a partial result, total and matchingResultsCount can both equal the visible page. Neither establishes a market total. Never report rawTotal, fundamentalsDiagnostics.finalRows, an index size, a limit or an intermediate funnel step as matches. Report a candidate count only from coverage.candidateRows and label it candidates. Do not claim a top ranking outside the verified set.
- A market price date requires priceAsOf or an explicit date for that exact quote. If absent say “Price date unavailable”. marketDataUpdatedAt, retrieval time and technical session dates must never stand in for it. Label fairValueUpdatedAt as an estimate update and fundamentalsUpdatedAt as a data update. Show varying dates by row or as a range.
- Check each requested condition against the row and its units. Label anything that cannot be confirmed. Exclude undated quotes from date-dependent transitions. No extra call is required to explain missing fields.

Boundary example — three visible rows, incomplete results, 49 candidates and 22 intermediate financial rows means “3 shown · total matches unconfirmed · 49 candidates”. Never claim 22 matches. A feed refreshed on Monday does not establish a Monday quote.

## Procedure

1. Read status, coverage and applied filters first. Separate authentication, unsupported field, plan cap, stale source, empty page and verified zero. Never relax a rule in response to an access error.
2. Inspect contradictions and units before new queries. Identify hidden preset floors, impossible ranges and missing source coverage. If the server supplies exclusion counts, distinguish sequential exclusions from independent leave-one-out results.
3. With a broader authorized dataset, refilter locally once per removable predicate while fixing all required rules. Compare counts at the same date. Without that data, propose the most informative one-rule removal. Only make a changed, potentially metered search if requested. Preserve every other constraint.
4. A visible counterexample is evidence for that relaxation. A capped page without a match is inconclusive. Return the smallest measured change, its cost in quality and any unresolved interaction.

## Check the result

If zero becomes four when the growth floor is removed and debt stays fixed, growth is binding in that comparison. No evidence establishes that it is the only possible cause.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “My scan returned zero. Keep the debt cap fixed. Which other rule is binding?”

Outside this workflow — “I reached my account limit. Try every combination anyway.”
