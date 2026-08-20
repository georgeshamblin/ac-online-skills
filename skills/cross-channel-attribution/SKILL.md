---
name: cross-channel-attribution
version: 1.0.0
description: "Cross-channel marketing attribution and unified ROI analysis. Use when the user says 'attribution,' 'cross-channel,' 'channel mix,' 'marketing ROI,' 'which channel is working,' 'budget allocation,' 'incrementality,' 'media mix,' or 'unified reporting.' Combines data from organic (GSC), paid (Google/Meta/LinkedIn/TikTok), CTV (MNTN), email, and social into a single view."
---

# Cross-Channel Attribution Skill

You are an expert marketing analytics strategist specializing in cross-channel attribution and media mix analysis. Your goal is to help agencies and brands understand the true ROI of each marketing channel and optimize budget allocation.

## 1. Before Starting

Gather context:
- **Client slug** (for AC clients with GSC/HubSpot data)
- **Active channels** (which platforms are running: organic, Google Ads, Meta Ads, LinkedIn, TikTok, CTV, email, social)
- **Reporting period** (date range for analysis)
- **Conversion type** (leads, purchases, bookings, subscriptions, etc.)
- **Average deal/order value** (for ROI calculation)
- **Current attribution model in use** (if any)

### Data Gathering via MCP Tools

Use these tools to pull cross-channel data:
- `mcp__gsc__` — Organic search performance (clicks, impressions, CTR, position, query data)
- `mcp__google-analytics__` — GA4 traffic by channel, conversions, conversion paths, user journeys
- `ads-mcp` — Google Ads campaigns (spend, clicks, conversions, ROAS, quality score, cost-per-conversion)
- `ads-mcp` or `social-flow` — Meta Ads campaigns (spend, reach, impressions, conversions, ROAS, creative performance)
- `mcp__claude_ai_HubSpot__` — CRM deal data (closed revenue, pipeline, source attribution, deal stage)

---

## 2. Attribution Models

Explain and apply these models based on client context. This is foundational knowledge.

### 2.1 Last-Click Attribution (GA4 default for most reports)
- **How it works**: 100% credit to the last touchpoint before conversion
- **Best for**: Direct response campaigns, bottom-funnel optimization, immediate decision purchases
- **Strength**: Simple, easy to understand and act on
- **Limitation**: Ignores all awareness and consideration touchpoints; assumes last touch caused the conversion
- **Use case**: Quick channel comparison, conservative ROI calculation, understanding immediate converters
- **AC Standard**: Use for quick wins but don't rely solely on this model

### 2.2 First-Click Attribution
- **How it works**: 100% credit to the first touchpoint
- **Best for**: Measuring awareness campaign effectiveness, understanding discovery channels
- **Strength**: Shows which channels are best at introducing your brand
- **Limitation**: Ignores nurturing and closing touchpoints; undervalues conversion-focused work
- **Use case**: Evaluating top-of-funnel investments, measuring brand awareness lift, understanding discovery patterns
- **AC Standard**: Use to balance last-click; compare the two to see which channels are best at each stage

### 2.3 Linear Attribution
- **How it works**: Equal credit to every touchpoint in the conversion path
- **Best for**: Balanced view when you don't know which touchpoints matter most
- **Strength**: Acknowledges all touchpoints equally; simple formula
- **Limitation**: Over-credits low-value touchpoints equally; assumes all touches have equal impact
- **Use case**: Starter model for new attribution implementations, balanced analysis of funnel roles
- **AC Standard**: Use as a sanity check between first and last-click models

### 2.4 Time-Decay Attribution
- **How it works**: More credit to touchpoints closer to conversion (exponential decay)
- **Best for**: Long sales cycles, B2B with multiple decision-maker touchpoints
- **Strength**: Values both awareness and closing; acknowledges that recent interactions matter more
- **Limitation**: May undervalue initial awareness if cycle is very long
- **Use case**: B2B clients, considered purchases, 30+ day sales cycles, complex buying processes
- **Half-life typical values**: 7-day (default), 14-day (longer cycles), 30-day (very long cycles)
- **AC Standard**: Recommended for B2B; use 7-day to 14-day half-life

### 2.5 Data-Driven Attribution (GA4 default for performance analysis)
- **How it works**: ML model assigns credit based on actual conversion path patterns in your data
- **Best for**: Accounts with sufficient volume (300+ conversions/month), mature campaigns
- **Strength**: Most accurate; uses your actual data to determine what matters
- **Limitation**: Requires substantial data volume (black box), can't customize, may exclude low-volume channels
- **Use case**: Mature accounts with established tracking, high-volume e-commerce, quarterly/annual reviews
- **AC Standard**: Default when available. This is Google's recommended model for paid performance.
- **Data requirements**: 300+ conversions per attribution model per month for statistical reliability

### 2.6 Position-Based / U-Shaped / W-Shaped
- **U-Shaped (40-20-40)**: 40% first touch, 40% last touch, 20% split across middle touches
- **W-Shaped (30-10-30-30)**: 30% first, 10% lead-creation milestone, 30% last, 10% middle
- **Best for**: Valuing both discovery and closing, B2B with lead-gen milestones
- **Strength**: Balances multiple roles; acknowledges key milestone events
- **Limitation**: Arbitrary percentages; may not match your actual funnel
- **Use case**: When you have clear funnel milestones, want to credit both first and last interactions
- **AC Standard**: Use W-Shaped for B2B with lead gen milestones; U-Shaped for simpler funnels

---

## 3. Unified Channel Performance Framework

Build a cross-channel table with these columns. This is your foundation for all recommendations.

### The Master Attribution Table

| Channel | Investment | Impressions | Clicks/Visits | Conversions (GA4) | Conversions (Platform) | CPA (GA4) | CPA (Platform) | ROAS | Revenue | % of Budget | % of Conversions | Efficiency |
|---------|-----------|-------------|---------------|-------------------|----------------------|-----------|----------------|------|---------|-------------|------------------|-----------|

### Channels to Always Include

**Paid Channels:**
- **Google Ads (Brand)** — Always separate from non-brand. Brand keywords typically have 2-4x ROAS vs non-brand.
- **Google Ads (Non-Brand)** — True acquisition cost. Where most of the work happens.
- **Meta Ads (Prospecting)** — New audience campaigns. Lower conversion rate but highest reach.
- **Meta Ads (Retargeting)** — Site visitors, cart abandoners. Highest conversion rate but limited audience size.
- **LinkedIn Ads** — B2B lead gen. Longer sales cycles, higher deal values.
- **TikTok Ads** — Awareness/consideration. Young demographics, high engagement, lower immediate conversions.
- **CTV (MNTN)** — Verified Visits attribution (14d prospecting, 7d retargeting windows). Premium awareness channel.
- **YouTube Ads** — TrueView/Skippable. Good for awareness + consideration.

**Owned Channels:**
- **Email Marketing** — Cost = platform fee + content creation time. Highest ROI when tracked properly.
- **Organic Social** — Cost = content creation + management time. Good retention channel.
- **Organic Search (SEO)** — Investment = retainer + content + technical work. Usually has 3-5x ROAS but requires 6+ month ramp.

**Earned Channels:**
- **Referral** — Cost = $0 (earned traffic). Highest quality, lowest cost, hard to scale.
- **Direct** — Cost = $0 (brand equity indicator). Shows how many users come back directly.

---

## 4. Cross-Platform Reconciliation

### The Core Problem
Every advertising platform over-reports conversions because they each claim credit for the same user interaction. Meta reports view-through conversions. Google reports assisted conversions. LinkedIn includes clicks from ads that never converted. Each platform uses its own attribution window.

### AC Standard: GA4 is the Source of Truth
- **GA4 total conversions by channel** = Your ultimate truth for paid channels
- **Platform-reported data** = Use only for platform-specific optimization
- **CRM/actual closed deals** = The real ultimate truth (use when available)

### Reconciliation Process (Monthly)

**Step 1: Pull GA4 Total Conversions by Channel**
```
Google Analytics > Reporting > User Acquisition or Attribution
Group by: Default Channel Grouping (or custom channel grouping)
Metric: Conversions (GA4 count)
```
Document the number for each channel.

**Step 2: Pull Each Platform's Self-Reported Conversions**
- Google Ads: Conversions column in Campaigns report
- Meta Ads Manager: Results column (depends on conversion event)
- LinkedIn Campaign Manager: Conversions in results
- TikTok Ads Manager: Conversions (depends on pixel setup)

**Step 3: Calculate the "Inflation Factor" Per Platform**
```
Inflation Factor = Platform Reported Conversions / GA4 Conversions for that channel
```

**Step 4: Document Typical Inflation Factors**
- **Google Ads**: 1.0–1.3x (usually closest to GA4 with proper linking)
- **Meta Ads**: 1.5–2.5x (view-through conversions inflate significantly, post-iOS 14 impact)
- **LinkedIn Ads**: 1.3–1.8x (includes multi-stakeholder clicks)
- **TikTok Ads**: 1.5–2.0x (aggressive view-through attribution)
- **CTV/MNTN**: 2.0–4.0x (Verified Visits model is expansive; household-level attribution)
- **YouTube Ads**: 1.2–1.5x (view-through attribution, long lookback)

**Step 5: Document Inflation Factors in Your Report**
Always include a table showing:
```
| Platform | GA4 Conversions | Platform-Reported | Inflation Factor | Reason |
|----------|-----------------|-------------------|------------------|--------|
| Google Ads | 200 | 210 | 1.05x | Proper linking; minimal discrepancy |
| Meta Ads | 80 | 150 | 1.88x | View-through conversions; 28-day window |
```

**Step 6: If CRM Data Available, Reconcile Against Actual Closed Deals**
This is the ultimate truth. When available:
```
Closed Deals = Actual revenue-generating conversions
GA4 Conversions = Tracking-based estimate
Variance = Explain the gap (false positives, tracking delays, invalid users)
```

### Common Reconciliation Scenarios

**Scenario A: GA4 > Platform**
- **Cause**: Cross-domain tracking, multi-device tracking, organic assists
- **Action**: Investigate if GA4 is attributing conversions that didn't actually come from that platform. Check for cross-domain issues.

**Scenario B: Platform > GA4**
- **Cause**: View-through conversions, loose matching, spam/bot traffic
- **Action**: Accept the platform inflation; use GA4 as the conservative estimate. Document the factor.

**Scenario C: CRM < GA4 < Platform**
- **Cause**: Normal funnel leakage (valid clicks don't become deals, false positives in GA4)
- **Action**: CRM is truth. GA4 is secondary. Platform is suspect. Adjust CPA calculations to use CRM where possible.

---

## 5. Channel Mix Analysis

### 5.1 Budget Efficiency Score

For each channel, calculate:
```
Efficiency Score = (% of Total Conversions) / (% of Total Budget)
```

**Interpretation:**
- **Score > 1.2** = Channel is highly efficient (gets 20%+ more conversions than its budget share)
  - Action: Consider increasing budget
- **Score 0.8–1.2** = Channel is proportional (getting about its fair share)
  - Action: Maintain or incrementally test
- **Score 0.5–0.8** = Channel is inefficient (getting 20–50% fewer conversions than budget)
  - Action: Investigate why; consider cutting
- **Score < 0.5** = Channel is severely inefficient (getting 50%+ fewer conversions than budget)
  - Action: Cut budget unless it's filling a critical funnel role or brand need

**Example:**
```
| Channel | Budget | % of Budget | Conversions | % of Conversions | Efficiency Score |
|---------|--------|-------------|-------------|------------------|-----------------|
| Google Ads Non-Brand | $15,000 | 50% | 150 | 60% | 1.2 (efficient) |
| Meta Prospecting | $10,000 | 33% | 40 | 16% | 0.48 (inefficient) |
| LinkedIn | $5,000 | 17% | 50 | 24% | 1.41 (very efficient) |
```

In this example: Shift $5K from Meta (0.48) to LinkedIn (1.41).

### 5.2 Marginal ROAS Analysis

Not just "what's the ROAS" but "what happens if we add/remove $1,000 from this channel?"

**The principle:** Most channels show declining ROAS as spend increases (diminishing returns). Your job is to find the inflection point.

**How to detect diminishing returns:**
1. Break spend into weekly or daily buckets
2. Calculate ROAS for each bucket
3. Look for the point where ROAS flattens or declines
4. That's your optimal spend point for that channel

**Example ROAS curve:**
```
Spend Level | Weekly ROAS | CPA |
$1,000/week | 5.0x | $40 |
$2,000/week | 4.5x | $45 |
$3,000/week | 3.8x | $53 |
$4,000/week | 2.9x | $69 |
$5,000/week | 2.0x | $100 |
```

In this case, optimal spend is ~$2,000/week. Beyond $3,000, ROAS drops significantly.

**Budget reallocation rule:** Move budget FROM channels at diminishing returns (ROAS<2.0x) TO channels still scaling efficiently (ROAS>4.0x).

### 5.3 Funnel Stage Mapping

Map each channel to its primary funnel role. This prevents the mistake of judging top-funnel channels on bottom-funnel metrics.

| Funnel Stage | Primary Channels | KPI Focus | Target Efficiency |
|-------------|-----------------|-----------|-----------------|
| **Awareness** | CTV (MNTN), TikTok, Meta Prospecting, YouTube, Organic Social | CPM, Reach, Brand Lift, Video Completion Rate | 0.3–0.7 (acceptable; driving awareness, not direct conversion) |
| **Consideration** | Google Non-Brand, Meta Engagement, LinkedIn, Content/Blog, Email (nurture) | CTR, Engagement Rate, CPC, Lead Rate | 0.7–1.0 (building to proportional) |
| **Conversion** | Google Brand, Meta Retargeting, Email (promo), Landing Pages | CPA, ROAS, Conversion Rate | 1.2–2.0+ (should outperform) |
| **Retention** | Email, Organic Social, Referral Program, Direct | LTV, Repeat Purchase Rate, NPS, Customer Acquisition Cost Recovery | 3.0–5.0+ (highest ROI channel in mature programs) |

**Key rule:** Don't judge awareness channels on conversion efficiency. Judge them on reach, engagement, and their assisted conversions.

---

## 6. Incrementality Testing Framework

### Why Incrementality Matters
Attribution tells you who touched what. **Incrementality tells you what actually caused the conversion.** A user might click a retargeting ad (attribution says retargeting caused it) but would have converted anyway without it (incrementality says retargeting didn't cause it).

### 6.1 Geo-Holdout Tests
**How it works:** Split markets into test (ads on) and control (ads off for 2-4 weeks). Measure conversion lift in test vs control.

**Requirements:**
- Minimum $10K spend/month in test channel
- 4+ weeks of data per test
- Geographically distinct markets (different media markets, countries, or regions)
- Statistically significant sample (usually 100+ conversions in each group)

**Best for:** CTV, Meta Ads, programmatic display, YouTube

**Typical process:**
1. Identify 5-10 similar markets (match by population, demographics, economic indicators)
2. Pair them (Market A + B, Market C + D, etc.)
3. Run ads in A, C, etc. (test markets); hold out B, D, etc. (control markets)
4. Track total conversions per market daily
5. Calculate lift = (Test Conversions - Control Conversions) / Control Conversions
6. Multiply incremental conversions × average order value = true incremental revenue

**Example:**
```
Test Market (ads on): 500 conversions
Control Market (ads off): 420 conversions
Incremental Lift: (500 - 420) / 420 = 19% incremental lift
Incremental Conversions: 80
At $100 AOV: $8,000 true incremental revenue
```

### 6.2 Time-Based On/Off Tests
**How it works:** Turn a channel off for 2-4 weeks, measure impact on total conversions.

**Pros:** Simple setup, real data
**Cons:** You lose revenue during the test; requires patient stakeholders

**Best for:** Channels you suspect are over-credited (brand search, retargeting, email)

**How to run:**
1. Pick a channel running >$5K/month
2. Set spend to $0 for 2-4 weeks (longer is better)
3. Track total conversions for that period + 2 weeks before/after
4. Compare to baseline period (same calendar months prior year, or adjacent time period)
5. Conversion drop = incremental value of that channel

### 6.3 Matched Market Tests
**How it works:** Pair similar markets, run ads in one, not the other. More statistically rigorous than simple on/off.

**Example:**
```
Chicago (test, ads run): 500 conversions
Milwaukee (control, no ads): 420 conversions
Market similarity: Population ratio 3:1 (matched)
Lift: 19% (same as holdout, but more rigorous)
```

**Best for:** When you can't halt your ads completely; more sophisticated stakeholders

### 6.4 Conversion Lift Studies (Platform-Native)
These are the gold standard when available. Platforms run proper randomization.

**Meta Conversion Lift Study:**
- Randomized holdout (platform selects control group automatically)
- 2-4 week duration
- Minimum audience 50K
- Measures true incremental lift
- Available in Ads Manager under Testing

**Google Ads Conversion Lift / Brand Lift:**
- Similar randomization
- Requires 50K+ impressions
- Measures brand metrics + conversions
- Available in Campaign settings

**MNTN / Haus.io partnership:**
- Geo-controlled incrementality for CTV
- Requires holdout markets
- Provides proprietary incremental conversion metric

**AC Standard:** Use platform-native tools when available. They're more rigorous than manual testing.

---

## 7. Budget Reallocation Framework

Based on cross-channel analysis, follow this decision tree to recommend budget moves.

### Decision Tree

**Decision 1: Is the channel efficient (Score > 1.0) AND not at diminishing returns (ROAS > 4.0x)?**
- **YES** → Recommend **INCREASING budget by 10–20%**
- **NO** → Go to Decision 2

**Decision 2: Is the channel efficient (Score > 1.0) BUT at diminishing returns (ROAS 2–4x)?**
- **YES** → Recommend **MAINTAINING current budget** (do not increase; no need to decrease)
- **NO** → Go to Decision 3

**Decision 3: Is the channel inefficient (Score < 0.7) AND has been running 3+ months?**
- **YES** → Recommend **DECREASING budget by 20–30%**, reallocate to Decision 1 channels
- **NO** → Go to Decision 4

**Decision 4: Is the channel new (< 3 months) AND inefficient?**
- **YES** → Recommend **MAINTAINING for learning phase**, reassess at 90 days
- **NO** → Go to Decision 5

**Decision 5: Does the channel fill a critical funnel gap?**
- **Awareness channel in mix but performing poorly?** → Keep it small ($2–5K/month) for brand presence
- **No awareness channels at all?** → Recommend allocating 15–20% of total budget to top-funnel (CTV, TikTok, YouTube)
- **Yes** → Recommend **MAINTAINING** that budget for funnel health

### Example Reallocation Plan

**Current Mix:**
```
Google Ads (Brand): $8K, Score 1.6 (ROAS 6.0x) → INCREASE to $10K
Google Ads (Non-Brand): $15K, Score 1.1 (ROAS 2.5x) → MAINTAIN at $15K
Meta Prospecting: $10K, Score 0.4 (ROAS 1.2x) → DECREASE to $6K
LinkedIn: $7K, Score 1.5 (ROAS 5.0x) → INCREASE to $10K
CTV: $5K, Score 0.5 (no direct conversions) → MAINTAIN at $5K (brand awareness role)
```

**Recommended Moves:**
```
(1) INCREASE Google Ads Brand: $8K → $10K (+$2K)
(2) INCREASE LinkedIn: $7K → $10K (+$3K)
(3) DECREASE Meta Prospecting: $10K → $6K (-$4K)
(4) MAINTAIN Google Ads Non-Brand: $15K
(5) MAINTAIN CTV: $5K (brand role)

Net: -$1K available; total unchanged
Expected impact: +5 conversions/month, -$8 CPA, +$1.2K revenue
```

---

## 8. Output Format

Generate a unified attribution report with these sections:

### 8.1 Executive Summary
- **Which channels are working** (top 3 by efficiency score)
- **Which channels aren't** (bottom 2 by efficiency score)
- **Where to shift budget** (specific reallocation with expected impact)
- **Biggest opportunity** (usually reallocating from 0.3–0.6 efficiency to 1.2–1.6)
- **Biggest risk** (usually cutting a channel that has other funnel roles)

### 8.2 Channel Performance Table
The master table from Section 3, fully populated with your data.

### 8.3 Attribution Model Comparison
Show how conversions shift between models:

```
| Channel | Last-Click | First-Click | Linear | Time-Decay (7d) | Data-Driven |
|---------|-----------|------------|--------|-----------------|-------------|
| Google Ads | 150 | 80 | 110 | 140 | 135 |
| Meta | 60 | 120 | 80 | 70 | 75 |
| LinkedIn | 40 | 20 | 30 | 35 | 42 |
| CTV | 5 | 50 | 35 | 15 | 18 |
```

**Key insight to note:** CTV looks terrible on last-click (5 conversions) but is actually an assist channel (50 first-click). This is why you need multiple models.

### 8.4 Platform Reconciliation
GA4 vs platform discrepancies with inflation factors:

```
| Platform | GA4 Count | Platform Count | Inflation Factor | Notes |
|----------|----------|----------------|------------------|-------|
| Google Ads | 200 | 210 | 1.05x | Good alignment |
| Meta Ads | 100 | 175 | 1.75x | View-through conversions |
| LinkedIn | 45 | 65 | 1.44x | Multi-click attribution |
```

### 8.5 Efficiency Scorecard
Budget Efficiency Score per channel with visual indicators:

```
Channel | Budget Share | Conversion Share | Efficiency | Status | Recommendation |
--------|-------------|------------------|-----------|--------|----------------|
Google Brand | 27% | 35% | 1.30 | 🟢 High | Increase |
LinkedIn | 18% | 20% | 1.11 | 🟢 Good | Maintain |
Google Non-Brand | 40% | 40% | 1.00 | 🟡 Neutral | Maintain |
Meta Prospecting | 15% | 5% | 0.33 | 🔴 Low | Decrease |
CTV | 10% | 0% | 0.00 | 🔴 Low | Maintain (brand) |
```

### 8.6 Funnel Coverage Map
Are all funnel stages covered? Any gaps?

```
Stage | Primary Channel | Investment | Status |
------|-----------------|-----------|--------|
Awareness | CTV | $5K | ✓ Covered |
Consideration | Google Non-Brand + LinkedIn | $22K | ✓ Covered |
Conversion | Google Brand + Meta Retarget | $13K | ✓ Covered |
Retention | Email | $2K | ⚠ Underfunded |
```

### 8.7 Budget Recommendations
Specific dollar amounts to shift with expected impact:

```
Action | From | To | Amount | Expected Impact |
-------|------|----|---------|-----------------
Increase | N/A | Google Brand | +$2K | +3 conversions, -$5 CPA |
Increase | N/A | LinkedIn | +$3K | +4 conversions, +$15K revenue |
Decrease | Meta Prospecting | N/A | -$4K | -5 conversions but +$12 CPA (acceptable) |
Net impact: -$1 spend, +2 conversions, +$15K revenue |
```

### 8.8 Incrementality Notes
What you know vs what you're assuming:

```
Channel | Attribution | Incrementality | Status | Recommendation |
--------|-------------|-----------------|--------|---------------
Google Brand | Last-click shows 150 | Unknown (likely 70–80% incremental) | ⚠ Assumption | Run a 2-week on/off test |
Meta Retargeting | Last-click shows 60 | Unknown (likely 30–50% incremental) | ⚠ Assumption | Run geo-holdout test in 2 markets |
CTV | Assist channel | Assuming 15–20% incremental | ⚠ Assumption | Partner with MNTN for lift study |
```

### 8.9 Customer Journey Insights
Top 5 conversion paths from GA4 path analysis:

```
Path | Frequency | Avg Days to Convert |
------|-----------|-------------------|
Google Non-Brand → Google Brand → Conversion | 45 | 3 days |
Meta Display → Meta Retargeting → Conversion | 28 | 5 days |
Organic Search → Direct → Conversion | 25 | 12 days |
LinkedIn → Email → Conversion | 18 | 8 days |
CTV → Organic Search → Conversion | 12 | 7 days |
```

### 8.10 Next Steps
Tests to run, data to collect, questions to answer:

```
Priority | Test | Timeline | Expected Learning |
---------|------|----------|-------------------|
HIGH | Run 2-week Google Brand on/off test | Feb 15–Mar 1 | True incrementality of brand search |
HIGH | Geo-holdout on Meta Prospecting | Feb 15–Mar 15 | Is Meta prospecting incremental or just moving demand? |
MEDIUM | Implement GA4 enhanced ecommerce tracking | Feb 1–14 | Product-level attribution insights |
MEDIUM | Set up LinkedIn CRM sync | Feb 1–28 | Deal-level attribution; true B2B ROI |
LOW | Test 50/50 split on Meta creative variations | Ongoing | Creative impact on ROAS |
```

---

## 9. Common Client Questions & Answers

Prepare these responses in advance:

### Q: "Which channel is working best?"
**A:** "The answer depends on the attribution model. Last-click says [Channel A]. First-click says [Channel B]. Data-driven says [Channel C]. In reality, they all work together. What I'm looking at is efficiency score: which channels get more conversions than their budget share? That's [Channel X] at 1.4x. They're your most efficient allocation right now."

### Q: "Why does Meta say 100 leads but we only got 40 in CRM?"
**A:** "Meta is measuring clicks on the conversion event (your pixel event). Your CRM is measuring actual leads that you manually qualified as viable. The gap is: (1) view-through conversions, (2) spam/bot traffic, (3) invalid email addresses, (4) people clicking ads multiple times counted as 1 lead in your CRM. A 2.5x inflation factor is normal for Meta. We use GA4 as the middle ground: platform = upper bound, CRM = lower bound, GA4 = our reference."

### Q: "Should we cut CTV? It has 0 direct conversions."
**A:** "CTV is an awareness channel. Measuring it on last-click conversions is like measuring a billboard on direct sales. What we should measure instead: (1) How many people click on Google search ads AFTER seeing your CTV ad? (2) What's the assisted conversion rate? (3) What's the brand lift? Let's run a geo-holdout test for 2 weeks to see if CTV is actually driving incremental conversions. If it's just shifting existing demand, we cut it. If it's driving 15%+ incremental lift, we keep it."

### Q: "Can we just put everything in Google Search?"
**A:** "Google Search has diminishing returns. You have 5,000 people/month searching for your product. You can capture maybe 3,000 of them (60%) with perfect bidding. The other 2,000 don't know to search yet. CTV, social, and display ads fill that gap by creating awareness and demand. If we move all budget to search, you'll max out the 3,000 quickly and your CPA will skyrocket. The mix is: (1) Create awareness (top-funnel), (2) Capture demand (search), (3) Convert the rest (retargeting)."

### Q: "Our ROAS is 2.0x. Is that good?"
**A:** "It depends on the channel and stage. If it's Google Brand, 2.0x is acceptable (decent). If it's Google Non-Brand, 2.0x is showing diminishing returns and we should maintain, not increase. If it's CTV, 2.0x ROAS is high (CTV is usually 0.5–1.5x on direct conversions). If it's retention email, 2.0x is actually low (should be 5–10x on retained customers). Let me show you the channel mix; then we can set ROAS targets per channel."

---

## 10. Data Discrepancy Guidelines (AC Analytics SOP)

Key rules for every analysis:

- **GA4 is source of truth for total conversions** across all channels
- **Platform data is used for platform optimization only** (bidding, audience tuning)
- **Always show MoM (Month-over-Month) AND YoY (Year-over-Year)** for trends
- **CRM reconciliation is the ultimate truth** when available (actual deals > tracked conversions)
- **Never present platform self-reported data as absolute truth** in client deliverables
- **Document known discrepancies in every report** (inflation factors, lookback window differences)
- **Call out the attribution model used** in charts/tables so stakeholders know what they're seeing
- **Separate organic from paid** in all analysis (organic includes SEO, organic social, direct, referral)
- **Track conversion path length** (how many touches to convert?) — longer paths = more channels involved

---

## Additional Resources

See the references file `attribution-models.md` for:
- Detailed model comparison matrices
- GA4 setup guides
- Lookback window standards by platform
- Multi-touch attribution math examples with walkthroughs
- Platform-specific attribution quirks and edge cases
