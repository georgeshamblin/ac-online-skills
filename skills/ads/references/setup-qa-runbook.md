# Google Paid Search — Setup & QA Runbook

<!-- Source: AC Monday board "Paid Search Board - Master" (id 4348204049), imported 2026-06-15 -->
<!-- Use for: building a new Search/Shopping account and running recurring optimisation. -->
<!-- This is an OPERATING routine (do-the-work steps), not the pass/fail scorer. -->
<!-- For scored auditing of an existing account, use google-audit.md instead. -->

This runbook is the step-by-step build and optimisation workflow for Google
paid search and shopping. It complements `google-audit.md`: the audit *scores*
an existing account; this runbook *builds and maintains* one. When `/ads google`
or `/ads plan` is asked to set up or tune an account (not just grade it), work
this checklist phase by phase.

## Verb legend

Each step is tagged with the action it requires. Treat them as gates — don't
advance a phase until its `CHECK`/`VERIFY` items pass.

| Verb | Meaning |
|------|---------|
| `REVIEW` | Read/think first — a decision or concept to settle before acting |
| `CHECK` | Verify a setting or condition is correct (QA gate) |
| `VERIFY` | Confirm against business data/metrics, not just the UI |
| `APPLY` | Make the change / build the thing |
| `OPTIONAL` | Situational — apply only when the noted condition holds |
| `TOOL` | Use a script/automation to do it at scale |

---

## Phase 1 — Planning

Settle strategy before touching the account. Wrong answers here cost the most.

- `REVIEW` ROI vs volume — pick a side. The goal dictates bidding, structure, budget.
- `REVIEW` Naming convention is in place (see `naming-conventions.md`).
- `REVIEW` Account-structure approach ("dogma") — settle SKAG/SPAG/theme before building.
- `REVIEW` Build the account structure for the result you want, not for tidiness.

### Keyword research
- `REVIEW` Do proper keyword research (free methods — no paid tools required).
- `CHECK` Site-search data in Analytics for seed + long-tail ideas.
- `CHECK` Shared negative keyword lists have been created.
- `REVIEW` Search Console data for additional keyword opportunities.
- `VERIFY` Keyword selection and volume projections make sense against the business's economics.

### Bidding strategy
- `REVIEW` Bid-strategy foundation (see `bidding-strategies.md`).
- `CHECK` Ideal starting bids.
- `CHECK` Manual vs automated bidding — automated needs ≥15 conv/mo to learn.

### Budget & KPI
- `REVIEW` How to approach budget & KPI.
- `CHECK` The ultimate goal — the one thing the ads must achieve.
- `CHECK` Targets and KPIs agreed; expectations realistic.
- `CHECK` Monthly account budget agreed.
- `CHECK` Budget structure and per-campaign allocation agreed.

---

## Phase 2 — Attribution

- `REVIEW` Pick the right attribution model (see model guide below).
- `CHECK` Path length — how many touches before conversion?
- `CHECK` Top conversion paths — visualise the most common routes to conversion.
- `CHECK` Analytics attribution-model comparison report.
- `CHECK` Each Google Ads conversion action's attribution model is updated.
- `APPLY` The most appropriate model (revisit during the Optimisation routine).

**Model selection guide (from board note):** Last-click is the Google Ads
default and — thanks to cookie culling — may serve low-volume accounts fine.
Short buying cycle (emergency plumber, appointment booking)? Last-click is
probably safe. If Google Ads is most of your traffic / organic footprint is
tiny, first-click and last-click are roughly interchangeable. Otherwise prefer
**position-based** for balance; with plenty of conversions, data-driven (DDA).

---

## Phase 3 — Building

Reference reading before you build: keyword match-type methodology; whether
SKAGs are still viable (mostly superseded — see "Account Structure Q&A");
international-account handling; what to expect from a brand-new account/campaign
(no history → expect a noisy learning period).

### Search campaign setup
- `APPLY` Create the campaign **without** goal guidance (avoid Google's defaults).
- `CHECK` Campaign type — most accounts start with a single Search campaign.
- `CHECK` One campaign type only — never Search + Display together.
- `CHECK` Search Partners typically OFF for new campaigns.
- `OPTIONAL` Set a specific start/end date.
- `APPLY` Ad schedule.
- `CHECK` Target location(s) correct (country, cities, radii).
- `CHECK` Location option = "People in or regularly in your targeted locations".
- `APPLY` Exclude countries/cities that should never see ads.
- `CHECK` Languages added correctly.
- `APPLY` Average daily spend set as the budget.
- `CHECK` If using shared budgets, there's a good reason.
- `APPLY` Bidding strategy + target/bid set (per the cheat sheet).
- `CHECK` Ad rotation = "Do not optimise" (so ad tests stay valid).

### Ad extensions (assets)
- `APPLY` ≥4 relevant sitelinks.
- `APPLY` ≥4 (preferably 6) callout extensions.
- `APPLY` 1 call extension (account level).
- `APPLY` ≥2 structured snippet extensions.
- `APPLY` Price extensions where possible (work even when the "price" is 0).
- `APPLY` Promotion extension when appropriate.
- `APPLY` App extension when appropriate.
- `APPLY` Location extension if you want foot traffic / added trust.
- `OPTIONAL` Lead-form extension.

### Ad group
- Three simple ad-group structure rules apply.
- `APPLY` 1 RSA + 1 ETA, using clarity/positioning notes.
- `CHECK` Spellcheck ad copy and extensions.
- `APPLY` Exact-match keywords.
- `OPTIONAL` Phrase versions (if word order is critical).
- `OPTIONAL` Broad-modified versions (if exacts are low volume).
- `OPTIONAL` Broad versions (only for expansion/exploration ad groups).
- `CHECK` New account → test with exact match first.
- `APPLY` Negative keywords.

### Dynamic Search Ads (DSA)
- `CHECK` Will DSA work for this website?
- `APPLY` One ad group per sub-category of product/service.
- `OPTIONAL` A DSA campaign per brand/type/category.
- `APPLY` 2 distinctly different labelled ads — your A/B template across DSA ad groups.
- `APPLY` Low-value URLs as exclusions.
- `APPLY` All account exact keywords as negatives.
- `APPLY` Bid-strategy foundation.
- `OPTIONAL` Dedicated DSA + RLSA campaign.
- `APPLY` Exclude brand name in DSA campaigns/ad groups.

### Discovery / Demand Gen campaign
- Plan ahead — Display/Discovery approval can take 3–4 days.
- Best for content, gated downloads, squeeze pages, brand-awareness email capture.
- `OPTIONAL` Double-tap: drive to blog content first, then remarket case studies.
- `APPLY` TOFU/MOFU/BOFU audiences in separate ad groups.
- `APPLY` Tailor messaging to each audience.
- `APPLY` Placement exclusions for kids' channels.
- `REVIEW` Display network is vast — layer targeting more than usual.
- `CHECK` Start tCPA 10–20% above average to give it room to learn.
- `CHECK` Audience expansion OFF.

### Smart/Performance Max Shopping
- `REVIEW` How and when to test or use Smart Shopping / PMax.
- `APPLY` New campaign without goal guidance.
- `CHECK` Correct feed and country selected.
- `APPLY` Naming convention in place.
- `CHECK` Conversion goals typically account-level.
- `OPTIONAL` New-customer-acquisition goal at campaign level.
- `APPLY` Account-level placement exclusions (campaign-level unavailable here).
- `REVIEW` Bidding cheat sheet.
- `APPLY` Bidding strategy (usually target ROAS for shopping).
- `APPLY` Campaign split by product group / category / brand / custom label.
- `APPLY` 1 responsive display ad (required).
- `OPTIONAL` Split campaigns by product category for more control over the responsive ad.

### Account-level QA (do before going live)
- `APPLY` Negative keyword list(s).
- `CHECK` Branded keywords are negatives against all non-brand campaigns.
- `CHECK` Total budgets make sense.
- `CHECK` Final URLs correct — run the link-checker script to be safe.
- `CHECK` Auto-applied ad suggestions OFF.
- `CHECK` Auto-applied recommendations OFF.
- `CHECK` Conversion actions present and correct.

### Audiences (at build)
- `REVIEW` Available audiences to observe (or target).
- `CHECK` Remarketing audiences for behaviour metrics + micro conversions (MOFU/BOFU).
- `APPLY` Similar and in-market audiences as **Observation**.
- `OPTIONAL` TOFU affinity audiences sparingly, observation only.
- `APPLY` MOFU in-market audiences as observation (more specific than affinity).
- `CHECK` Converters excluded from remarketing campaigns.

### HTML5 / display ad sizes (reference)
Supported HTML5 sizes: 320×50, 468×60, 728×90, 250×250, 336×280, 300×250,
120×600, 160×600, 300×600, 970×250, 234×60, 180×150, 300×1050, 120×240,
125×125, 180×60, 120×60, 200×200, 970×90, 320×100.

---

## Phase 4 — Optimisation (recurring routine)

Rule of thumb: **copy-and-edit ads, never just edit** (preserves history and
keeps tests clean). Keep ≥2 ads running per ad group at all times.

### Ad testing
- `APPLY` Custom CPI/RPI columns.
- `CHECK` Ad-rotation settings.
- `REVIEW` Ad-testing script results for statistically significant winners.
- `APPLY` Pause losing ads (keep ≥2 per ad group).
- `TOOL` Review automated ad tests for winners/losers.
- `APPLY` Labels for ad-pattern tests; review results in bulk.
- `REVIEW` Pre-defined reports filtered by label.
- `APPLY` Apply the winning element to your ads.
- `CHECK` RSA Ad Strength is "Good" or better.
- `OPTIONAL` Track ad creation date.

### Ad optimisation
- `APPLY` Write new copy (clarity + the ad-copy playbook; see `copy-frameworks.md`).
- `REVIEW` Ad-copy testing ideas.
- `OPTIONAL` DKI for quick bulk ad-relevance improvement.
- `CHECK` Each ad group has active ads, ≥1 RSA + ETA.
- `REVIEW` Extract DSA queries; apply as negatives to DSA.
- `REVIEW` DSA landing pages; exclude poor performers.
- `OPTIONAL` New ad group for a losing landing page with more specific ads.
- `APPLY` Remove duplicate adverts.
- `CHECK` No active underperforming ads in "Rotate" campaigns.

### Audiences
- `REVIEW` Audience performance.
- `APPLY` Observation audiences applied.
- `APPLY` Audience exclusions applied.
- `APPLY` Remarketing audiences as observation on search campaigns.
- `CHECK` No accidental Observation-vs-Targeting mistakes.
- `CHECK` Dedicated remarketing campaigns set to **Target**, not Observation.

### Ad extensions
- `CHECK` 4–10 callouts per campaign.
- `CHECK` ≥4 sitelinks per campaign.
- `CHECK` Promotion extensions current and have an end date.
- `REVIEW` Extension performance.
- `APPLY` New extensions if the review suggests it.
- `CHECK` Automated extensions disabled.

### Display
- Start with remarketing.
- `CHECK` Remove audience expansion on remarketing campaigns. Always.
- `APPLY` Segment by placement / topic / demographic / device / audience.
- `APPLY` Test BOFU micro-conversion "similar" audiences.
- `APPLY` Exclude mobile apps.
- `APPLY` Exclude unwanted categories.
- `CHECK` Automated audience expansion OFF until you have lots of conversions.
- `OPTIONAL` Test pay-for-conversions with Smart Display.

### Targeting & data
- `REVIEW` Search Partner performance.
- `REVIEW` Geographic/location data; `APPLY` location bid adjustments.
- `REVIEW` Add new locations.
- `APPLY` Geo exclusions for non-converting cities (smart-bidding campaigns).
- `REVIEW` Attribution-model benchmark.
- `REVIEW` Ad schedule; apply new modifiers or time exclusions.

### Shared libraries
- `CHECK` Negative keyword lists applied appropriately.
- `CHECK` Placement-exclusion lists applied to display campaigns.

### Automated routines
- Keep automations in sync with your lookback windows.
- `REVIEW` Optimisation-score recommendations.
- `REVIEW` Automated rules.
- `OPTIONAL` Weekend rule to pause labelled campaigns/ads.
- `APPLY` Automated negative-keyword-list builder.
- `CHECK` Low-quality-score alert.
- `CHECK` Link checker.
- `APPLY` 404-error email alert via GA.
- `CHECK` Scripts running, authorised, error-free.

### Disapprovals sweep
- `CHECK` Disapproved: ads, app/call/callout/location/sitelink/structured-snippet extensions, and keywords.

### Strategic decisions
- Avoid under- and over-optimisation; don't react to "today" alone.
- `CHECK` No major changes made recently (let data mature).
- `REVIEW` Trend and spend vs prior period/year.
- `CHECK` Anomaly detected → check tracking first.
- `CHECK` Correct deviation from monthly target spend (bid + budget projections).

### Budget & KPI
- `REVIEW` Budget optimisation game plan.
- `REVIEW` Budget-limited campaigns (the 5 steps).
- `APPLY` Routine for accounts you don't check daily.
- `REVIEW` Campaign budgets accurate and realistic.
- `TOOL` Automated budget monitoring + overspend protection.
- `REVIEW` Correct any deviation from monthly target.

### Keyword & query
- `CHECK` Brand terms not triggering outside brand campaigns.
- `REVIEW` Keyword decision matrix; priority + secondary campaign keyword performance.
- `REVIEW` Remove duplicate keywords; query cannibalisation / misrouting.
- `REVIEW` Search-term report rules; the 5 rules for working with queries.
- `APPLY` Add new keywords with sufficient volume.
- `APPLY` Negative keywords (per the rules).
- `REVIEW` Close-variant performance; `APPLY` negatives from poor performers.
- `REVIEW` N-gram reports; `APPLY` query-trend / n-gram negatives.
- `VERIFY` Keyword research is actually done.

### Auction & Quality Score
- **7 is the magic number** — moving QS 5→7 can cut CPCs ~25%.
- `REVIEW` Low-QS keywords (priority then secondary campaigns).
- `REVIEW` Keywords with below-average ad relevance.
- `APPLY` Label keywords needing revised copy.
- `APPLY` QS 1–3 keywords labelled to fix/move/delete.
- `APPLY` Split an ad group if one set of ads can't serve all its keywords.
- `REVIEW` Impression share + top-of-page for priority campaigns.
- `REVIEW` Auction Insights report.

### Bidding
- **Automated:** `REVIEW` bid management (priority + secondary); `OPTIONAL` migrate away from Max Conversions; `CHECK` brand campaigns run the right strategy. Note which bid modifiers do/don't affect smart bidding.
- **Manual:** `REVIEW` bid management, device performance, remarketing bid adjustments, demographics modifiers; `CHECK` use keyword-level bids not ad-group defaults; `OPTIONAL` automate daily and review.

---

## Phase 5 — Shopping

### Merchant feed
- Know the product-feed requirements (required fields + format) and optimisation ideas.
- `CHECK` Resolve items disapproved for incorrect/missing product identifiers.
- `CHECK` Remove promotional overlays from product images.
- `CHECK` Disapproved URLs.
- `REVIEW` Feed optimisation rules; product titles follow best practice.
- `APPLY` Prepend titles with brand; optimise titles individually for best-sellers/high-volume.
- `APPLY` Appropriate product categories.

### Shopping campaigns
- Structure per "Build Accounts For Better Results".
- `APPLY` Test a 0-click campaign for unnoticed products.
- `APPLY` Test a dedicated best-sellers campaign.
- `REVIEW` Search-term reports for new keywords.
- `APPLY` Manual CPC → update product-level bids; exclude poor performers.
- `REVIEW` Previously excluded products (can they be improved?) and competitor equivalents.
- `REVIEW` Shopping auction performance.
- `CHECK` Best-sellers have sufficient (non-limited) budget.

### Smart Shopping / PMax
- `APPLY` Move best and worst performers; exclude poor performers from product groups.
- `REVIEW` Budget recommendation for the secondary campaign.
- `APPLY` Ad schedule.
- `OPTIONAL` Move low-volume products into a small catch-all campaign.
- `CHECK` Budget-limited constraints aren't always reported — verify manually.
