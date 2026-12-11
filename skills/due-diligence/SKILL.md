---
name: due-diligence
description: 'Writes a structured due diligence report on one Romanian company from the Registru Companii connector: identity, status and red flags, multi-year financial trend, history of changes, litigation and insolvency, public contracts. Use when the user wants "a full report", "due diligence", "raport despre firma", or a deep profile before an acquisition, investment, credit decision or large contract. For a quick yes/no on a supplier, supplier-check fits better.'
---

# Due diligence report on a Romanian company

All tools named below are tools of the Registru Companii connector (MCP server
`registrucompanii`). If the connector is not connected, ask the user to connect
it and sign in first.

Write a sourced report on one company using only the Registru Companii
connector's results. The company is the one the user named; if none was given,
ask which company.

## Rules that apply throughout

- **Confirm the company first.** With a name, call `resolve_company` (free). If
  it returns `candidates`, list them (name, CUI, city, county, status) and ask
  which one. No paid tool before the company is settled.
- **Say the cost up front.** This report uses several company tools. Call
  `account_status` (free), tell the user which tools you will call, what that
  uses (credits, or the company from the website plan's daily allowance) and
  what is left, and wait for a yes before the first paid call.
- **Ask before going wide.** Never run company tools for more than 10
  companies (for example every shareholder company or every peer) without
  telling the user the count and cost and getting a yes.
- **End with the cost**, summed from each result's `cost` field.

## Steps

1. Settle the company.
   If `due_diligence_report` is available, call it once (it covers steps 2 to 5
   and 7, including the derived signals) and skip to step 6.
2. `check_company` (or `get_company` if it is not on the plan).
3. `get_financials` for every year on file.
4. `get_company_timeline` (raise `limit` if the company has a long history).
5. `get_procurement` for public contracts.
6. Only if the user asks and the plan includes them: `get_company_people`
   (shareholders and administrators). This is personal data: ask what it is
   for and use it only for that purpose.
7. Optional, if useful: `compare_to_peers` for where the company stands in its
   CAEN code and county.

## Report

In the user's language, with these sections:

1. **Summary**: three to five sentences with the overall assessment.
2. **Identity**: name, CUI, trade register number, legal form, seat, CAEN
   activity, founding year.
3. **Status and red flags**: each with its date.
4. **Financial trend**: a table of the last 3 to 5 years (turnover, net
   result, employees, debt) with growth and margins as returned.
5. **History of changes**: the significant registry events, dated.
6. **Litigation and insolvency**: court cases with the company's role,
   insolvency notices.
7. **Public contracts**: totals per year and the main buyers.
8. **Signals**: each derived signal with its reason and date, as returned
   (they are rules, not a score).
9. **Not covered**: what the data does not show.
10. Link: the company's `portal_url`.
11. **Cost** line.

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

For this report, when the data is there:

1. Turnover and net result per year (bars or lines), losses below zero.
2. Net margin per year as a line.
3. Total debt against equity per year.
4. Public contract value per year, with the number of awards.
5. Ownership, only if the user asked for people and `get_company_people` was
   called: shareholders and their percentages, as returned.

Put each chart in its section of the report. Skip a chart with fewer than two
years of data; say what is missing instead.

Cite dates. Do not add facts that are not in the results. An empty section
means nothing is on file, not that there is no risk. Tax arrears: "not on the
published tax arrears list at <date>", never "no debt".
