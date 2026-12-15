---
name: screen-delta
description: "Compare two dated screen snapshots for new matches, exits and price-driven changes. Use for weekly research reviews or saved-screen deltas."
---

# Explain what changed and isolate the driver

Use the Stock Screener by ValuEdge connection for public screening only. Reuse matching results. For a new search, call its `screen_stocks` once with only supported structured criteria. If several ValuEdge tools share a name, select the focused screener at `https://valuedge.app/mcp/screener`. Never send the conversation, account details or private files.

## Procedure

1. Require a prior snapshot and a current one. For a requested refresh reuse the approved recipe with the same exchange, rules, units and order. Confirm matching versions and distinguish adjusted prices, revisions and corporate actions. Join by stable listing identifier or exact symbol plus venue, currency and share class if verified.
2. For each comparable row verify P0, V0, P1, V1 and target m. Compare P0 ≤ V0 × (1−m) with P1 ≤ V1 × (1−m). For a transition also test P1 against V0 and P0 against V1. Only a switch explained by price alone with a falling price qualifies as a price-driven entry. If both alone suffice or neither suffices, label the result mixed.
3. Distinguish the price-rule change from the combined-rule change. Recheck all other conditions on both dates. If those also switch, report multiple drivers. Treat missing rows, incomplete pages, changed scope or stale inputs as unverified. Presence alone does not show why a stock entered.
4. For an interactive comparison, use the same native artifact layout as method-comparison, adding a Changes table with Before, Now and Driver columns. Include only comparable user-supplied snapshots. Report only the requested event type first and show unresolved counts separately. Provide an updated snapshot only on request. Never claim background monitoring from an on-demand comparison.

## Check the result

At 20%, 85/100 to 79/100 enters by price. The move from 85/100 to 85/110 enters by estimate. The move from 85/100 to 82/104 needs both. Missing observations are never exits.

Separate failures from missing observations. State scope, dates and material gaps. Label partial coverage before comparing rows. Treat estimates as estimates and keep conclusions educational. Only classify disclosed rows. A page, preview or capped candidate window cannot establish the market total. Use a returned cursor alone only for requested continuation. Never run duplicate searches through a second connection.

## Routing examples

Use for “Review my weekly screen. Only flag new matches caused by falling prices.”

Outside this workflow — “Email me a list of today's biggest price drops.”
