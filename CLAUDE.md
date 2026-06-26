# Smarti Ads+SEO — Fork of NotFair

Private fork of NotFair, adapted to use own MCP servers instead of notfair.co hosted services.

## MCP servers used

- **Google Ads:** `mcp__google-ads-mcp__` (read-only: `search_search`, `metadata_get_resource_metadata`, `customers_list_accessible_customers`)
- **Google Analytics 4:** `mcp__analytics-mcp__` (`run_report`, `run_realtime_report`, `run_conversions_report`, `run_funnel_report`, `get_account_summaries`)
- **Google Tag Manager:** `mcp__gtm-mcp-server__` (available for GTM queries)

## What's changed from upstream

- `.mcp.json` — removed all notfair.co server references
- `google-ads/shared/preamble.md` — rewritten for `mcp__google-ads-mcp__`
- All google-ads SKILL.md files — `runScript`/`ads.gaql` references replaced with `search_search`
- Write operations documented as "manual via Google Ads UI" (MCP is read-only)
- Meta Ads skills disabled (no MCP available)
- `notfair-upgrade-skill` and `gemini` skill removed (NotFair-specific)
- GA4 cross-reference documented in preamble

## What's kept as-is

- All reference docs (playbooks, heuristics, benchmarks, frameworks) — pure domain knowledge
- SEO skills — use gcloud/scripts directly, not NotFair MCP
- Skill structure and frontmatter
