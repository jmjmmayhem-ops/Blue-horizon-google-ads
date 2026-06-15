# Prompt 05 — Landing Page Recommendations

Use this prompt to decide the best destination for a campaign/ad group, and to brief a
dedicated landing page when an existing page isn't strong enough.

---

## Prompt

```text
Before doing anything, read:
- knowledge/blue-horizon-detailing-master-business-knowledge.md
- knowledge/google-ads-operating-rules.md

Recommend the best landing destination for a Blue Horizon Detailing Google Ads campaign.
Do NOT change any live website pages or forms — recommend only.

Service / campaign: [valeting & deep clean / paint correction / ceramic & new car protection / brand / other]
Search intent: [high commercial intent / research / mixed]
Are photos needed from the customer? [yes / no]
Is there an approved offer? [none unless stated]

Do the following:
1. Recommend the best destination from:
   - Existing service page (state which URL from the knowledge file)
   - Homepage (brand only)
   - A new dedicated landing page
   Justify the choice using search intent, price point, education needed, proof and friction.

2. If you recommend a NEW dedicated landing page, output a full brief:
   - Page purpose
   - Target service
   - Target audience
   - Hero headline + subheadline
   - Primary CTA (and secondary CTA)
   - Sections needed (in order)
   - Form fields (align with the GHL form fields in the knowledge file)
   - Proof assets to use (from the approved results list)
   - FAQ (5–8 real questions)
   - Tracking events to fire (use the recommended event names)
   - Why the existing website page is not enough

Rules:
- Use only real services, prices, areas and proof from the knowledge file. Invent nothing.
- Use accurate proof claims (4.8-star, 50+ reviews). Never "5.0" or "hundreds".
- Keep premium positioning; no "cheap/budget" language.
- Present the recommendation as APPROVE / REJECT / EDIT.

Save the brief to landing-pages/recommendations/ with filename:
landing-pages/recommendations/YYYY-MM-DD-[service]-landing-page-brief.md
```

---

## Notes for Claude

- Default to an existing service page unless price point, photo-estimate needs, an approved
  offer, or weak existing-page conversion clearly justify a dedicated page.
- Match form fields to the GHL website lead form fields in master knowledge section 9.2.
- For photo-estimate services (SMART/alloy — only once Josh enables them), prioritise
  WhatsApp / free estimate tool destinations.
