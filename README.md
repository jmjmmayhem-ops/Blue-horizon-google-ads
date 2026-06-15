# Blue Horizon Detailing — Google Ads Control Workspace

This is the dedicated **Google Ads** control workspace for **Blue Horizon Detailing**.
It is used to draft campaign structures and manual setup steps, then analyse performance and
suggest improvements — all reviewed by Josh before anything goes live.

> Scope: **Google Ads only**, **Blue Horizon Detailing only**. This repo does **not** contain
> Meta Ads campaign files.

## How it works

1. Claude always reads the knowledge files first:
   - `knowledge/blue-horizon-detailing-master-business-knowledge.md` — the source of truth
     for positioning, services, pricing, areas, voice, proof and rules.
   - `knowledge/google-ads-operating-rules.md` — Google-Ads-specific operating rules.
2. Claude drafts campaigns, keyword plans, negatives, RSAs, reports and landing page briefs.
3. Every recommendation is presented as **APPROVE / REJECT / EDIT**.
4. Josh approves; Claude saves the approved version and (where relevant) a manual build guide
   for the Google Ads UI.

The official Google Ads MCP is assumed **read-only** (analysis + drafting). Claude does not
publish, pause, delete, change budgets/bids or change tracking. A write-capable server would
have to be explicitly connected later, and even then changes still require Josh's approval.

## Repository structure

```text
.
├── CLAUDE.md                                   # Operator instructions for Claude
├── README.md                                   # This file
├── knowledge/
│   ├── blue-horizon-detailing-master-business-knowledge.md
│   └── google-ads-operating-rules.md
├── campaigns/
│   ├── drafts/                                 # Campaign plans awaiting a decision
│   ├── approved/                               # Approved plans
│   ├── rejected/                               # Rejected plans (kept for reference)
│   └── manual-build-guides/                    # Click-by-click Google Ads UI guides
├── keywords/
│   ├── service-keyword-plans/                  # Keyword plans by service category
│   └── search-term-reviews/                    # Search term report reviews
├── negatives/
│   └── negative-keyword-lists/                 # Reusable negative keyword lists
├── reports/
│   ├── weekly/                                 # Weekly optimisation reports
│   └── monthly/                                # Monthly performance reports
├── landing-pages/
│   └── recommendations/                        # Landing page briefs / destination advice
└── prompts/
    ├── 01-build-new-google-search-campaign.md
    ├── 02-analyse-google-ads-performance.md
    ├── 03-search-terms-and-negatives.md
    ├── 04-weekly-google-optimisation.md
    └── 05-landing-page-recommendations.md
```

## Reusable prompts

| Prompt | Use it to |
| --- | --- |
| `prompts/01-build-new-google-search-campaign.md` | Draft a new Search campaign + manual build guide |
| `prompts/02-analyse-google-ads-performance.md` | Analyse performance and get prioritised actions |
| `prompts/03-search-terms-and-negatives.md` | Review search terms and grow negative lists |
| `prompts/04-weekly-google-optimisation.md` | Produce the weekly optimisation report |
| `prompts/05-landing-page-recommendations.md` | Choose the destination / brief a landing page |

## Operating rules (summary)

- Prefer **exact** and **phrase** match; broad match only with a clear reason + review date.
- Always include negative keywords.
- **No national targeting** — Warwickshire, Rugby + 20 miles, and high-revenue local areas.
- Campaigns are organised by service category (valeting/deep cleans, ceramic/protection,
  paint correction, then SMART/alloy and brand).
- **SMART repairs and alloy refurbishment are live from 1 July 2026 but must not be
  advertised until Josh explicitly asks.**
- Do not invent services, prices, offers, claims or guarantees.
- Use accurate proof only: 4.8-star Google rating, 50+ Google reviews.
- Do not change billing or tracking.
- Every recommendation ends with **APPROVE / REJECT / EDIT**.

## Security

- **No credentials in this repo.** Never commit API keys, access tokens, OAuth secrets,
  Google Ads developer tokens or refresh tokens.
- MCP/server credentials live in Claude/connector settings only.

## Conflict resolution

If the knowledge file conflicts with the live website, ask Josh before changing strategy.
Current website pricing is authoritative unless Josh updates the knowledge file. Ignore
website placeholder counters (`0+`, `0.0★`) and use the confirmed 4.8 / 50+ proof claims.
