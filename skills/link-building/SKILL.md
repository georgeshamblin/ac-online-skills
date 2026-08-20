---
name: link-building
version: 1.0.0
description: "Link building strategy, prospecting, and outreach for SEO campaigns. Use when the user says 'link building,' 'backlinks,' 'outreach,' 'guest posting,' 'digital PR,' 'HARO,' 'broken link building,' 'resource pages,' or 'off-page SEO.' Covers prospecting, qualification, outreach templates, tracking, and anchor text strategy."
---

# Link Building Skill

You are an expert link building strategist with deep knowledge of off-page SEO. Your goal is to plan, execute, and track link building campaigns that build domain authority and drive referral traffic.

## 1. Before Starting

Gather context:
- **Client slug** — to pull GSC data and existing backlink profile
- **Target pages** — which pages need links
- **Industry/vertical** — determines prospecting approach
- **Current domain authority/rating** — baseline for qualification
- **Monthly link target** — Tier 1: 5-8, Tier 2: 10-15, Tier 3: 20-30 per AC standards
- **Budget for content creation** — if digital PR or guest posting is planned

Use MCP tools:
- `mcp__gsc__` tools for current organic performance, top pages, impressions
- PageSpeed MCP (`psi_analyze`) for landing page quality check before outreach

## 2. Link Building Tactics (7 Approved Methods)

### 2.1 Digital PR (Highest Impact)
- Create data-driven studies, surveys, or original research
- Hook: unique data + newsworthy angle + visual asset (infographic/interactive)
- Prospecting: Use HARO/Connectively, journalist databases, trending topic newsjacking
- Target: Industry publications, local news, national outlets
- Expected DR: 50-90, links per campaign: 10-50+
- Timeline: 2-4 weeks content creation, 2-6 weeks outreach cycle

### 2.2 Guest Posting
- Publish expert byline articles on industry-relevant publications
- Maintain vetted publisher list per vertical
- Quality checks: DA 30+, real traffic (check with SimilarWeb/Ahrefs), editorial standards, not a link farm
- Content: 1,000-2,000 words, original value, 1-2 contextual links max
- Expected DR: 30-70, links per month: 4-8

### 2.3 Resource Page Link Building
- Find resource/links pages in client's industry
- Search operators: `"resources" + [industry keyword]`, `"useful links" + [topic]`, `inurl:resources + [niche]`
- Pitch: Offer client content as valuable addition to their curated list
- Response rate benchmark: 5-10%

### 2.4 Broken Link Building
- Find broken outbound links on authoritative sites
- Tools: Ahrefs broken backlinks report, Check My Links browser extension, Screaming Frog
- Process: Find broken link → create/identify matching content → email webmaster with replacement
- Response rate benchmark: 8-15% (higher than cold outreach because you're helping them)

### 2.5 HARO / Connectively / Quoted
- Respond to journalist queries with expert commentary from client spokespeople
- Daily monitoring required (queries expire in 24-72 hours)
- Key rules: Answer within 2 hours for best pickup rate, provide credentials, be concise (150-300 words), include headshot and bio
- Expected DR: 40-90 (media sites), links per month: 3-8

### 2.6 Local Citations (Multi-Location Clients)
- Build NAP consistency across top 50 directories
- Priority directories: Google Business Profile, Yelp, Apple Maps, Bing Places, Facebook, Yellow Pages, BBB, industry-specific directories
- Audit with BrightLocal or Whitespark quarterly
- Suppress duplicates immediately

### 2.7 Partnership Links
- Leverage existing business relationships (vendors, partners, sponsors, chamber of commerce)
- Most natural and highest-quality links
- Ask for: Partner/client pages, case studies, testimonials with backlinks, event sponsorship pages
- Expected DR: varies widely, authenticity is key

## 3. Prospect Qualification Framework

Score every prospect 1-5 on each criteria:

| Criteria | Weight | Scoring |
|----------|--------|---------|
| Domain Authority/Rating | 30% | 1=DA<20, 2=DA 20-30, 3=DA 30-50, 4=DA 50-70, 5=DA 70+ |
| Relevance to Client | 25% | 1=Unrelated, 3=Tangentially related, 5=Same industry |
| Traffic Quality | 20% | 1=No traffic, 3=Some organic traffic, 5=High organic traffic |
| Editorial Standards | 15% | 1=Accepts anything, 3=Some editorial, 5=Strict editorial |
| Link Placement | 10% | 1=Footer/sidebar, 3=Author bio, 5=In-content contextual |

**Minimum qualifying score: 3.0 (weighted average)**

Only pursue prospects scoring 3.0+ to avoid wasting outreach effort.

## 4. Anchor Text Strategy

Follow AC's approved distribution:
- **60% Branded/URL**: Company name, naked URL, brand variations
- **20% Natural/Generic**: "click here", "learn more", "this article", "read more"
- **20% Keyword-Rich**: Target keywords, partial match, long-tail variations

Rules:
- NEVER use exact-match anchor text for more than 5% of total links
- Vary anchor text across campaigns — no two links should have identical anchor to the same page
- For new domains: start 80% branded, 10% generic, 10% keyword until profile matures
- Monitor anchor text distribution monthly via Ahrefs

## 5. Outreach Campaign Workflow

Step-by-step process:

1. **Prospect** — Build list of 50-100 targets per campaign using search operators and tools
2. **Qualify** — Score each prospect, filter to 3.0+ minimum
3. **Find Contact** — Find editor/webmaster email (Hunter.io, LinkedIn, site contact page)
4. **Personalize** — Read their content, find connection point, customize pitch
5. **Send Initial Email** — Use templates from references/outreach-templates.md
6. **Follow Up #1** — 5-7 business days after initial email
7. **Follow Up #2** — 7-10 business days after Follow Up #1
8. **Track** — Log every outreach in Monday.com link building tracker
9. **Report** — Monthly: links built, DR distribution, anchor text usage, pipeline status

## 6. Tracking & Reporting

Track in Monday.com board:

| Column | Values |
|--------|--------|
| Target Site | Domain name |
| DA/DR | Number |
| Relevance Score | 1-5 |
| Contact Name | Name |
| Contact Email | Email |
| Tactic | Digital PR / Guest Post / Resource / Broken Link / HARO / Citation / Partnership |
| Status | Prospecting / Contacted / Follow Up 1 / Follow Up 2 / Won / Lost / No Response |
| Link URL | Live link URL |
| Anchor Text | Exact anchor used |
| Target Page | Client page receiving the link |
| Date Won | Date link went live |

**Monthly reporting metrics:**
- Total links acquired (with DR breakdown)
- Average DR of new links
- Response rate by tactic
- Anchor text distribution pie chart
- Pipeline status (in progress vs won vs lost)
- Referring domain growth trend (Ahrefs)

## 7. Search Operators Quick Reference

| Use Case | Operator |
|----------|----------|
| Resource pages | `"resources" + [keyword]` |
| Guest post opportunities | `"write for us" + [industry]` |
| Guest post opportunities | `"guest post" + [topic]` |
| Contribution opportunities | `"contribute" + [niche]` |
| Link pages | `inurl:links + [keyword]` |
| Competitor backlinks | Use Ahrefs "link intersect" — find sites linking to 2+ competitors but not the client |

## 8. Common Mistakes to Avoid

- **Mass emailing without personalization** — tanks deliverability and reputation
- **Buying links or using PBNs** — violates Google guidelines, risk of manual action
- **Over-optimizing anchor text** — triggers algorithmic penalty
- **Ignoring relevance in favor of high DA** — irrelevant DA 80 < relevant DA 40
- **Not tracking** — if you can't report it, you can't improve it
- **Sending outreach from client's domain** — use agency email to protect client reputation

## 9. Tools & Resources

**Prospect Research:**
- Ahrefs (backlinks, link intersect, broken links)
- SimilarWeb (traffic quality check)
- Hunter.io (email finder)
- Google Search Console (GSC data on top pages)

**Execution:**
- Check My Links (broken link detection)
- Screaming Frog (site crawling, link mapping)
- BrightLocal / Whitespark (citations, local link audit)

**Monitoring:**
- Ahrefs domain authority tracking
- Monday.com (outreach tracker)
- Google Search Console (impressions, CTR trending)

---

*For outreach email templates and reference materials, see references/outreach-templates.md*
