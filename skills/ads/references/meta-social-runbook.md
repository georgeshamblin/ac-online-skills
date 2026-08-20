# Meta / Paid Social — Launch, Optimisation & Reporting Runbook

<!-- Source: AC Monday board "Paid Social Board - Master" (id 2487221735), imported 2026-06-15 -->
<!-- Board is ~4 years old: the WORKFLOW is current, the METRIC THRESHOLDS are directional. -->
<!-- Verify any benchmark against benchmarks.md and the account's own data before acting. -->
<!-- For scored auditing of an existing Meta account, use meta-audit.md instead. -->

The agency's operating routine for standing up and running a Meta (Facebook /
Instagram) account. Three phases: **Launch Prep → Optimisation → Reporting**.
Use this when `/ads meta` is asked to build/launch or run a recurring
optimisation pass; use `meta-audit.md` when the task is to grade an account.

> **Threshold caveat:** the soft-metric numbers below are the team's
> rules of thumb from this playbook. They're directional and industry-dependent
> — cross-check `benchmarks.md` and the live account before treating any as a
> hard line.

---

## Phase 1 — Launch Preparation

### 1. Get familiar with the client & build initial strategy
Answer these before building anything:
1. **Industry / niche.**
2. **Client type:** lead gen, ecommerce, or both.
3. **Current conversions:** leads/month (lead gen) or monthly revenue (ecom).
4. **Budget** — more budget = more campaigns to test.
5. **Creatives** — do we have enough?
6. **Offer** — is there a first-purchase/first-lead offer? A warm-audience offer (esp. ecom)?
7. **Top sellers** — what products/services drive the business.

### 2. Confirm budget & launch date.

### 3. Confirm assets (access checklist)
- Access to Business Manager
- Facebook & Instagram Pages
- Ad Account — request / create / rebrand
- Pixel created or access granted
- Creative assets
- Payment method added to the ad account

### 4. Set up tracking
- Verify domain
- Pixel base tracking (PageViews)
- Conversions **with value** where needed
- Facebook Catalog check (ecom)

### 5. Build audiences
Once access is in place, build audiences while waiting on creatives. If the
pixel has history, build:
- **Website visitors:** 30d, 180d
- **Purchasers:** 14d, 30d, 180d
- **Leads:** 30d, 180d
- **Customer lists:** 90-day active, all customers
- **Facebook engagers:** 14d, 30d, 180d
- **Instagram engagers:** 14d, 30d, 180d

### 6. Funnel outline — audiences
Build the funnel structure (audiences first). Lay out prospecting → MOFU →
retargeting tiers. Document each audience in the funnel doc, then hand to the
strategist/account manager for review.

### 7. Funnel outline — creatives
Build ads for each funnel step. Recommended: a **placeholder campaign (paused)**
with broad ad sets per funnel step. Ad naming convention:
`Date - Creative Title (descriptive) - Ad copy fragment`
e.g. `3/2 - Short Video Offer - Now is your chance to get the product...`
Add ad-preview links to the funnel doc.

### 8. Send funnel to client → 9. Funnel feedback → 10. Launch
- **Send:** account manager sends the funnel outline to the client.
- **Feedback:** route changes back to the media buyer (comment in the doc);
  loop until approved.
- **Launch:** on approval, turn the campaigns on.

### Reference: migrating ads to a new ad account
Export ads → share pixel audiences to the new account → upload media → edit the
export file → import. (Board has Loom walkthroughs for each step.)

---

## Phase 2 — Optimisation (recurring)

### Soft-metric health check (directional targets)
Ads should be hitting roughly:
- **CTR** > 2%
- **CPM** ideally < $40 (industry-dependent)
- **CPC** < ~$2
- **Frequency** < 2× over the trailing 7 days

### Diagnostic playbook
- **Turn off low performers** — kill the top-spending campaigns/ad sets that
  aren't getting the best cost-per-conversion / ROAS.
- **Pacing check (1–2×/week)** — internal: confirm monthly spend is on pace.
- **CTR < 1% → content problem.** The creative isn't landing. Brainstorm
  improvements and request the specific content type needed from the client.
- **Ad fatigue (former winners dying).** If frequency on cold audiences is > 3×,
  that's likely fatigue. Fix by: testing new audiences, or refreshing creative
  (media or copy) on existing ones.
- **Soft metrics good but CPA high / ROAS low → conversion-rate problem.** If
  on-site CVR is below ~1.5%, there's room. Audit the landing page / website
  (see `ads-landing`).
- **Repurpose organic.** Check the client's social profiles for content worth
  adapting into ads.
- **Offer ideas.** A stronger offer can be the unlock — brainstorm offers to lift
  CVR and overall performance.
- **Competitor modelling.** Don't pioneer unnecessarily — review competitor
  ads (Meta Ad Library) and model what's working.
- **Scaling.** When results are strong, ask the client for more budget to scale.

---

## Phase 3 — Reporting

Reporting template:

```
[Period of Time] — Overview
[Dashboard screenshot]
[Dashboard link]

What do we see?
[Overview of current metrics and results]

What's working right now?
[Brief explanation]

What's NOT working right now?
[Brief explanation]

What can we do?
- [Actionable items for the coming days/weeks]
```
