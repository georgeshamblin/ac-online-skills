# Campaign Naming Conventions

## Managing-Agency Prefix

When multiple agencies or teams operate inside the same MCC / ad account, prefix campaign names with a 2-letter agency or team tag so ownership is obvious at a glance. Without the tag, it is impossible to tell from campaign lists which team built a campaign vs. which is legacy client-side work.

| Prefix | Agency / Team | When to use |
|--------|---------------|-------------|
| `XX` | Your agency tag (2 letters) | Any campaign built/managed by your team |
| `YY` | Partner / co-managing agency | Any campaign built/managed by a co-managing team |
| (none) | Legacy / client-built | Pre-existing campaigns inherited — do not retroactively rename |

### Format

```
{PREFIX} | {Funnel Stage} | {Channel} | {Audience/Geo} | {Launch YYMM}
```

Examples:
- `XX | O1 | Search | NW OK | 2604` — your agency, top-of-funnel search, Northwest OK, Apr 2026
- `XX | O3 | PMax | Retargeting | 2604` — your agency, BOFU PMax retargeting
- `XX | O1 | Meta | Broad DFW | 2604` — top-of-funnel Meta broad DFW
- `XX | O2 | YouTube | Warm Viewers | 2604` — middle-funnel YouTube

Funnel stage convention (recommended):
- `O1` — Top of funnel (awareness, broad audiences, cold)
- `O2` — Middle of funnel (warm audiences, engagers, page-viewers)
- `O3` — Bottom of funnel (retargeting, cart abandoners, high-intent)
- `O4` — Existing customers (loyalty, upsell, win-back)

### Rules

- Apply the prefix on **creation** — do not rename live campaigns mid-flight (breaks reporting history and Learning Phase for Meta).
- For shared MCC accounts where multiple teams operate, the prefix is how you audit who owns what.
- If a campaign is transitioned from one agency to another, create a NEW campaign under the new prefix rather than renaming.
- When running `/ads audit`, flag any campaign lacking a prefix on a shared account as "ownership unclear — ask before optimizing."
