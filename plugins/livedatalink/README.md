# LiveDataLink (Grok Build plugin)

LiveDataLink is a hosted, remote MCP connector for source-linked public records: **443 read-only tools across 101 domains**, including FMCSA carrier safety, OFAC/EU/UN/BIS sanctions screening, SEC EDGAR filings, federal courts, FRED/BLS/BEA economic data, CVE/CISA vulnerabilities, EPA, FEMA, USAspending, SAM.gov, HUD, clinical trials and property records.

## What this plugin installs

- One remote MCP server (Streamable HTTP): `https://livedatalink.ai/mcp`
- Optional vertical-scoped bundles (`GET https://livedatalink.ai/mcp/bundles`): `/mcp/finance`, `/mcp/compliance`, `/mcp/govcon`, `/mcp/freight`, `/mcp/cyber`, `/mcp/healthcare`, `/mcp/realestate`, `/mcp/energy`, `/mcp/legal`, plus `/mcp?mode=discovery`.
- No local code, scripts, hooks or binaries are installed or executed.

## Network endpoints and credentials

- Endpoint called: `https://livedatalink.ai/mcp` (operated by Blackbox Foundry LLC).
- Authentication: supports OAuth 2.1 (PKCE + DCR via `/.well-known/oauth-authorization-server` and `POST /oauth/revoke`) or Bearer API key (`Authorization: Bearer <key>`).
- Evaluation: none required for tool discovery and a small anonymous evaluation allowance. Free API key includes 1,000 queries/month (no card): https://livedatalink.ai/signup/free
- The plugin reads no local files, environment variables or secrets.

## Links

- Docs: https://livedatalink.ai/tools
- Bundles: https://livedatalink.ai/mcp/bundles
- Pricing JSON: https://livedatalink.ai/v1/pricing
- Privacy: https://livedatalink.ai/privacy
- Terms: https://livedatalink.ai/terms
- Support: https://livedatalink.ai/support (support@livedatalink.ai)
- License: MIT (see repository LICENSE)
