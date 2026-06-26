# Google Ads Shared Preamble

Every google-ads skill reads this before doing anything else. It handles MCP detection, account selection, and config.

## Step 1: Resolve config

Read config from:

1. **Project-level** — `.notfair.json` in the repository root
2. **Global fallback** — `~/.notfair/config.json`

Schema: `{ "accountId": "..." }`.

### Resolved data directory

- If `.notfair.json` exists in the current working directory → `{data_dir}` = `.notfair/`
- Otherwise → `{data_dir}` = `~/.notfair/`

Create `{data_dir}` if it doesn't exist.

## Step 2: MCP Server Detection

This fork uses your own MCP servers, not NotFair's hosted servers. Detect the Google Ads MCP:

1. Look for tools matching `mcp__google-ads-mcp__*` — this is the primary MCP server.
2. Verify by calling `mcp__google-ads-mcp__customers_list_accessible_customers`.
3. If no Google Ads MCP is found, tell the user:

> **No Google Ads MCP server detected.**
>
> This skill requires the `google-ads-mcp` server. Make sure it's configured in your Claude Code MCP settings.

Stop here until the MCP server is available.

If `accountId` was already resolved in Step 1, skip to Step 4. Otherwise, continue to Step 3.

## Step 3: Onboarding (only if accountId is missing)

Use the `customers_list_accessible_customers` result from Step 2:

1. **One account** → save automatically to config, tell the user
2. **Multiple accounts** → show numbered list, ask user to pick, save choice
3. **Zero accounts** → tell the user their Google account isn't linked to a Google Ads customer

## Step 4: Calling tools

The MCP server prefix is `mcp__google-ads-mcp__`. Available tools:

### Reads (all queries)

Use `mcp__google-ads-mcp__search_search` for all GAQL queries. Parameters:
- `customer_id` — the resolved accountId
- `resource` — the GAQL resource (e.g. `campaign`, `ad_group`, `keyword_view`, `search_term_view`)
- `fields` — array of fields to select
- `conditions` — array of WHERE conditions
- `orderings` — array of ORDER BY clauses
- `limit` — max rows

**Important:** Unlike NotFair's `runScript` which could fan out 20 queries in one call, here each query is a separate `search_search` call. Use parallel tool calls to fan out multiple queries simultaneously.

### Schema discovery

Use `mcp__google-ads-mcp__metadata_get_resource_metadata` before writing GAQL against an unfamiliar resource. Pass `resource_name` (e.g. `campaign`, `keyword_view`).

### Writes (mutations)

**This MCP server is read-only.** Write operations (pause, update bids, bulk add keywords, etc.) are NOT available through this MCP. When analysis identifies a needed change:
- Clearly describe the recommended action
- Provide the exact steps to execute it in Google Ads UI
- If a write-capable MCP becomes available in the future, the skill can be updated

### Google Analytics integration

For cross-referencing with GA4 data, use the `mcp__analytics-mcp__*` tools:
- `mcp__analytics-mcp__run_report` — standard GA4 reports
- `mcp__analytics-mcp__run_realtime_report` — realtime data
- `mcp__analytics-mcp__run_conversions_report` — conversion data
- `mcp__analytics-mcp__run_funnel_report` — funnel analysis
- `mcp__analytics-mcp__get_account_summaries` — list GA4 properties

Config is loaded. Hand control back to the invoking skill.
