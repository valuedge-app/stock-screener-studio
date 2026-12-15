# Design the comparison as a native Claude artifact

Use Claude’s own interactive artifact surface when the user asks for a visual comparison and that surface is available. Keep the result self-contained and private. Use only the visible research rows and the user's own supplied facts. Never fetch code or assets, request credentials, connect the board to the network or create a public share. Use a text table if artifacts are unavailable.

## Structure

- Header — ValuEdge and Stock Screener Studio, market, observation date, scope and an explicit partial-coverage label when applicable. Follow with a single sentence giving pass, miss and unresolved counts. Mention the names when there are one or two passes.
- Present Compare, Changes and Snapshots views. Use a light neutral canvas, an off-white surface, dark green ink, subtle dividing lines, tabular figures and generous spacing. Honor the host theme. Use the user's language and reading direction. Keep numbers isolated in right-to-left text.
- Compare — three toggle buttons labeled Price, Quality and Growth with at least one active. Add a filter for verified passes, unresolved data and one-rule misses. Show the symbol with venue and currency, visible discount, ROIC and PEG. The state next to each value covers the entire test. Pair each state with a word or symbol. Use green for pass, amber for miss and a neutral mark for missing.
- Put details alongside the table at wide widths and below it on narrow screens. Selecting any row reveals a price bar with the threshold tick, underlying observations, failed conditions, exact operators and date evidence. Make controls keyboard accessible and give them visible focus. Never imply that a symbol is a buy instruction.
- Add a fair value cut from 0 to 30% and a minimum discount from 5 to 40% in one-point increments with an explicit reset. If the user's parameters lie beyond these ranges, adapt the range or use a table. Apply the change in memory and preserve the original data. Report the first cutoff that flips the selected row.
- Calculate the threshold as original value times (1 − cut) times (1 − discount). Compare prices before rounding. Recompute each enabled test and the counts on every edit. One-rule misses require exactly one failed individual predicate and no missing facts across the active tests. Never fill in hidden or estimated observations.
- Changes — show only an on-demand comparison of like-for-like dated inputs. If no baseline exists say what is needed. Compare using the same conditions on both dates. For an entry holding other tests fixed, test the new price against the old estimate and the old price against the new estimate. A falling price alone, estimate alone, mixed change, other rule change and missing data are distinct outcomes. No exit can be inferred from a missing row.
- Snapshots — only when requested, give a copyable, minimal JSON snapshot with source dates for a later review. Do not store account or plan data, private URLs, prompts or tool cursors. Avoid persistent browser storage and automatic exports. A snapshot never enables an alert.

## Observation format

Use a JSON object matching this fictional example for portable snapshots. Never substitute example rows for an actual request.

```json
{"scope":"NYSE,NASDAQ | Industrials | FCF > 0 | same input rules","asOf":"2026-06-05","complete":false,"rows":[{"symbol":"EX01","venue":"NYSE","ccy":"USD","price":80,"value":100,"pd":"2026-06-04","vd":"2026-06-03","fd":"2026-05-29","roic":0.18,"margin":0.17,"fcfy":0.05,"growth":0.12,"peg":1.1}]}
```

Use a stable scope string with market, mode, exact filters, sort and version. Use ISO dates, numeric fractions and null for missing values. Use only returned fields for the same security and units. Copy symbol and verified venue, priceCurrency, price and fairValue. For stale, unverified or mismatched value units pass null for value. Map priceAsOf to pd, fairValueUpdatedAt to vd and fundamentalsUpdatedAt to fd. A technical close date, a retrieval date and marketDataUpdatedAt do not establish pd. Show undated prices as unresolved. Mark unsupported comparisons, restructurings and unsuitable sectors by supplying null for affected metrics. Use fundamentals.roic, operatingMargin, freeCashFlowYield, epsGrowthYoy and pegRatio. The latter is a ratio. Do not mix annual growth with trailing or projected growth.

Use complete=true only for a verified complete result in that exact scope. For specific cutoffs set target (5–40) and cut (0–30) in whole percentage points and active to a nonempty subset of ["Price","Quality","Growth"]. Other thresholds are fixed. Sales, PEG and growth are distinct. Additional criteria need a tailored table. State source coverage and all exclusions in the chat. No second tool call is needed when a slider moves.

If interactive output is unavailable, return the conclusion, date and scope, one row per company, the observed metric and boundary, and the number unresolved. Mark changed assumptions separately from reported values. Give only a user-requested export.
