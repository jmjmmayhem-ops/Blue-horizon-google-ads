# Prompt 01 — Build a New Google Search Campaign

Use this prompt when Josh wants a new Google Search campaign drafted for manual setup.

---

## How to use

Paste the prompt below into Claude Code in this workspace. Fill in the `[ ]` fields before
sending. Leave blanks if unknown — Claude should ask or use master-knowledge defaults.

---

## Prompt

```text
Before doing anything, read:
- knowledge/blue-horizon-detailing-master-business-knowledge.md
- knowledge/google-ads-operating-rules.md

I want you to DRAFT a new Google Search campaign for Blue Horizon Detailing.
Assume the Google Ads MCP is read-only — produce a plan and a manual build guide, do not
publish anything.

Service category: [valeting & deep clean / paint correction & enhancement / ceramic & protection / brand / other]
Primary goal: [phone calls / form leads / WhatsApp / mixed]
Suggested daily budget: [£X/day or "recommend one"]
Location focus: [Rugby + 20 miles default / list specific areas]
Any constraints or offers Josh has approved: [none unless stated]

Rules to follow:
- Prefer exact and phrase match. Only suggest broad match with a clear reason and a review date.
- Always include negative keywords (use the starter list + service-specific additions).
- No national targeting. Use Presence-only location settings.
- Do NOT draft SMART repair or alloy refurbishment campaigns unless I explicitly say so.
- Use only real services, prices and proof from the knowledge file. Invent nothing.

Produce the campaign plan in this exact structure:
1. Campaign name (use BH naming convention)
2. Campaign objective
3. Budget
4. Location targeting
5. Ad groups
6. Keywords by match type
7. Negative keywords
8. Responsive search ad headlines (up to 15, within character limits)
9. Responsive search ad descriptions (up to 4, within character limits)
10. Assets/extensions (sitelinks, callouts, structured snippets, call, location)
11. Landing page recommendation (and why)
12. Manual setup steps (click-by-click for the Google Ads UI)
13. Optimisation checks after launch
14. APPROVE / REJECT / EDIT

After the plan, tell me the exact filename and folder to save it under
(campaigns/drafts/ ... ) and save it there once I approve.
```

---

## Notes for Claude

- Keep RSA headlines ≤ 30 characters and descriptions ≤ 90 characters.
- Default to the valeting services or detailing services page unless a dedicated landing page
  is justified (then also produce a landing page brief via prompt 05).
- Save approved plans to `campaigns/approved/` and matching build guides to
  `campaigns/manual-build-guides/`.
