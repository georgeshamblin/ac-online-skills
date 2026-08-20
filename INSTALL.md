# Install

## Option A — as a plugin (recommended, stays updatable)

```bash
claude plugin marketplace add <your-org>/ac-online-skills
```

```bash
claude plugin install ac-online-skills@ac-online-skills
```

Update later:

```bash
claude plugin marketplace update ac-online-skills
```

## Option B — copy into your personal skills directory

```bash
cp -R skills/* ~/.claude/skills/
```

Restart Claude Code. Verify with:

> List my available skills matching "ads".

## Option C — project-scoped

Drop the ones you want into `.claude/skills/` inside a project, and they load only for that project.

## Bundled scripts

A few skills ship standard-library Python helpers (`ads/scripts/`, `seo-fundamentals/scripts/`,
`app-store-optimization/`, `content-creator/scripts/`). They read any API keys from environment
variables — nothing is hardcoded:

| Variable | Used by |
|---|---|
| `GOOGLE_API_KEY` / `OPENAI_API_KEY` / `STABILITY_API_KEY` / `REPLICATE_API_TOKEN` | `ads-generate` image generation (pick one provider) |
| `ADS_IMAGE_PROVIDER` | Optional; defaults to Gemini |

`skills/ads/requirements.txt` covers the only skill with third-party Python dependencies.
