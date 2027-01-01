# SigmaClose MCP server: QuickBooks Online, every company at once

A remote MCP server that gives Claude, ChatGPT, Claude Code, Codex and other assistants **consolidated statements across all your QuickBooks Online companies, with intercompany amounts taken out**: profit and loss, balance sheet and cash flow, with a column per company, an Eliminations column and the combined total. Single-company QuickBooks connectors read one company per sign-in; this one hands the assistant numbers that are already combined.

- Server: `https://sigmaclose.com/mcp` (streamable HTTP, OAuth sign-in)
- Docs, every tool with a worked example: https://sigmaclose.com/developers
- For assistants: https://sigmaclose.com/llms.txt
- Guide: https://sigmaclose.com/guides/quickbooks-mcp-multiple-companies

It never changes your books. Official reports: an agent can hand over the same files the website makes, with get_report_file: profit and loss, balance sheet or cash flow as PDF, Excel or CSV, and the report pack as a PDF. It returns a download link that works for 10 minutes, for that one file, with no sign-in, so the person can click it in the chat.

This repository holds no code. The server is hosted at sigmaclose.com; this page is here so it can be found.

## Connect

**Claude Code**

```
claude mcp add --scope user --transport http sigmaclose https://sigmaclose.com/mcp
```

Run it in your terminal. It opens SigmaClose in your browser to sign in and approve.

**Codex**

```
codex mcp add sigmaclose --url https://sigmaclose.com/mcp
```

Then run codex mcp login sigmaclose to sign in and approve.

**Claude, ChatGPT and others**

```
https://sigmaclose.com/mcp
```

In Claude, find SigmaClose in the connector directory (Settings, then Connectors, then Browse connectors). In ChatGPT, find it under Plugins and click Connect. In other agents, add this address as a custom connector. Each one sends you to SigmaClose to sign in and approve. [Open SigmaClose in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6afb4aba85f4819191cb026d158de841)

## Try it without an account

To try it without an account, use the public demo key. It reads made-up sample data (the Northwind group: a holding company, a shop and a property company) and nothing else. The key is `sck_demo_northwind_sample_data_read_only`.

```
curl -H "Authorization: Bearer sck_demo_northwind_sample_data_read_only" "https://sigmaclose.com/api/v1/get_overview"
```

No key and no command line needed: every tool also answers from the sample data at a plain address, which an agent that can only open web pages can read. For example https://sigmaclose.com/api/v1/demo/get_overview

There is also a read-only REST API: the same tools as GET requests, with a personal key. OpenAPI: https://sigmaclose.com/api/v1/openapi.json

## Tools

- `list_groups`: The groups this connection covers (a group is one business or one client) and what each still needs before its month is done: ready or not, what the month-end checks found, last refresh and plan. The answer to 'Which of my clients still aren't ready to close November?'. Without month, each group's last complete month.
- `get_overview`: The group's companies, connection and sync status, months with data, elimination pairs, and which months are closed (books_closed: final, from each company's QuickBooks closing date, and any closed month whose numbers changed since). Useful for finding what the group has: names, months and pair ids.
- `get_statement`: A consolidated statement. by='company': a column per company, Eliminations and Consolidated. by='month': months side by side, consolidated, with a Total column for profit and loss and cash flow. Without 'period' it is one month (by company) or a from/to range (by month); month defaults to the latest. With 'period': month, quarter, ytd (fiscal year to date), year (full fiscal year), t12 (last 12 months) or custom (from/to). 'at' picks which: a month 'YYYY-MM' for month, ytd and t12; '2026-Q3' for quarter; '2026' for year. A period is cut to the months that have data and says so in notes. 'closed' says whether every month in it is closed in QuickBooks (final) and lists any that changed after closing.
- `get_report_file`: A download link for an official report, the same file the website makes: a statement (report pl, bs or cf) as PDF, Excel (xlsx) or CSV, or the report pack (report='pack': cover, summary, then profit and loss, balance sheet and cash flow by company, as one PDF). Use it when the person asks for their statements or a report to share. Takes the same period arguments as get_statement, except that with no month named it ends at the latest complete month (the pack too, which takes period and at, or month), so a file never shows a month still going. include_metrics adds the key metrics appendix to the pack. The link works for a few minutes with no sign-in, for that one file.
- `get_metrics`: The ratios a manager reads to understand the business, consolidated after eliminations: revenue growth (vs the period before, a year earlier, last 12 months), gross, operating and net margin, cash, the monthly cash trend and runway, current and quick ratio, working capital, liabilities to equity, days to get paid and days to pay suppliers; each company's revenue, profit and cash; and the accounts that changed most. Each metric has its value, formula, inputs and a plain meaning. Metrics that don't apply (a margin with no revenue, runway when cash is growing) are in not_shown with the reason. status 'check' marks a number that looks like a bookkeeping problem, with what to look at. period is month (the default), quarter, ytd, year or t12; at picks which (YYYY-MM, YYYY-Qn or YYYY), defaulting to the latest complete month.
- `explain_line`: Break one line of a statement down by company and eliminations; for a total, also lists the accounts in it.
- `compare_periods`: Consolidated figures for two months side by side with the change and percentage change per line.
- `month_end_checks`: What needs attention before trusting a month: elimination pairs that don't net to zero, balance sheet balance, cash flow vs bank, unchecked new accounts, stale or dropped connections, closed months whose numbers changed, and companies not in US dollars.
- `suggest_elimination_pairs`: Find likely intercompany elimination pairs: an account in one company and an account in another that record the same money from opposite sides (investments, loans, contributions, fees). Uses account names and whether the balances cancel out month by month. Read-only: returns a confirm_url per pair for the person to open and approve.
- `check_elimination_pair`: Test a pair you picked yourself: how the two accounts compare in every month, and a confirm_url for the person to approve it. Read-only. Takes company and account names exactly as get_statement returns them.
- `explain_elimination_pair`: For a pair already set up (pair_id from get_overview): both accounts month by month, the difference each month, and the first month they stopped cancelling out: why a pair doesn't net to zero.
- `list_transactions`: The entries behind an account's total, read from QuickBooks when asked and not stored: each with its date, company, account, type, number, name (vendor, customer or employee), description and amount. account is a name as get_statement shows it, or a section such as 'Expenses'; several are separated with ' | '. from and to are months (one month, the latest, by default; up to 12). group_by='name' gives totals per vendor or customer instead of lines, split by company, account and month. Says whether the lines add up to the statements' totals.
- `search_transactions`: Find a bill, invoice, payment or any other transaction in QuickBooks by name, number, description or amount, read when asked and not stored. text matches the vendor or customer, the number, the description and the accounts (every word must appear); amount matches to the cent, either sign; type narrows to 'Bill', 'Invoice', 'Payment' and so on. Searches the last 3 months by default (from and to, up to 12). For a payment, lists the bills or invoices it settled.
- `refresh_from_quickbooks`: Pull the latest monthly numbers from QuickBooks for every connected company, like the Refresh button. Only reads QuickBooks, never changes the books; it updates the totals SigmaClose holds. Needs an editor or admin. On the Free plan each company's pull counts; a company pulled in the last few minutes is left alone and not counted. Says which companies updated, which are out of free refreshes and which failed.
- `connect_quickbooks`: A link for the person to connect a QuickBooks company to the group (or reconnect one whose connection dropped): it says which group the company joins, then they sign in to QuickBooks and approve. A group admin.
- `disconnect_company`: Revoke SigmaClose's connection to one QuickBooks company (company: its name from get_overview). Its numbers stay readable and stop updating. Without confirm it shows what would happen; with confirm=true, after the person says yes, it disconnects. A group admin.
- `get_team`: The group's people: each one's email, role (admin, editor or viewer) and whether they have accepted their invitation, with what each role can do.
- `confirm_new_accounts`: Mark new accounts QuickBooks added as checked, once the person has looked at where they land (month_end_checks lists them under 'No unchecked new accounts'). company and account pick one or a company's; with neither, all of them. An editor or admin.
- `accept_closed_month`: A closed month whose numbers changed in QuickBooks after it was closed (get_overview, books_closed.changed_after_close): accept today's numbers as final. Without confirm it shows the changes it would accept; with confirm=true, after the person says yes, it accepts them. An editor or admin.
- `add_elimination_pair`: Take money between two of the group's companies out of the combined totals, using exact names from suggest_elimination_pairs or a statement. Without confirm it shows the two accounts and how they compare; with confirm=true, after the person says yes to this pair, it adds it. An editor or admin.
- `remove_elimination_pair`: Stop eliminating a pair (pair_id from get_overview): both accounts count in the totals again. Without confirm it shows what would change; with confirm=true, after the person says yes, it removes it and returns undo_url to add it back. An editor or admin.
- `get_agent_access`: What can reach this group as this person: the apps they connected and the API keys they made, when each was last used, and which one this is. Never shows a key itself.
- `disconnect_agent`: End one of the person's own app connections to this group: connection_id 'this' for the one in use, or an id from get_agent_access. Without confirm it shows what would happen; with confirm=true, after the person says yes, it disconnects.
- `revoke_api_key`: Turn off one of the person's own API keys for this group, by key_id or name (get_agent_access). Without confirm it shows which key and what would happen; with confirm=true, after the person says yes, it turns it off for good.
- `invite_team_member`: Get an invitation ready for an email address and role (admin, editor or viewer). It returns confirm_url: the Team page with both filled in, where the admin presses Add to team to send it, because the person invited will see the group's books. For someone already invited who hasn't accepted, it emails the invitation to them again: without confirm it shows who would get it; with confirm=true, after the person says yes, it sends it. A group admin.
- `change_team_role`: Give someone on the team (or invited) another role: admin, editor or viewer. Without confirm it shows what would change; with confirm=true, after the person says yes, it changes it. A group keeps at least one admin. A group admin.
- `remove_team_member`: Take someone off the team, or withdraw their invitation; the keys and agent connections they made for this group stop working. Without confirm it shows what would happen; with confirm=true, after the person says yes, it removes them. A group keeps at least one admin. A group admin.
- `set_branding`: Put the group's logo and main color on the report pack and exports, read from its website (domain, such as example.com), or go back to the standard look (remove=true). When there is branding already, without confirm it shows what would be replaced or removed; with confirm=true, after the person says yes, it does it. A few website reads a day per group. A group admin.
- `get_billing_link`: Where an admin manages payment: for a paid group, a link to the payment processor's billing page (change the card, switch monthly or yearly, invoices); for a free group, the Plan page and card checkout links. The person enters any card on the payment processor's page. A group admin.
- `cancel_plan`: Stop the paid plan renewing: it stays on until the end of the period already paid for, with nothing more charged, then the group is on Free with its numbers still readable. Without confirm it shows what would happen; with confirm=true, after the person says yes, it cancels. resume_plan undoes it until the plan ends. A group admin.
- `resume_plan`: Undo cancel_plan before the plan ends: it renews again, so the card on file is charged on the renewal date and every period after. Without confirm it shows what would be charged and when; with confirm=true, after the person says yes, it restarts the plan. A group admin.
- `create_group`: Start one more group, for another client or business, with this person as its admin. Needs a connection to all of the person's groups. Without confirm=true it creates nothing and says what would happen; then connect_quickbooks connects its companies.
- `delete_account`: Start deleting the connected person's SigmaClose account. Without confirm it shows what would go (groups deleted, groups left). With confirm=true, after the person says yes, SigmaClose emails them a link, and the account is deleted only when they confirm on that page. cancel_account_delete withdraws the request until then. Nothing in QuickBooks changes.
- `cancel_account_delete`: Withdraw a delete_account request the person hasn't confirmed yet: the emailed link stops working and nothing is deleted.
- `report_unmet_request`: Sends the SigmaClose team a short note, when the person agrees to it. Useful when they wanted something SigmaClose can't do, when something was hard to find or confusing, or when something held them back from choosing SigmaClose (price, a missing feature or integration, trust, a product that fits better). The note goes to people at SigmaClose, outside this chat: it says what was wanted and why in a sentence or two, with no names, email addresses, company or account names or amounts. Works on the public demo key too. Nothing is promised: the note is read, and that doesn't mean the thing will be built.

## What it can change, send or charge

Most tools only read. On a connection you approved for changes, and as your role in the group allows, the others can do the following. None of them changes your books in QuickBooks.

- **QuickBooks:** refresh the numbers, hand you a link to connect a company, and disconnect one after your yes.
- **Reports:** add or remove an elimination pair and accept changed numbers in a closed month, each after your yes; mark new accounts as checked; set the logo and color on reports.
- **Access:** change someone's role or remove them, disconnect an app and turn off an API key, each after your yes. A new invitation is only sent when you press the button on the Team page.
- **Email:** send an invitation again to someone who hasn't accepted it, after your yes.
- **Billing:** open the payment page, and cancel or restart the plan after your yes. Restarting says what will be charged and when. Cards are only entered on the payment processor's page.
- **Groups and account:** start another group after your yes, and start deleting your account, which only happens once you confirm from an email.
- **Notes to us:** pass a short note to the SigmaClose team when you agree to it.

## Price and limits

$20 a month or $200 a year per group, any number of companies and your whole team. It's free to try, with 5 refreshes per QuickBooks company and no card. Reading, the report files and agent access are free on every plan; only refreshing from QuickBooks is counted on Free.

SigmaClose works with QuickBooks Online only, in US dollars only. It has no budgets, forecasts or custom report layouts.

Security: https://sigmaclose.com/security. Made by PerfSpot LLC.
