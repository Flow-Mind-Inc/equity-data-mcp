# Mad Dog Equity Data (MCP)

A remote [Model Context Protocol](https://modelcontextprotocol.io) server for equity research. One endpoint, any MCP client:

```
https://api.mdalpha.ai/mcp
```

Sign-in is OAuth with your Mad Dog Alpha account; the client opens a browser the first time.

## Tools

| Tool | Returns |
|---|---|
| `get_fundamental_profile` | Company profile and valuation metrics |
| `get_price_analysis` | Price history with technical indicators |
| `detect_market_events` | Recent price and volume anomalies |
| `compute_custom_metric` | Returns over several periods, volume profile, gap analysis |
| `get_financial_statements` | Four fiscal years and eight quarters, with consistency checks |
| `get_analyst_estimates` | Price targets and forward estimates |
| `get_revenue_segments` | Revenue by product and geography |
| `get_sec_filings` | A company's recent SEC filings |
| `query_filing_facts` | Figures as tagged in the company's own XBRL, with the sentences that state them |
| `read_filing_text` | Verbatim filing text by item, exhibit or keyword; with `source: earnings_call`, an earnings call transcript by speaker turn, narrowed to prepared remarks or Q&A, a speaker or a keyword |
| `list_documents` | A company's recent SEC filings and earnings calls |

All tools are read-only. Reading a stock uses one Data Pass from your Mad Dog Alpha account, and the pass opens that stock to every tool for 24 hours. The free plan includes 30 passes a month; MCP Pro includes 1,500 for $9.99 a month.

Full reference — every tool's inputs, read/write class, errors and rate limits: [docs/REFERENCE.md](docs/REFERENCE.md).

## Connect

**Claude** (claude.ai, Desktop): Settings → Connectors → Add custom connector → paste the URL.
**Claude Code**: `claude mcp add --transport http mad-dog-equity-data https://api.mdalpha.ai/mcp`

**Codex**: `codex mcp add mad-dog-equity-data --url https://api.mdalpha.ai/mcp`, then `codex mcp login mad-dog-equity-data`. Or in `~/.codex/config.toml`:

```toml
[mcp_servers.mad-dog-equity-data]
url = "https://api.mdalpha.ai/mcp"
```

**Gemini CLI**: `gemini extensions install https://github.com/Flow-Mind-Inc/equity-data-mcp`, then `/mcp auth mad-dog-equity-data`.

## Notes

- The first call for a company may answer `status: "preparing"`; call again after `retry_after_seconds`.
- Each result states where its figures were read from. Nothing here is investment advice.
