# Prompt 04 — Weekly Google Ads Optimisation

Use this prompt once a week to produce a structured optimisation report and action list.

---

## Prompt

```text
Before doing anything, read:
- knowledge/blue-horizon-detailing-master-business-knowledge.md
- knowledge/google-ads-operating-rules.md

Run the weekly Google Ads optimisation review for Blue Horizon Detailing.
The MCP is read-only — recommend only, do not change anything.

Data source: [pull from Google Ads MCP / I will paste data below]
Week ending: [date]
Booked jobs this week (if known): [number / unknown]
Data:
[paste here if not using MCP]

Produce a weekly report with these sections:
1. Spend
2. Leads (calls + form submissions + WhatsApp if tracked)
3. Cost per lead
4. Booked jobs if known
5. Best campaign
6. Worst campaign
7. Best service angle / ad group
8. Wasted spend
9. Search terms to exclude (negatives)
10. Keyword opportunities to add
11. RSA / ad copy notes (asset performance, tests to run)
12. Landing page issues
13. Budget recommendation (only move toward qualified leads / booked jobs)
14. Exact changes to make — each as APPROVE / REJECT / EDIT

Rules:
- Do not make changes; recommend only.
- No national targeting. No invented services/prices/offers.
- Do not touch SMART/alloy unless I've explicitly enabled those campaigns.
- Prioritise the 3–5 highest-impact actions at the top.

Save the report to reports/weekly/ with filename:
reports/weekly/YYYY-MM-DD-weekly-google-optimisation.md
and tell me the top 3 actions you recommend I approve first.
```

---

## Notes for Claude

- Keep it skimmable: lead with the few changes that matter most, then the full detail.
- Compare against the previous week's report in `reports/weekly/` when available to show
  trend (improving / flat / declining).
- Roll recurring wasted-spend terms into the master negative list under
  `negatives/negative-keyword-lists/`.
