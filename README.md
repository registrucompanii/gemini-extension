# Registru Companii extension for Gemini CLI

Research Romanian companies from official public registers inside Gemini CLI:
check a supplier, write a due diligence report, build a prospect list of newly
registered companies, or size up a sector or county. The extension connects the
hosted Registru Companii MCP server and adds four ready-made research skills.

You need a Registru Companii account (https://registrucompanii.ro). What each
question costs depends on your plan; see https://registrucompanii.ro/pricing.

## What it contains

| Part | What it does |
|---|---|
| MCP server `registrucompanii` | The hosted MCP server at `https://api.registrucompanii.ro/public/mcp`. Read-only: it never changes anything. You sign in with your Registru Companii account through OAuth; no key is stored in the extension. |
| Context file `GEMINI.md` | Short rules for Gemini: confirm the company before paid tools, ask before going wide, report the cost. |
| Skill `supplier-check` | A verdict on whether a company is safe to work with: status, VAT, insolvency, court cases, recent changes, each with its date. |
| Skill `due-diligence` | A structured report: identity, red flags, financial trend, history, litigation, public contracts. |
| Skill `new-company-prospects` | Companies newly registered in a county and activity (CAEN code), as a prospect table. |
| Skill `market-overview` | Size of a sector or county: companies, turnover, profit, employees, largest players, new registrations, insolvencies. |

Every skill follows the server's spending rules: it asks you which company you
mean when a name matches several, asks before running company tools for more
than 10 companies, and ends with what the answer cost.

## Install

```bash
gemini extensions install https://github.com/registrucompanii/gemini-extension
```

Start Gemini CLI and type `/mcp auth registrucompanii` to sign in with your
Registru Companii account in the browser. Then ask, for example: "Can I work
with the company with CUI 13548146?"

Update with `gemini extensions update registru-companii`.

## What the extension runs, sends and stores

- It runs no local code and has no hooks, commands or scripts.
- The skills and `GEMINI.md` are instructions for Gemini. The only service they
  call is the Registru Companii MCP server, and only with what your question
  needs: company names, CUIs, counties, CAEN codes, dates.
- Sign-in is OAuth with your Registru Companii account. Gemini CLI keeps the
  access token in its own token store, never in these files.
- The extension stores nothing. Registru Companii's handling of your account
  data is described at https://registrucompanii.ro/legal/privacy.

## Data about people: sources, legal basis, opt-out

Some answers include personal data that appears in a business context: the
names of a company's shareholders and administrators, and the business contact
channels (phone, email, website) on file for an active company.

- **Sources:** the Trade Register (ONRC open data on data.gov.ro), ANAF (the
  phone a company declared at fiscal registration), the company's own website,
  and public business listings such as Google Places.
- **Legal basis:** legitimate interest, Article 6(1)(f) GDPR (checking
  suppliers and customers, due diligence, business prospecting), under a
  legitimate interest assessment with data minimisation. Contact details are
  shown only for active companies.
- **Opt out:** anyone listed can object or ask for removal at
  https://registrucompanii.ro/support/data-rights or by email to
  contact@registrucompanii.ro. Approved removals apply to the website and to
  this server alike.
- **Details:** https://registrucompanii.ro/legal/privacy

## Support

support@registrucompanii.ro · Documentation: https://registrucompanii.ro/ai/documentatie
