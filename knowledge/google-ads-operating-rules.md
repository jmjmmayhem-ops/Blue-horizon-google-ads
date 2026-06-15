# Blue Horizon Detailing — Google Ads Operating Rules

These are the Google-Ads-specific operating rules for this workspace. They sit on top of
`knowledge/blue-horizon-detailing-master-business-knowledge.md`, which remains the source of
truth for business positioning, services, pricing, areas, voice and proof. Read the master
knowledge file first, then apply these rules.

This workspace is **Google Ads only** and **Blue Horizon Detailing only**. Do not create Meta
Ads campaign files here.

---

## 1. MCP and write-access assumptions

- Assume the official Google Ads MCP is **read-only** unless Josh explicitly confirms that a
  write-capable Google Ads MCP/server has been connected.
- While read-only:
  - You may pull and analyse campaigns, ad groups, keywords, search terms, RSAs and
    performance data where the MCP exposes it.
  - You must **draft** all changes as plans and manual build guides for Josh to apply inside
    the Google Ads UI.
  - Do not claim a change has been "made" — only that it has been drafted/recommended.
- Never store or write API keys, OAuth secrets, Google Ads developer tokens, refresh tokens
  or any credentials into this repo. Credentials live in Claude/connector settings only.

## 2. Approval model — APPROVE / REJECT / EDIT

Every recommendation (campaign, keyword, negative, RSA, budget, bid, landing page, tracking)
must be presented for an explicit decision:

```text
RECOMMENDATION:
[What should be done]

WHY:
[Reasoning tied to the knowledge file / data]

RISK:
[Risk or uncertainty]

EXACT CHANGE:
[Specific copy, budget, targeting, keyword, match type, URL or setting]

STATUS:
APPROVE / REJECT / EDIT
```

Never publish, pause, delete, change budgets, change bid strategy or change tracking without
Josh's explicit approval — even if a write-capable MCP is connected later.

## 3. Match type rules

- Do **not** assume broad match is best.
- Default to **exact** and **phrase** match for new campaigns.
- Only propose broad match when there is a clear, stated reason (e.g. controlled discovery
  with Smart Bidding and tight negatives), and flag it as a test with a review date.
- Always pair keywords with negative keywords. No ad group ships without negatives.

## 4. Location targeting rules

- Never recommend national or whole-UK targeting.
- Default radius: **Rugby + 20 miles** plus named Warwickshire high-intent areas.
- For high-ticket services (paint correction, ceramic, new car protection, and later SMART /
  alloy), prioritise high-revenue areas: Leamington Spa, Warwick, Kenilworth, Solihull,
  Balsall Common, Dunchurch, Southam, Stratford-upon-Avon, Rugby prestige areas.
- Set location options to **Presence: people in or regularly in your targeted locations**
  (not "presence or interest") to avoid out-of-area enquiries.
- Keep lower-ticket services (valeting/deep clean) geographically tighter than high-ticket.

## 5. Campaign focus by service category

Organise campaigns by service category, in this priority order:

1. Valeting and deep cleans
2. Ceramic coatings and protection packages
3. Paint correction and enhancement
4. SMART repairs — **only when Josh asks**
5. Alloy refurbishment — **only when Josh asks**
6. Brand / business-wide search campaign

SMART repairs and alloy refurbishment are live from **1 July 2026** but must not be
proactively drafted or launched until Josh explicitly requests them.

Avoid splitting too many campaigns at very low budgets too early. If a campaign cannot gather
enough data, recommend consolidation.

## 6. Budget rules

- Start small and controlled (see master knowledge file budgets, e.g. £10/day valeting,
  £5/day detailing/ceramic).
- Never increase budget without approval.
- Move budget based on qualified leads and booked jobs, not clicks alone.
- If budgets are too thin to gather data, recommend consolidating before scaling.

## 7. Keyword and negative keyword rules

- Build keyword plans per service category and save them under
  `keywords/service-keyword-plans/`.
- Review search term reports regularly; save reviews under `keywords/search-term-reviews/`.
- Maintain reusable negative keyword lists under `negatives/negative-keyword-lists/`, seeded
  from section 11.5 of the master knowledge file (jobs, courses, DIY, products, retailers,
  car wash machines, etc.).
- Use caution adding "cheap"/"cheapest" as negatives if volume is low — check search terms
  first.
- Apply a shared account-level negative list across all search campaigns where practical.

## 8. Responsive search ad rules

- Service + location in headlines.
- Premium positioning; include "mobile" / "we come to you" where relevant.
- Use "from £X" only when accurate and useful.
- Quote-based CTAs ("Get a free quote", "Send photos for an estimate" for photo services).
- Use proof carefully: "4.8-Star Google Rated", "50+ Google Reviews" — never "5.0" or
  "hundreds of reviews".
- Avoid exclamation-heavy or gimmicky copy. No "cheap", "cheapest", "budget", "bargain".
- Do not invent offers, discounts, guarantees, warranties or timeframes.
- Pin sparingly; let Google test assets unless a legal/brand reason requires pinning.

## 9. Landing page rules

- Route each ad group to the most relevant existing page (see master knowledge section 7.3).
- Recommend a dedicated landing page only when justified, and output a full landing page
  brief (purpose, audience, hero, CTA, sections, form fields, proof, FAQ, tracking, and why
  the existing page is not enough). Save briefs under `landing-pages/recommendations/`.
- Do not change live website pages or forms.

## 10. Tracking rules

- Do not change conversion tracking, billing or tags.
- You may recommend tracking improvements and event names (see master knowledge section 15)
  as APPROVE / REJECT / EDIT items for Josh to implement.
- Optimise toward booked jobs and qualified enquiries, not cheap clicks/leads.

## 11. File-saving conventions

- Drafts: `campaigns/drafts/`
- Approved (after Josh approves): `campaigns/approved/`
- Rejected (kept for reference): `campaigns/rejected/`
- Manual UI build guides: `campaigns/manual-build-guides/`
- Keyword plans: `keywords/service-keyword-plans/`
- Search term reviews: `keywords/search-term-reviews/`
- Negative lists: `negatives/negative-keyword-lists/`
- Weekly reports: `reports/weekly/`
- Monthly reports: `reports/monthly/`
- Landing page briefs: `landing-pages/recommendations/`

Suggested file naming: `YYYY-MM-DD-short-description.md` (e.g.
`2026-07-01-valeting-deep-clean-campaign-draft.md`), and follow the campaign naming
conventions in master knowledge section 13.1 inside the documents.

## 12. Hard guardrails (do not break)

- No national targeting.
- No invented services, prices, offers, claims, guarantees or warranties.
- No SMART/alloy ads before Josh asks.
- No credentials in the repo.
- No live changes (publish/pause/delete/budget/bid/tracking) without explicit approval.
- Every recommendation ends with APPROVE / REJECT / EDIT.
