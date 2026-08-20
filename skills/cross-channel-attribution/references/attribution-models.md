# Attribution Models — Detailed Reference

## 1. Model Comparison Matrix

| Model | Credit Distribution | Data Requirements | Complexity | Best Use Case | Lookback Window | AC Recommendation |
|-------|-------------------|-------------------|-----------|---------------|-----------------|-------------------|
| **Last-Click** | 100% to final touchpoint | Low (just final interaction) | Trivial | Bottom-funnel, direct response | 30 days | ⚠ Use as baseline only; insufficient alone |
| **First-Click** | 100% to initial touchpoint | Low (just first interaction) | Trivial | Top-funnel, awareness measurement | 30 days | ⚠ Use to balance last-click; not primary |
| **Linear** | Equal to all touchpoints | Medium (all interactions) | Simple | Neutral/balanced view | 30 days | ⚠ Use as sanity check; useful for new accounts |
| **Time-Decay** | More weight to recent touches | Medium (all + timestamp) | Moderate | Long sales cycles, B2B | 7–30 days (configurable) | 🟢 RECOMMENDED for B2B; use 7–14 day half-life |
| **Position-Based (U-Shaped)** | 40% first, 40% last, 20% middle | Medium (all interactions) | Moderate | Multi-stage consideration | 30 days | 🟢 RECOMMENDED for balanced funnel analysis |
| **Position-Based (W-Shaped)** | 30% first, 30% last, 10% middle, 30% lead milestone | Medium (all interactions) | Moderate | B2B with lead-gen milestones | 30 days | 🟢 RECOMMENDED for B2B with lead milestones |
| **Data-Driven** | ML-based credit based on actual paths | High (300+ conversions/month) | Complex (black box) | High-volume, mature accounts | Platform-specific (30/7/14d) | 🟢 PRIMARY for performance optimization; GA4 default |

### When to Use Each Model

**Last-Click (Primary risk: Ignoring funnel stages)**
- Use when: You need a quick baseline, client demands "which channel converted them"
- Don't use when: Analyzing top-funnel channels, B2B cycles, multi-week paths
- Supplement with: First-click, to understand awareness channels

**First-Click (Primary risk: Ignoring nurturing)**
- Use when: Evaluating awareness campaigns, measuring discovery effectiveness
- Don't use when: Trying to understand conversion efficiency
- Supplement with: Last-click, to balance the picture

**Linear (Primary risk: Equal credit to unequal efforts)**
- Use when: You have no data on which touches matter, testing a new account structure
- Don't use when: You can use data-driven attribution
- Supplement with: Time-decay, for more realistic weighting

**Time-Decay (Primary risk: Losing credit for early awareness)**
- Use when: Sales cycle is 7–30+ days, B2B, multiple decision-makers
- Don't use when: Conversion happens same day, e-commerce impulse buys
- Supplement with: Position-based, to give weight to early touches
- **Half-life recommendation:**
  - 7-day: Standard B2B, SaaS trials (medium sales cycle)
  - 14-day: Enterprise B2B, big-ticket items (long sales cycle)
  - 30-day: Complex sales, multiple approval layers (very long cycle)

**Position-Based (U or W) (Primary risk: Arbitrary percentages)**
- Use when: You have defined funnel stages, want to credit both first and last
- Don't use when: You have sufficient data for data-driven attribution
- Supplement with: Time-decay, if sales cycle is long
- **U-Shaped best for:** Simple funnels (awareness → conversion)
- **W-Shaped best for:** B2B with lead-gen step (awareness → lead → deal)

**Data-Driven (Primary risk: Requires data, black box)**
- Use when: 300+ conversions per month, mature account
- Don't use when: New campaigns, low-volume channels, testing phase
- Note: This is GA4's default. Google recommends this over manual models.
- Supplement with: One manual model (last-click or time-decay), for transparency

---

## 2. GA4 Attribution Setup Guide

### Step-by-Step Configuration

**Access Attribution Settings:**
1. Open Google Analytics 4
2. Go to **Admin** (bottom left gear icon)
3. Navigate to **Data Settings** → **Attribution Settings** (under "Reporting")
4. You'll see the current model; click **Change attribution model**

**Choose Your Model:**
- **Data-Driven** — Google's recommendation (default if available)
  - Requires: 300+ conversions in the selected event per month
  - Available for: Conversion events, transaction revenue events
  - Time to activate: Can take 3–7 days after selection
- **Last-Click** — Quick, simple, immediate
- **First-Click** — Good for awareness analysis
- **Linear** — Balanced starting point
- **Time-Decay** — For longer cycles
  - Option: Select decay half-life (7/14/30 days)
- **Position-Based** — Choose U or W shaped

**Important Notes:**
- Attribution model settings apply to **Acquisition reports only** (User Acquisition, Conversion Paths, Attribution)
- They do **NOT apply** to real-time reports, standard reports, or conversion funnels
- Changing the model takes effect immediately for **new data going forward**. Past data is recalculated but may lag 24–48 hours.

### Where to View Attribution Data in GA4

**User Acquisition Report:**
- Menu: **Advertising** → **Attribution** → **User Acquisition**
- Shows: Traffic by channel, segmented by selected attribution model
- Best for: Understanding where users first came from

**Conversion Paths Report:**
- Menu: **Advertising** → **Attribution** → **Conversion Paths**
- Shows: Multi-touch journeys, how many channels were in each path
- Best for: Understanding funnel flow and assists

**Attribution Report (model comparison):**
- Menu: **Advertising** → **Attribution** → **Model Comparison**
- Shows: Side-by-side comparison of all models for same conversions
- Best for: Seeing how credit shifts between models

**First and Last Interaction Reports:**
- Menu: **Advertising** → **Attribution** → **First Interaction** or **Last Interaction**
- Shows: Credit distribution for first-click and last-click models
- Best for: Baseline understanding

---

## 3. Lookback Window Standards by Platform

### GA4 Default Lookback Windows
- **Acquisition lookback**: 30 days (when user first touched any GA4 property)
- **Default channel grouping**: Assigns channel based on final click within 30 days
- **Google Ads attribution window**: Varies by model, typically 30-day click
- **Meta attribution window in GA4**: Via server-side conversion API, typically 28-day click
- **Cross-domain tracking**: 6 months (for user identification across domains)

### Platform-Specific Lookback Windows

**Google Ads:**
- **Click lookback**: 30 days (default; configurable to 7/14/30 days)
- **View-through lookback**: 1 day (default; configurable to 1 day only)
- **Impression-based**: Available for brand lift studies
- **Cross-network**: Tracks assists across Google Search, Display, YouTube
- **Implication**: A Google Ads click credited to a conversion 31+ days later won't show in platform reporting but may show in GA4

**Meta Ads (Post-iOS 14 standard):**
- **Click lookback**: 7 days (default; was 28 days pre-iOS 14)
- **View-through lookback**: 1 day (new default post-iOS 14)
- **Historical note**: Before iOS 14.5, Meta used 28-day click, 1-day view. Apple's changes reduced accuracy significantly.
- **Conversion validation**: Meta now uses probabilistic modeling for iOS conversions
- **Implication**: Meta will over-report conversions vs GA4 (28-day historical data + 7-day current is reported as one pool)

**LinkedIn Ads:**
- **Click lookback**: 30 days (default)
- **View-through lookback**: 7 days
- **Lead gen form views**: Counted even without click
- **Implication**: LinkedIn can show 1.3–1.8x inflation vs GA4 due to longer view window

**TikTok Ads:**
- **Click lookback**: 7 days (post-iOS 14)
- **View-through lookback**: 1 day
- **In-app events**: 7-day click
- **Implication**: Similar to Meta; will show 1.5–2.0x inflation vs GA4

**YouTube Ads (TrueView):**
- **Click lookback**: 30 days
- **View-through lookback**: 3 days (user sees ad, no click, converts within 3 days)
- **Assisted conversions**: Tracked separately from last-click
- **Implication**: YouTube shows high view-through rates; last-click undervalues it significantly

**CTV/MNTN:**
- **Prospecting lookback**: 14 days (from ad serve)
- **Retargeting lookback**: 7 days (from ad serve)
- **Verified Visits model**: Household-level attribution (can see user activity across devices)
- **Implication**: MNTN's "Verified Visits" = highest inflation (2–4x vs GA4) because it's aggressive on household matching

**Email Marketing:**
- **No platform lookback** (email is owned, not paid)
- **GA4 tracking**: Email link click → 30-day attribution window
- **Best practice**: Use UTM parameters with email send date in URL for precise attribution
- **Implication**: Email ROI is usually under-reported unless you use proper UTM tracking

---

## 4. Conversion Path Analysis Guide

### How to Read GA4 Conversion Paths

**Access the Report:**
1. Google Analytics 4 → **Advertising** → **Attribution** → **Conversion Paths**
2. Select conversion event (e.g., "purchase", "sign_up", "contact_form")
3. Select attribution model (data-driven recommended)
4. Adjust date range

**What You're Looking At:**
- **Path**: Sequence of channels leading to conversion (e.g., Google Non-Brand → Direct → Conversion)
- **Frequency**: How many conversions followed this exact path
- **Avg. Time to Convert**: Average days between first touch and conversion
- **Conversion Value**: Revenue (if ecommerce) or count (if lead gen)

**Interpreting Patterns:**

**Example Path 1: Google Non-Brand → Direct → Conversion (450 conversions)**
- **Meaning**: User clicked a Google Ads ad, left, came back directly (bookmarked or typed URL), converted
- **Insight**: Google is driving awareness; direct is confirmation purchase decision
- **Recommendation**: Google is efficient at discovery; nurture via email or site experience to close the gap

**Example Path 2: Meta → Meta → Conversion (180 conversions)**
- **Meaning**: User saw Meta ad, clicked, came back to Meta again, converted
- **Insight**: Meta's retargeting is working; user needed 2 touches
- **Recommendation**: Retargeting is efficient; consider increasing prospecting budget to feed this funnel

**Example Path 3: Organic Search → Organic Search → Organic Search → Conversion (95 conversions, 8 days avg)**
- **Meaning**: User found you via organic search 3 times over 8 days before converting
- **Insight**: This is comparison shopping; user is doing research
- **Recommendation**: Organic is good at education; create content that speeds up this path (buying guides, FAQs, reviews)

**Example Path 4: CTV → Google Non-Brand → Conversion (65 conversions, 3 days avg)**
- **Meaning**: User saw CTV ad, then clicked Google Ad 3 days later
- **Insight**: CTV is creating awareness; Google is capturing that demand
- **Recommendation**: CTV is truly top-funnel; measure by assisted conversions, not direct

### What to Look For

**Indicators of efficient channels:**
1. **Short paths** (1-2 touches) = effective at conversion
2. **High frequency paths** = repeatable funnel
3. **Balanced distribution** = no over-reliance on single channel

**Red flags:**
1. **Very long paths** (5+ touches, 30+ days) = customer is confused or unsure
2. **No consistent pattern** = funnel isn't optimized
3. **Direct only** (no paid or organic) = customer may have been tracked from paid initially but cookie dropped

### Advanced: Assisted Conversions

GA4 shows assisted conversions in the path report:
- **Last-click credit**: This path got the final touch
- **Assist credit**: This path contributed but didn't convert (shown in path analysis)

**To see assists explicitly:**
1. Go to **Conversion Paths** report
2. Add a filter: **Source / Medium** (contains "google")
3. This shows all conversions where Google was ANY part of the path
4. Some will be last-click (Google converted them), others will be assist (Google introduced them)

**Example:**
```
Conversions where Google was ANY touch: 400
Conversions where Google was LAST touch: 300
Assisted conversions (Google participated but didn't convert): 100
```

This means Google's true value is 400 conversions, not 300. Last-click misses the 100 assists.

---

## 5. Multi-Touch Attribution Math Examples

### Example 1: Linear Attribution

**User Path:**
1. Day 1: Clicked Meta Ad (CPM = $1)
2. Day 3: Clicked Google Ad (CPC = $2)
3. Day 5: Clicked Email Link (cost = negligible)
4. Day 5: Purchased for $100

**Attribution Calculations:**

**Last-Click Model:**
```
Meta: 0 credit
Google: 0 credit
Email: 100% credit = $100
Result: Email appears to be the best performer
```

**First-Click Model:**
```
Meta: 100% credit = $100
Google: 0 credit
Email: 0 credit
Result: Meta appears to be the best performer
```

**Linear Model (equal credit):**
```
Meta: 1/3 of credit = $33.33
Google: 1/3 of credit = $33.33
Email: 1/3 of credit = $33.33
Result: All channels contribute equally
```

**Time-Decay Model (7-day half-life):**
```
Day 1 (Meta): Weight = 0.5^(4 days / 7 days) = 0.64
Day 3 (Google): Weight = 0.5^(2 days / 7 days) = 0.82
Day 5 (Email): Weight = 0.5^(0 days / 7 days) = 1.0
Total weight: 0.64 + 0.82 + 1.0 = 2.46

Meta: (0.64 / 2.46) × $100 = $26.02
Google: (0.82 / 2.46) × $100 = $33.33
Email: (1.0 / 2.46) × $100 = $40.65
Result: Email gets the most credit (most recent), Meta gets least (oldest)
```

**U-Shaped Model (40-20-40):**
```
Meta (first): 40% = $40
Google (middle): 20% = $20
Email (last): 40% = $40
Result: Meta and Email share primary roles; Google is supporting
```

**Key Learning:** The same $100 purchase is credited as:
- Last-Click: 100% Email
- First-Click: 100% Meta
- Linear: 33% each
- Time-Decay: 26% Meta, 33% Google, 41% Email
- U-Shaped: 40% Meta, 20% Google, 40% Email

**The implication:** Without attribution, you can't know which channel truly drove the conversion. This is why you need multiple models and real testing.

---

### Example 2: Data-Driven Attribution with Segmentation

**Scenario:** You have 1,000 conversions over a month. GA4 shows:

**Conversion Path Distribution:**
```
Direct (no paid/organic): 400 conversions
Meta → Direct: 200 conversions
Google → Direct: 150 conversions
Meta → Google: 100 conversions
Email → Direct: 75 conversions
CTV → Google: 50 conversions
Other: 25 conversions
```

**Last-Click Attribution:**
```
Direct: 400 + 200 + 150 + 100 + 75 + 50 = 975 conversions (97.5%)
(Direct is credited for 975 conversions because it's the last click)
Meta: 0
Google: 25 (only the CTV → Google path credits Google)
Email: 0
CTV: 0
```

**Problem:** Direct is over-credited. Direct isn't a paid channel; it's likely branding or repeat customers.

**Data-Driven Attribution (ML model):**

GA4's ML model analyzes actual patterns across 1,000 conversions and says:
```
Conversions where Meta was ANY touch: 300
Conversions where Google was ANY touch: 250
Conversions where Email was ANY touch: 75
Conversions where CTV was ANY touch: 50
Direct only (no prior paid/organic): 400

The model assigns credit based on "how often does this channel appear in converting paths?"

Meta: 300 conversions touch Meta; ML assigns it 280 credit (93% of the time it leads to conversion)
Google: 250 conversions touch Google; ML assigns it 220 credit (88% lead rate)
Email: 75 conversions touch Email; ML assigns it 70 credit (93% lead rate)
CTV: 50 conversions touch CTV; ML assigns it 35 credit (70% lead rate; less predictive)
Direct: 400 direct-only + some credit from assisted paths = 395 credit
```

**Key Learning:** Data-driven model shows:
- Meta and Email have highest conversion rates (93%)
- Google still valuable but with more drop-off
- CTV is less predictive of conversion (suggests it's awareness, not conversion channel)
- Direct is mostly true direct (no other channel involved)

---

### Example 3: Budget Reallocation Math

**Current Spend & Results:**
```
Channel | Spend | Conversions (GA4) | CPA | Efficiency Score |
Meta | $10,000 | 100 | $100 | 0.4 (100/250 conversions = 40%) |
Google | $15,000 | 150 | $100 | 0.6 (150/250 conversions = 60%) |
Email | $2,000 | 50 | $40 | 1.0 (50/50 budget weight... but disproportionate ROI) |
Total | $27,000 | 300 | $90 | — |
```

**Efficiency Scores (conversions / budget share):**
```
Meta: (100/300 conversions) / (10,000/27,000 budget) = 33% / 37% = 0.89 (neutral)
Google: (150/300 conversions) / (15,000/27,000 budget) = 50% / 56% = 0.89 (neutral)
Email: (50/300 conversions) / (2,000/27,000 budget) = 17% / 7% = 2.43 (highly efficient!)
```

**Reallocation Decision:**
```
Email is extremely efficient (2.43x). We should increase it.
Meta and Google are breaking even (0.89x). We should maintain or test.

New allocation:
Move $5K from Meta to Email:
- Meta: $10K → $5K
- Email: $2K → $7K
- Google: $15K → $15K (maintain)

Expected results:
- Meta: 50 conversions (50% loss due to budget cut)
- Email: ~140 conversions (2.43x efficiency on $7K is ~$25 CPA)
- Google: 150 conversions (maintained)
- Total: 340 conversions (vs 300 before)
- Total CPA: $27K / 340 = $79.41 CPA (improved from $90)
- Revenue gain: ~40 conversions × $100 AOV = $4,000 incremental
```

**Recommendation:** Shift $5K from Meta to Email. Expect +40 conversions and -$10.59 CPA improvement.

---

## 6. Platform-Specific Attribution Quirks

### Meta Ads

**The View-Through Inflation Problem:**
- Meta counts view-throughs (users who see an ad but don't click) as conversions if they convert within 28 days
- A user might see 10 Meta ads in a day, then convert; Meta counts all 10 as responsible
- GA4 only counts clicks (no view-throughs), so GA4 < Meta reported

**Typical Inflation Factor:** 1.5–2.5x
```
Example: GA4 shows 100 Meta conversions, Meta shows 200
This is normal, not a tracking issue
```

**Reconciliation:**
- Accept Meta's inflation factor as documented
- Use GA4 as conservative estimate
- Don't use Meta self-reported conversions for ROI calculations with high confidence

**iOS 14 Impact (ongoing):**
- iOS 14.5+ (2021+) broke tracking of users who opted out of app tracking
- Meta moved from 28-day to 7-day click window for iOS users
- Post-iOS 14, Meta's accuracy is lower for iOS conversions
- Solution: Use server-side conversion API (if you have it) to send conversions directly to Meta

---

### Google Ads

**The Cross-Network Attribution Problem:**
- Google owns Search, Display, YouTube, Gmail, Maps
- A user might see a Display ad, click a Search ad, and Google credits both (assisted conversions)
- GA4's "Google Ads" channel grouping may include all Google properties
- Google Ads self-reported conversions include assisted conversions from other Google networks

**Typical Inflation Factor:** 1.05–1.3x (low inflation because Google's tracking is tightly aligned with GA4)

**Reconciliation:**
- Google Ads usually matches GA4 well (within 5–30%)
- Discrepancies are usually explained by:
  - Cross-device tracking (user clicks on mobile, converts on desktop; GA4 may not connect both)
  - Time lag (conversion takes 48+ hours; Google reports it, GA4 hasn't processed it)
  - Filter discrepancies (Google Ads may include low-intent traffic that GA4 filters out)

**Best Practice:**
- Use Google Ads data for platform optimization (bidding, audience tuning)
- Use GA4 data for multi-channel reporting
- They should be within 10–20%; if larger gap, investigate

---

### LinkedIn Ads

**The Multi-Stakeholder Click Problem:**
- LinkedIn ads are often shown to multiple people in a company
- Someone might click the ad to research, then email the link to a colleague
- Colleague doesn't click the ad, but LinkedIn credits both
- This inflates LinkedIn's conversion count

**Typical Inflation Factor:** 1.3–1.8x

**Conversion Types on LinkedIn:**
- **Clicks**: User clicked the ad
- **Lead Gen Form Submissions**: User filled LinkedIn form without leaving site
- **Website Conversions**: User clicked and completed action on your site (via LinkedIn Insight Tag)

**Reconciliation:**
- LinkedIn "Clicks" are most reliable (comparable to GA4)
- LinkedIn "Leads" (form submissions) inflate if you count duplicates
- Use LinkedIn's Insight Tag (pixel) to track website conversions directly

**B2B Reality:**
- LinkedIn is usually an assist channel in B2B (top-funnel awareness)
- Don't expect high last-click conversion rates
- Measure incrementally: pull organic non-branded users for 2 weeks, compare to periods with LinkedIn running

---

### TikTok Ads

**The Algorithm + Attribution Problem:**
- TikTok's algorithm is aggressive at showing ads to similar users
- A user might see 5 TikTok ads in a day (same campaign or different)
- TikTok credits the most recent ad view/click
- Doesn't match GA4's channel grouping well

**Typical Inflation Factor:** 1.5–2.0x

**Attribution Models Available:**
- **Last-click** (within 7 days)
- **View-through** (within 1 day)
- **Probabilistic attribution** for iOS users (TikTok estimates conversion likelihood)

**Best Practice for TikTok:**
- Use platform-native incrementality testing (TikTok offers conversion lift studies)
- Don't rely on self-reported conversions for ROI (use GA4 instead)
- Focus on creative testing and engagement metrics (play rate, watch time) as proxy for incrementality
- Typical ROAS: 1.5–3.0x (awareness-focused channel)

---

### CTV / MNTN (Connected TV)

**The Verified Visits Model (Unique to CTV):**
- MNTN uses "Verified Visits" = users who see your ad AND visit your website within 14 days (prospecting) or 7 days (retargeting)
- This is household-level attribution (IP-based, not user-ID based)
- MNTN sees user across multiple devices within same household
- GA4 can't track household-level activity (device/user-based only)
- Result: MNTN shows credit for conversions GA4 doesn't (user sees ad on TV, converts on mobile in same house)

**Typical Inflation Factor:** 2.0–4.0x (highest among all channels)

**Example:**
```
MNTN reports: 100 Verified Visits conversions
GA4 shows: 40 conversions from CTV channel
Gap: 2.5x inflation

Reality: MNTN is tracking households (10 people = 1 household credit)
GA4 is tracking individual users
Both are right; they measure differently
```

**How to Reconcile:**
- Accept MNTN's higher numbers as correct (household-level view)
- Use MNTN for household reach / brand metrics
- Use GA4 for individual user metrics
- Run MNTN incrementality testing (Haus.io partnership) for true lift measurement

**MNTN Best Practice:**
- ROAS looks poor on last-click (2.5–4.0 CPA, ROAS 0.5–1.5x)
- CTV is awareness channel; measure by assisted conversions, not last-click
- Partner with MNTN for lift studies to prove incrementality
- Budget allocation: 10–20% of mix for brand awareness with CTV

---

### Email Marketing

**No Platform Inflation (it's owned channel):**
- Email is your list; you own the relationship
- No third-party tracking involved
- Attribution depends on your UTM tracking

**Best Practice for Email Attribution:**
- Use UTM parameters: `?utm_source=email&utm_medium=email&utm_campaign=YYYYMM_CAMPAIGN_NAME`
- GA4 will credit "Email" channel (from utm_source=email)
- Lookback: Email is usually same-day or 1-day (people open and click immediately)

**Email Inflation Scenario (user error):**
```
Email without UTM: User clicks email link, lands on homepage
GA4 attributes to "Direct" (no source tagged)
Email ROAS appears artificially low

Fix: Always tag email links with UTM source=email
```

**Email ROI Reality:**
- Owned list: 3–10x ROAS (highest ROI channel)
- Cold email: 1–2x ROAS (like paid prospecting)
- Don't underestimate by using last-click; email is usually assist or conversion channel

---

### Organic Search (SEO)

**No Attribution Inflation:**
- GA4 attribution of "Organic Search" is reliable (GA4 tracks keywords)
- No self-reporting from Google; GA4 is source of truth

**Challenges:**
- **Keyword attribution lag**: GA4 shows (not provided) for many keywords due to privacy
- **Query inflation**: GA4 shows Search traffic but not all clicks become conversions
- **Long sales cycle**: Organic user might research for weeks before converting
- **Assisted conversions**: Organic often assists other channels (user researches, then sees ad)

**Best Practice:**
- Use GA4 data-driven attribution to show organic's true value (often higher than last-click)
- Measure assisted conversions (organic → google ads → conversion)
- Track by landing page and content type to optimize for user intent

---

## 7. Attribution Window Impact on Budget Decisions

### Scenario: Window Length Affects Your ROI Calculation

**Example Campaign: 3-Week Google Ads Prospecting Campaign**
```
Spend: $10,000
Dates: Jan 1 – Jan 21

GA4 data pulled Jan 1 – Jan 31:
- Clicks: 2,000
- Conversions: 150 (all within 30-day window)
- ROAS: 1.5x (150 conversions × $100 AOV = $15K revenue)

GA4 data pulled Feb 1 – Feb 28:
- New conversions from Jan clicks: 60
- Total conversions from campaign: 210 (150 + 60)
- Adjusted ROAS: 2.1x

Which ROAS do you report?
```

**The Answer: Report both, with dates clearly marked**
- "Jan conversions (within 30 days): 150 = 1.5x ROAS"
- "Extended lookback (Jan + Feb): 210 = 2.1x ROAS"
- This shows the true value of the campaign across longer sales cycle

**Budget Decision Impact:**
- If you used Jan-only data, you might cut the campaign (1.5x ROAS is weak)
- If you extended the window, you see 2.1x ROAS (strong) and increase budget
- **Conclusion: Always wait 30+ days after campaign end to evaluate ROAS**

---

## 8. AC Standard Attribution Template

Use this template for every cross-channel attribution report:

```markdown
# [Client Name] — Cross-Channel Attribution Report

**Reporting Period:** [Dates]
**Attribution Model:** Data-Driven (GA4) with Last-Click comparison
**Data Source:** GA4 + Google Ads + Meta Ads Manager + HubSpot CRM

## Executive Summary
- Total conversions (GA4): [X]
- Total spend: $[Y]
- Overall CPA: $[Z]
- Top performing channel: [Channel Name] (Efficiency: [X]x)
- Recommendation: [Shift budget from X to Y]

## Channel Performance Table
[Use master table from SKILL.md Section 3]

## Attribution Model Comparison
| Channel | Last-Click | Data-Driven | Difference |
|---------|-----------|------------|-----------|
| [Channel] | [X] | [Y] | [±Z] |

## Platform Reconciliation
| Platform | GA4 | Self-Report | Inflation Factor | Notes |
|----------|-----|------------|------------------|-------|
| [Platform] | [X] | [Y] | [Z]x | [Reason for gap] |

## Efficiency Scorecard & Budget Recommendations
[Use efficiency score framework from SKILL.md Section 5]

## Next Steps
- Test: [Incrementality tests to run]
- Monitor: [Metrics to track]
- Review: [Next review date]
```

Always include this disclaimer:
```
**Attribution Disclaimer:** This analysis uses [attribution model]. Multi-touch attribution is
an estimate. True incrementality requires testing. Platform self-reported data is used for
platform optimization only; GA4 is our source of truth for cross-channel analysis.
```

---

## 9. Quick Reference: When Each Model Shows Different Results

| Question | Use This Model | Why |
|----------|----------------|-----|
| "Which channel converted them?" | Last-Click | Answers the question directly |
| "Which channel discovered them?" | First-Click | Shows awareness channels |
| "How much did each channel contribute?" | Data-Driven or Time-Decay | Shows true value |
| "Are we over-spending on top-funnel?" | U-Shaped or W-Shaped | Credits first touches explicitly |
| "Is our sales cycle realistic?" | Time-Decay with 7–30 day half-life | Shows channels matter for long cycle |
| "Quick sanity check?" | Linear | Balances first and last, neutral |

---

## 10. Common Questions & Troubleshooting

**Q: Why is GA4 lower than my platform's reported conversions?**
A: Platform includes view-through conversions and longer attribution windows. GA4 uses click-based attribution. Both are correct; they measure differently. Use GA4 for multi-channel reporting.

**Q: My CPA is $100, but my ROAS is 2.0x. What's my AOV?**
A: ROAS = Revenue / Spend. If $10K spend → 2.0x ROAS = $20K revenue. If 200 conversions @ $100 CPA = $20K spend, not $10K. Reconcile your numbers. (ROAS 2.0x + CPA $100 = AOV $200, or 50% conversion rate issue.)

**Q: Should I use attribution data for daily bid adjustments?**
A: No. Use conversion data for daily optimization. Use attribution data (monthly/quarterly) for budget allocation. Attribution is delayed; conversions are real-time.

**Q: I have 3-month sales cycles. What model should I use?**
A: Time-Decay with 30-day half-life, or W-Shaped (if you have lead-gen milestones). Linear as sanity check. Last-click will severely undervalue top-funnel channels.

**Q: My brand search has high ROAS but my non-brand has low ROAS. Can I cut non-brand?**
A: No. Non-brand feeds your brand pipeline. If you cut non-brand, brand search ROAS will decline (fewer brand searchers without non-brand awareness). Test a geo-holdout instead to measure true incrementality.

**Q: Why does my CRM show 40 deals but GA4 shows 200 conversions?**
A: GA4 is tracking leads (form fills, button clicks). CRM is tracking qualified/closed deals. This is normal. Calculate two funnels: Lead CPA (GA4 / spend) and Deal CPA (CRM / spend). Only use Deal CPA for true ROI if deals are your real conversion event.
