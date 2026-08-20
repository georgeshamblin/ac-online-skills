# Meta Ads CLI Reference

Source: Meta Developers Ads CLI docs, last updated 2026-04-29.
Primary docs:
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/ads-cli-overview
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/setup/get-started
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/setup/configuration
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/command-reference
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/tutorials-and-recipes
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/ad-creatives
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/datasets-and-catalogs
- https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-cli/insights

## What It Is

Meta Ads CLI is Meta's official Python command-line interface for the Marketing API. It is designed for developers, ops teams, and AI agents that need structured terminal workflows for Meta advertising.

Use it for:
- Reading and auditing live campaign, ad set, ad, creative, Pixel/dataset, catalog, page, and insight data.
- Creating repeatable campaign builds from scripts.
- Managing datasets/Pixels and catalog connections.
- Managing product feeds, product items, and product sets for catalog workflows.
- Pulling performance data as JSON or tab-separated output for analysis.

Do not use it to bypass AC guardrails. Live create/update/delete/activate operations still require explicit approval unless the user already gave that specific instruction.

## Installation And Runtime

Requirements:
- Python 3.12+
- `pip`
- `uv`
- Meta system user access token
- Ad account access to the assets being managed

Install:

```bash
pip install meta-ads
uv sync
```

Run as either:

```bash
uv run meta ...
meta ...
```

Prefer `uv run meta` inside a project virtual environment unless the tool is already available on PATH.

Mac mini install note:
- Installed globally as an isolated uv tool on 2026-04-30.
- Executable: `~/.local/bin/meta`
- Version verified: `meta-ads` v1.0.1.
- `uv tool install meta-ads` may fail if uv defaults to CPython 3.11 because Meta currently publishes wheels for CPython 3.12/3.13. Use:

```bash
uv tool install --python /opt/homebrew/bin/python3.13 meta-ads
```

## Authentication

Ads CLI uses a Meta system user access token.

Required token scopes from Meta docs:
- `business_management`
- `ads_management`
- `pages_show_list`
- `pages_read_engagement`
- `pages_manage_ads`
- `catalog_management`
- `read_insights`

System user setup:
1. Create an Admin system user in Meta Business Suite.
2. Assign the relevant ad accounts, datasets/Pixels, Business Pages, and catalogs.
3. Add the system user as an App Admin in Meta for Developers.
4. Generate the token for the app with the required scopes.

AC credential note:
- Known Meta system user token metadata is documented in `memory/meta-system-user-tokens.md`.
- Actual secrets live in `~/.ac-secrets/meta.env`.
- Never write tokens into synced skill files, repo files, reports, or shell profiles.

## Configuration

Core variables:

```bash
ACCESS_TOKEN=<SYSTEM_USER_TOKEN>
AD_ACCOUNT_ID=<AD_ACCOUNT_ID>
BUSINESS_ID=<BUSINESS_ID>
```

`ACCESS_TOKEN` is required. `AD_ACCOUNT_ID` is required for most commands. `BUSINESS_ID` is optional because catalog and dataset commands can usually infer it from the ad account.

Precedence, highest first:
1. Command flags, such as `--ad-account-id`.
2. Environment variables.
3. Project `.env`.
4. User config under `~/.config/meta/`.

For one-off AC work, source secrets into the current shell only:

```bash
set -a
source ~/.ac-secrets/meta.env
set +a
export AD_ACCOUNT_ID=<AD_ACCOUNT_ID>
```

If the secret file uses `META_ACCESS_TOKEN`, map it for the CLI without printing it:

```bash
export ACCESS_TOKEN="$META_ACCESS_TOKEN"
```

Check auth:

```bash
meta auth status
```

Find IDs:

```bash
meta ads adaccount list
meta ads adaccount current
meta ads page list
```

## Command Pattern

Ads commands follow:

```bash
meta ads <resource> <action> [options]
```

Authentication commands follow:

```bash
meta auth <action>
```

Global options must be placed before `ads`:

```bash
meta --output json --no-input ads campaign list
```

Useful global options:
- `--output table`: default human-readable output.
- `--output json`: structured output for `jq` and scripts.
- `--output plain`: tab-separated output for Unix pipelines.
- `--no-input`: disable interactive prompts.
- `--debug`: debug output.

Destructive operations commonly support `--force` on the subcommand.

Exit codes:
- `0`: success
- `1`: general error
- `2`: usage or argument error
- `3`: authentication error
- `4`: API error
- `5`: resource not found

## Read-Only Audit Commands

Use these first for audits and diagnostics:

```bash
meta --output json ads adaccount list
meta --output json ads adaccount current
meta --output json ads page list
meta --output json ads campaign list --limit 50
meta --output json ads adset list --limit 100
meta --output json ads ad list --limit 100
meta --output json ads creative list --limit 100
meta --output json ads dataset list
meta --output json ads catalog list
meta --output json ads product-feed list <CATALOG_ID>
meta --output json ads product-item list <CATALOG_ID>
meta --output json ads product-set list <CATALOG_ID>
```

Insights:

```bash
meta --output json ads insights get --date-preset last_30d \
  --fields spend,impressions,clicks,ctr,cpc,cpm,reach,frequency,conversions,cost_per_conversion,purchase_roas

meta --output json ads insights get --campaign-id <CAMPAIGN_ID> \
  --date-preset last_30d --time-increment daily \
  --fields spend,impressions,clicks,ctr,cpc,cpm,conversions,cost_per_conversion,purchase_roas

meta --output json ads insights get --breakdown publisher_platform \
  --fields spend,impressions,clicks,ctr,cpc
```

Date presets include `today`, `yesterday`, `last_3d`, `last_7d`, `last_14d`, `last_30d`, `last_90d`, `this_month`, and `last_month`.

Use `--since YYYY-MM-DD --until YYYY-MM-DD` together for custom ranges. These override `--date-preset`.

Time increments:
- `all_days`
- `daily`
- `weekly`
- `monthly`

Common breakdowns:
- `age`
- `gender`
- `country`
- `publisher_platform`
- `device_platform`
- `platform_position`
- `impression_device`

## Campaign Build Workflow

Default creation status is `PAUSED`. Keep it that way until a human approves launch.

End-to-end structure:

```bash
meta ads campaign create \
  --name "AC | O1 | Meta | Broad DFW | 2604" \
  --objective OUTCOME_LEADS \
  --daily-budget 5000 \
  --status PAUSED

meta ads adset create <CAMPAIGN_ID> \
  --name "US Audience" \
  --optimization-goal LEAD_GENERATION \
  --billing-event IMPRESSIONS \
  --targeting-countries US \
  --status PAUSED

meta ads creative create \
  --name "Lead Creative 01" \
  --page-id <PAGE_ID> \
  --image ./creative.jpg \
  --body "Primary text" \
  --title "Headline" \
  --link-url https://example.com \
  --call-to-action LEARN_MORE

meta ads ad create <AD_SET_ID> \
  --name "Lead Ad 01" \
  --creative-id <CREATIVE_ID> \
  --status PAUSED
```

Approved objectives:
- `OUTCOME_SALES`
- `OUTCOME_LEADS`
- `OUTCOME_ENGAGEMENT`
- `OUTCOME_APP_PROMOTION`
- `OUTCOME_AWARENESS`

AC rule: do not use `OUTCOME_TRAFFIC` for performance campaigns unless the user explicitly requests a traffic-only campaign and accepts the tradeoff.

Conversion ad set example:

```bash
meta ads adset create <CAMPAIGN_ID> \
  --name "Purchase Conversions" \
  --optimization-goal OFFSITE_CONVERSIONS \
  --billing-event IMPRESSIONS \
  --pixel-id <PIXEL_ID> \
  --custom-event-type PURCHASE \
  --targeting-countries US \
  --status PAUSED
```

Common custom event types include `PURCHASE`, `LEAD`, `CONTACT`, `ADD_TO_CART`, `INITIATED_CHECKOUT`, `COMPLETE_REGISTRATION`, `SUBSCRIBE`, and `SUBMIT_APPLICATION`.

## Creative Management

Every creative requires `--page-id`. Find page IDs with:

```bash
meta ads page list
```

Format selection:
- `--video` means video ad.
- `--link-url` without video means link ad.
- No `--link-url` means photo post.

Supported image formats: `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.webp`.
Supported video formats: `.mp4`, `.mov`, `.avi`, `.mkv`, `.wmv`.

Common CTA types:
- `APPLY_NOW`
- `BUY_NOW`
- `CONTACT_US`
- `DOWNLOAD`
- `GET_OFFER`
- `GET_QUOTE`
- `LEARN_MORE`
- `NO_BUTTON`
- `SHOP_NOW`
- `SIGN_UP`
- `SUBSCRIBE`
- `WATCH_MORE`

Dynamic Creative Optimization:

```bash
meta ads creative create \
  --name "DCO Test" \
  --page-id <PAGE_ID> \
  --link-url https://example.com \
  --images ./img1.jpg --images ./img2.jpg \
  --titles "Headline A" --titles "Headline B" \
  --bodies "Primary text A" --bodies "Primary text B" \
  --call-to-actions LEARN_MORE --call-to-actions SIGN_UP
```

DCO limits:
- 10 images
- 10 videos
- 5 titles
- 5 bodies
- 5 descriptions
- 5 call-to-actions

If creative update fails because Meta locks a field after creation, create a new creative and swap the ad to the new `creative_id`.

## Datasets, Pixels, And Catalogs

Datasets represent Meta Pixels or Conversions API endpoints.

Read and create:

```bash
meta ads dataset list
meta ads dataset get <PIXEL_ID>
meta ads dataset create --name "Website Pixel"
```

Connect:

```bash
meta ads dataset connect <PIXEL_ID> --ad-account-id <AD_ACCOUNT_ID>
meta ads dataset connect <PIXEL_ID> --catalog-id <CATALOG_ID>
```

Assign user permissions:

```bash
meta ads dataset assign-user <PIXEL_ID>
meta ads dataset assign-user <PIXEL_ID> --tasks ADVERTISE --tasks ANALYZE --tasks EDIT
```

Dataset tasks:
- `ADVERTISE`
- `ANALYZE`
- `EDIT`
- `UPLOAD`

Catalog commands:

```bash
meta ads catalog list
meta ads catalog create --name "Product Catalog" --vertical commerce
meta ads catalog get <CATALOG_ID>
meta ads catalog update <CATALOG_ID> --name "Renamed Catalog"
```

Catalog verticals include `commerce`, `hotels`, `vehicles`, `home_listings`, `flights`, `destinations`, `local_service_businesses`, `offline_commerce`, `offer_items`, `transactable_items`, `adoptable_pets`, and `generic`.

## Destructive Commands

Guardrails:
- Never delete, activate, pause, or materially modify live campaigns without explicit user approval.
- Prefer read-only CLI and draft outputs during audits.
- Creation should default to `PAUSED`.
- For cleanup, verify IDs with `get` or `list` before deleting.

Examples:

```bash
meta ads ad delete <AD_ID> --force
meta ads adset delete <AD_SET_ID> --force
meta ads campaign delete <CAMPAIGN_ID> --force
meta ads creative delete <CREATIVE_ID> --force
meta ads dataset disconnect <PIXEL_ID> --ad-account-id <AD_ACCOUNT_ID> --force
meta ads catalog delete <CATALOG_ID> --force
```

Deleting campaigns cascades to child ad sets and ads. Deleting ad sets cascades to child ads. Ad creatives cannot be deleted while active ads use them.

## AC Usage Pattern

For Meta audits:
1. Source token privately.
2. Export `AD_ACCOUNT_ID`.
3. Pull account, campaign, ad set, ad, creative, dataset, catalog, and insights data with `--output json`.
4. Save analysis artifacts only if requested or inside the relevant client folder.
5. Score using `meta-audit.md`, `benchmarks.md`, and `scoring-system.md`.

For campaign creation:
1. Draft names using `naming-conventions.md`.
2. Use approved objectives and client-specific O1/O2/O3/O4 funnel stage.
3. Create campaign, ad sets, creatives, and ads in `PAUSED`.
4. Verify each returned ID.
5. Provide a launch checklist instead of activating unless the user explicitly approves activation.

For AI-agent automation:
- Always use `--output json`.
- Always use `--no-input` for unattended scripts.
- Parse responses with `jq`.
- Check exit code `3` for missing/invalid auth and `4` for Meta API errors.
- Avoid shell history leaks: do not pass tokens directly as command-line flags.
