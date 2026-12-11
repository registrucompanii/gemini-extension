---
name: market-overview
description: 'Sizes up a Romanian sector (CAEN code), a county, or a sector within a county from the Registru Companii connector: number of companies, total turnover, profit and employees, the largest players, new registrations and insolvencies. Use for market sizing or regional analysis, questions like "how big is construction in Timis", "who are the top IT companies in Cluj", "cat de mare e piata X in judetul Y".'
---

# Sector or county market overview

All tools named below are tools of the Registru Companii connector (MCP server
`registrucompanii`). If the connector is not connected, ask the user to connect
it and sign in first.

Describe a sector, a county or a sector within a county with figures from the
Registru Companii connector, for what the user asked. Ask for the sector or county
if neither is given.

## Rules that apply throughout

- **Most of this is free.** `lookup_values`, `sector_stats`,
  `list_new_companies` (on plans with the feed), `list_insolvencies`,
  `list_tax_arrears` and `account_status` cost nothing. `rank_companies` counts
  as one company on a website plan and is free on a data plan; it needs a plan
  with advanced search.
- **Ask before going wide.** Do not call a per-company tool (`get_company`,
  `get_financials`, `compare_to_peers`, ...) for more than 10 companies without
  telling the user the count and the credits or companies it uses, what is left
  (`account_status`), and waiting for a yes.
- If the user asks about one specific company and `resolve_company` returns
  `candidates`, ask which one before any paid call.
- **End with the cost**, from each result's `cost` field.

## Steps

1. `lookup_values` for the CAEN code (labels are in Romanian) and the county
   slug.
2. `sector_stats` for the CAEN code and/or county: companies with filed
   figures, total turnover, net profit, employees for the year, and new
   registrations in the last 30 days.
3. `rank_companies` by `turnover` (and `net_profit` or `employees` if useful),
   10 by default, for the largest players. If the plan does not include it,
   say so and continue.
4. Optional context: `list_new_companies` with `count_only: true` for a
   registration trend, `list_insolvencies` and `list_tax_arrears` for the
   county (these show a short preview on some plans; say so when that is what
   came back).

## Answer

In the user's language:

1. **Summary** of the market in three or four sentences.
2. **Size**: companies, turnover, net profit, employees, with the financial
   year the figures are for.
3. **Largest players**: a table with position, name, CUI and the figures.
   Concentration (top 10 share of turnover) only if both numbers came back.
4. **Movement**: new registrations, insolvencies, tax arrears, as returned.
5. Caveat: figures cover only companies that filed statements for that
   year.
6. The cost line.

## Charts

Charts are drawn by your app (a chart or diagram in the answer, an artifact
or a canvas). If your app cannot draw, use tables and the result's `overview`
block instead. Either way:

- Draw only numbers that came back from the tools, with the year and the unit
  (lei) on every chart. Never estimate a missing value; show the gap.
- Space years by date, so a missing year reads as a gap, not as one year's
  change.
- Keep each chart small and titled with what it shows; one idea per chart.
- If the app also shows the Registru Companii company card, do not repeat it
  as a chart; add what the card does not show.

For a market overview, when the data is there:

1. The largest players as a bar chart of the ranked figure (turnover by
   default), with the financial year in the title.
2. Top 10 share of the sector's turnover, only if both totals came back.
3. New registrations or insolvencies over time, only if the results give
   counts per period.

Do not add figures that are not in the results.
