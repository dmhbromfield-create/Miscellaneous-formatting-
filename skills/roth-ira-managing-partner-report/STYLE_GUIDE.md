# Style Guide — Roth IRA Managing Partner Report

## Voice and tone

- **Professional, terse, decisive.** This is an internal management document, not marketing copy.
- **No hedging.** Avoid "perhaps", "might", "could consider". Use direct verbs.
- **No editorializing on macro news.** The framework is rules-based; market commentary is out of scope.
- **First-person plural is forbidden.** ("We should..."). Address the portfolio owner directly or use imperatives.

## Terminology glossary

| Term                | Meaning                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------ |
| **Trim trigger**    | A pre-defined price above current avg cost. When hit, sell 20–33% of non-core shares.            |
| **Re-entry level**  | A pre-defined price below the trimmed price at which to redeploy SGOV-parked proceeds.           |
| **SGOV earmark**    | Cash reserved in SGOV specifically to redeploy if a re-entry level fires.                        |
| **Core position**   | The minimum share count that is never trimmed, regardless of price.                              |
| **DCA**             | Dollar-cost averaging — biweekly $110 deployment split across the 5 active tickers.              |
| **Underwater**      | Position trading below avg cost.                                                                 |
| **Trimmed**         | At least one trim has executed; tracking next trim level.                                        |
| **Cash park**       | SGOV holdings used as a yield-bearing cash equivalent.                                           |
| **Rules-based**     | Action only when a pre-defined trigger fires. No market timing, no discretion, no speculation.   |

## Status label vocabulary

Position status (column in Section 2):
- `HOLD` — meets all rules, no action.
- `WATCH` — within 15% of a trim trigger, monitor closely.
- `UNDERWATER` — trading below avg cost; DCA continues.
- `TRIMMED` — at least one trim executed; tracking next level.

Risk alert levels (column in Section 6):
- `WARNING` — within 10% of a trim trigger, or any rule violation imminent.
- `WATCH` — within 15%, or underwater, or material day move.
- `OK` — confirmation that earmarks/cash/re-entry levels are intact.

Action priorities (column in Section 8):
- `HIGH` — must be done this week (alert hygiene, verifications).
- `MED` — should be done this week.
- `LOW` — completed or housekeeping.

## Formatting conventions

### Currency
- Always two decimals: `$9,162.66`, `$110.00`, `$0.07`.
- Commas for thousands: `$9,162.66`, not `$9162.66`.
- Negative values: `-$11.27`, never `($11.27)`.

### Percentages
- One decimal place: `+6.8%`, `-11.8%`, `+137.8%`.
- Always include explicit sign for changes: `+0.35%`, `-2.69%`.
- "Gap" percentages always carry direction: `+7.6% away` (above), `-18.0% below` (below).

### Dates
- Long form in body: `May 26, 2026`.
- Short form in tables: `Jun 5, 2026` (3-letter month, no leading zero on day).
- Never use `5/26/26` or ISO `2026-05-26` in the report body. ISO is fine for filenames.

### Tables
- Markdown pipe syntax with a separator row.
- Right-pad columns for readability in source; rendered output is unaffected.
- Numbers right-align is not enforced in pipe tables — keep them readable in source.

### Emphasis
- **Bold** the single most important value or directive per section. Don't over-bold.
- Use blockquotes (`>`) for: the trim rule (Section 3), advisories (Section 5), and the headline directive (Section 9).
- Italics only in the footer.

### Punctuation
- Em-dash (`—`) for interruption or emphasis: `Hold all positions — rules are working.`
- Middle dot (`·`) for metadata separation: `David Bromfield · Roth IRA · Tax-Free Compounding Framework`.
- Avoid hyphens for ranges; use en-dash (`–`): `20–33%`.

## Number validation rules

Before publishing, verify:

1. `Stocks & Options + SGOV + IRA Cash == Total Portfolio Value` (within $0.01 rounding).
2. `Sum of SGOV earmarks == sum of per-position re-entry reserves`.
3. `Sum of per-position DCA allocations == DCA total amount` ($110 unless explicitly changed).
4. `Gain % == (Price - Avg Cost) / Avg Cost * 100`, rounded to 1 decimal.
5. `Gap to Trim == (Trigger - Price) / Price * 100`, rounded to 1 decimal.

If any check fails, **do not publish.** Flag the discrepancy in *Open Action Items* and ask the portfolio owner to reconcile.

## Edge cases

- **Market holiday on report day** — note in header: `Status: overdue N days — <holiday name> <date>`. Use last-close prices and label them.
- **Mid-week trim executed** — record it in Section 8 as a HIGH item: `DELETE <TICKER> $<old-trim-price> MarketWatch alert — Trim executed`.
- **New position added** — add a new row to Section 2 and a new column logic to Section 5 (DCA allocation). Update total DCA amount only if the portfolio owner authorized a contribution change.
- **Position fully exited** — keep it in Section 2 with `Shares: 0` and `Status: EXITED` for one report cycle, then drop it.
- **Missing data** — write `TBD` in the cell and add a HIGH action item: `VERIFY <field> from <source>`.

## What NOT to include

- Market commentary, macro analysis, news headlines.
- Predictions or price targets beyond the rules-based trim/re-entry levels.
- Comparisons to indexes (S&P, Nasdaq) unless explicitly requested.
- Tax planning advice (out of scope for Managing Partner role).
- Recommendations to add or remove tickers (portfolio owner decision only).
