---
name: near-matches
description: "Find stocks missing exactly one requested condition and show the smallest measured change on the correct side of a cutoff."
---

# Find one-rule misses without moving hard constraints

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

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
