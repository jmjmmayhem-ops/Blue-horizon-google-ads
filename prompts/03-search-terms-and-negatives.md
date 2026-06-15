# Prompt 03 — Search Terms Review & Negative Keywords

Use this prompt to review the search terms report, cut wasted spend, and grow the negative
keyword lists.

---

## Prompt

```text
Before doing anything, read:
- knowledge/blue-horizon-detailing-master-business-knowledge.md
- knowledge/google-ads-operating-rules.md

Review Blue Horizon Detailing search terms and recommend negative keywords.
The MCP is read-only — recommend only, do not apply anything.

Data source: [pull from Google Ads MCP / I will paste the search terms report below]
Date range: [last 7 / 30 days / custom]
Search terms data:
[paste here if not using MCP]

Do the following:
1. Classify every notable search term as:
   - Qualified (commercial intent, in-area, right service)
   - Wasted (jobs, courses, training, DIY, products, retailers, car wash machines, out of area, wrong service, spam)
   - Opportunity (new keyword worth adding as exact/phrase)
2. List negative keywords to add, grouped by:
   - Account-level shared negatives
   - Campaign-level negatives
   - Ad-group-level negatives
   For each, specify the match type (exact/phrase) and the reason.
3. List new keywords worth adding (exact/phrase preferred) and which ad group they belong to.
4. Flag anything that suggests a tracking, targeting or landing page problem.

Rules:
- Be careful with "cheap"/"cheapest" if volume is low — check before blanket-blocking.
- Keep targeting local; flag out-of-area terms.
- Do NOT add SMART/alloy keywords unless I've explicitly asked for those campaigns.
- Present additions as APPROVE / REJECT / EDIT.

End by updating (or proposing) the relevant file in negatives/negative-keyword-lists/ and any
keyword additions in keywords/service-keyword-plans/, and save the review under
keywords/search-term-reviews/.
```

---

## Notes for Claude

- Keep a canonical, de-duplicated master negative list and note which campaigns it's applied
  to.
- Use the starter negatives in master knowledge section 11.5 as the baseline.
- Name review files like `keywords/search-term-reviews/YYYY-MM-DD-search-term-review.md`.
