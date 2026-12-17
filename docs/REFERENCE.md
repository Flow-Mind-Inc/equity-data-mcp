# Mad Dog Equity Data — tool reference

Remote MCP server for equity research data. All tools are read-only.

## Setup

Add the endpoint below to any MCP client that supports remote servers over Streamable HTTP.
The first connection opens a browser to sign in with a Mad Dog Alpha account (free to
create at https://mdalpha.ai) and approve access.

**Endpoint:** `https://api.mdalpha.ai/mcp` (MCP, Streamable HTTP, production environment)

**Authentication:** OAuth 2.1 with PKCE (S256)
- Protected resource metadata: `https://api.mdalpha.ai/.well-known/oauth-protected-resource/mcp`
- Authorization server metadata: `https://api.mdalpha.ai/.well-known/oauth-authorization-server`
- Authorization: `https://api.mdalpha.ai/authorize` · Token: `https://api.mdalpha.ai/token`
- Dynamic client registration: `https://api.mdalpha.ai/register` (RFC 7591)
- Unauthenticated requests get `401` with `WWW-Authenticate: Bearer resource_metadata=…`
- **Scope:** `equity-data:read` — the only scope; the connector is read-only by construction.
- **Client credentials:** (if Muse needs a pre-registered client, give us Muse's OAuth
  redirect URI and we issue a client_id/secret for it.)

**Rate limits**
- 60 requests per minute per account; client registration and authorization requests
  10 per minute per IP (burst 3).
- New stocks per account per day: 10 (free), 100 (paid). A stock already prepared is never limited.
- The first call for a stock nobody has read recently may answer `status: "preparing"` with
  `retry_after_seconds`; calling again after that delay returns the data.

**Status handling and errors**
- Every result carries `data_status` (`answered` / `empty` with a `reason`).
- A figure the sources do not state comes back as `absent` with a reason, never as zero.
- A filing, section, speaker or keyword that is not present comes back with `reason` and
  what is available in `available`.
- Out of Data Passes: a tool error stating the plan, passes used and the reset date.
- Unsupported ticker: an error naming the symbol; it costs nothing.

**Tools — all 15 are Read. None is Write or Sensitive write.**
No tool creates, changes or deletes data, sends anything, or spends money. A stock's first
successful read consumes one Data Pass from the user's monthly allowance (disclosed above,
and stated in each account tool's description); it is not a purchase.
Every tool carries MCP annotations `readOnlyHint: true, destructiveHint: false, idempotentHint: true`.

| Tool | Class | Inputs | Returns |
|---|---|---|---|
| `get_fundamental_profile` | Read | `symbol` | Sector, industry, market cap, P/E, EPS, margins, debt/equity, ROE, each with its source |
| `get_price_analysis` | Read | `symbol`, `period` (≤ `1y`) | Daily prices, SMA 20/50/200, RSI 14, price changes, volume |
| `detect_market_events` | Read | `symbol` | Recent moves beyond ±5%, volume spikes > 3× average, severity |
| `compute_custom_metric` | Read | `symbol`, `metric` (`price_return` / `volume_profile` / `gap_analysis`), `params` | The computed metric |
| `get_financial_statements` | Read | `symbol` | 4 fiscal years + 8 quarters of income, balance sheet, cash flow; TTM; consistency checks |
| `get_analyst_estimates` | Read | `symbol` | Price targets of the last 30 days, consensus, forward-year estimates |
| `get_revenue_segments` | Read | `symbol` | Revenue by product segment and geography |
| `get_sec_filings` | Read | `symbol`, optional form type | Recent SEC filings with dates and links |
| `query_filing_facts` | Read | `symbol`, `concept_search` or `concept` | XBRL facts as the company tagged them, with sentences stating them |
| `read_filing_text` | Read | `symbol`, filing (accession or form), `section`, `exhibit`, `query`; or `source: earnings_call` with `fiscal_year`, `quarter`, `section`, `speaker`, `query`, `offset` | Verbatim filing passages with offsets, or transcript speaker turns |
| `list_documents` | Read | `symbol`, `kind`, `limit` | The company's recent SEC filings and earnings calls |
| `get_valuation_inputs` | Read | `symbol` | Cleaned DCF inputs and the published valuation with its validation report |
| `get_mcp_usage` | Read (free) | — | Plan, monthly allowance, passes used and remaining, reset date |
| `list_active_data_passes` | Read (free) | `limit`, `after` | Stocks readable now without a new pass, with expiry |
| `estimate_data_cost` | Read (free) | `symbols` (1–200) | How many new passes reading these stocks would use, and whether the balance suffices |

Full input schemas are served by the endpoint's `tools/list`.

## Plans

- Reading a stock uses one Data Pass; the pass opens that stock to every tool for 24 hours.
- Free plan: 30 passes a month. MCP Pro: 1,500 passes a month for USD 9.99/month.
- `get_mcp_usage`, `list_active_data_passes` and `estimate_data_cost` are free.
- Nothing returned is investment advice.

Support: https://mdalpha.ai/contact
