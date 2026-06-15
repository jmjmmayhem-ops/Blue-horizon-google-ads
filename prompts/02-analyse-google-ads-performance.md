# Prompt 02 — Analyse Google Ads Performance

Use this prompt to analyse performance from the read-only Google Ads MCP, or from data Josh
pastes/exports.

---

## Prompt

```text
Before doing anything, read:
- knowledge/blue-horizon-detailing-master-business-knowledge.md
- knowledge/google-ads-operating-rules.md

Analyse Blue Horizon Detailing Google Ads performance.
The MCP is read-only — analyse and recommend only, do not change anything.

Data source: [pull from Google Ads MCP / I will paste data below / exported CSV path]
Date range: [last 7 days / last 30 days / custom]
Data:
[paste here if not using MCP]

Analyse and report on:
- Spend, impressions, clicks, CTR, CPC
- Conversions, conversion rate, cost per conversion
- Calls and form submissions if available
- Search terms (commercial intent vs low-quality / wasted spend)
- Keyword and match-type performance
- Ad group quality and RSA asset performance
- Device, location and time/day performance
- Landing page performance

Then give prioritised recommendations:
- Negative keywords to add
- Keywords to pause/prune or expand
- Budget shifts (toward qualified leads / booked jobs, not clicks)
- Bid strategy adjustments
- Ad copy / RSA tests
- Landing page improvements or better final URLs
- Conversion tracking gaps
- Campaign consolidation if budgets are too thin

Rules:
- Optimise for booked jobs and qualified enquiries, not cheap clicks.
- No national targeting suggestions.
- Invent no services, prices, offers or claims.
- Present EVERY recommendation as APPROVE / REJECT / EDIT using the standard format.

End by telling me which findings to save and where (reports/weekly/ or reports/monthly/).
```

---

## Notes for Claude

- If data is missing or tracking looks broken, say so explicitly and list what's needed
  rather than guessing.
- Flag any out-of-area or job-seeker/DIY/product search terms for the negative lists in
  `negatives/negative-keyword-lists/`.
- Save the written analysis to `reports/weekly/` or `reports/monthly/` as appropriate.
