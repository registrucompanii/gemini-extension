---
name: new-company-prospects
description: 'Builds a prospect list of newly registered Romanian companies in a county and activity (CAEN code) from the Registru Companii connector. Use when the user wants leads or prospects among new businesses, asks "which companies were registered this week in Cluj", "firme noi in judetul X", or wants to reach new companies in a sector.'
---

# Prospects among newly registered companies

All tools named below are tools of the Registru Companii connector (MCP server
`registrucompanii`). If the connector is not connected, ask the user to connect
it and sign in first.

Find companies registered recently in a county and activity and present them
as a prospect list, for what the user asked. Ask for the county if it is missing;
default to the last 7 days (at most 31 per call).

## Rules that apply throughout

- **Listing is free; company tools are not.** `list_new_companies`,
  `lookup_values` and `account_status` cost nothing (the new-companies list
  needs a plan with the feed). Any per-company tool (`get_company`,
  `check_company`, `get_company_contacts`, `get_company_people`, ...) uses
  credits or the website plan's daily companies.
- **Ask before going wide.** Before calling a company tool for more than 10
  companies (for example contacts for every company in the list), tell the user
  how many companies and credits it will use and what is left
  (`account_status`), and wait for a yes.
- **Contacts and people are personal data.** Before fetching them, ask what the
  user needs them for, and use them only for that. They are available only on
  plans that show them on the website.
- If the user names one company and `resolve_company` returns `candidates`,
  ask which one before any paid call.
- **End with the cost**, from each result's `cost` field (zero if only free
  tools ran).

## Steps

1. `lookup_values` with `kind: county` for the county slug, and with
   `kind: caen` for the activity's CAEN code (labels are in Romanian; pick the
   prefix that fits, e.g. `41` for building construction, `62` for software).
   If several CAEN codes fit, say which one you used.
2. `list_new_companies` with `from`/`to`, `county` and `caen`, first with
   `count_only: true` to see how many there are.
3. Fetch the list (up to 100 per page, follow `next_offset` if the user wants
   more).
4. If the user wants contacts: ask what they need them for. Where
   `list_new_companies` offers `include_contacts`, use it (up to 10 companies a
   call, each counted like a contact lookup); otherwise `get_company_contacts`
   per company. Over 10 companies, apply the "ask before going wide" rule first.
5. Only if the user asks for more on these companies, apply the same rule,
   then call the company tools.

## Answer

A table: name, CUI, city, registration date, legal form, CAEN activity. Then
the count, the window and filters used, and a note that sole traders are never
included and the list carries no contacts. End with the cost line.

Keep this answer a table: no charts. A count per county or per CAEN code as a
small bar chart only if the user asks for one, drawn from the counts returned.
