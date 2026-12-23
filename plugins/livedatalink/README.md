# LiveDataLink (Grok Build plugin)

LiveDataLink is a hosted, remote MCP connector for source-linked public records: 381 read-only tools across 82 domains, including FMCSA carrier safety, OFAC/EU/UN/BIS sanctions screening, SEC EDGAR filings, federal courts, FRED economic data, CVE/CISA vulnerabilities, EPA, FEMA, USAspending, clinical trials and property records.

## What this plugin installs

- One remote MCP server (Streamable HTTP): `https://livedatalink.ai/mcp`
- No local code, scripts, hooks or binaries are installed or executed.

## Network endpoints and credentials

- Endpoint called: `https://livedatalink.ai/mcp` (operated by Blackbox Foundry LLC).
- Credentials: none required for tool discovery and a small anonymous evaluation allowance. For continued use, add a free LiveDataLink API key (1,000 queries a month, no card) as the header `Authorization: Bearer <key>`. Free key: https://livedatalink.ai/signup/free
- The plugin reads no local files, environment variables or secrets.

## Links

- Docs: https://livedatalink.ai/tools
- Privacy: https://livedatalink.ai/privacy
- Terms: https://livedatalink.ai/terms
- Support: https://livedatalink.ai/support (support@livedatalink.ai)
- License: MIT (see repository LICENSE)
