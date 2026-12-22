# PePbMap Remote MCP Server

Remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server providing structured **10-year historical financial statements**, trailing **PE / PB / dividend yield ranges**, and **cloud-synced watchlist snapshots** across **2,069 public equities**:

- **US Equities (590)**: S&P 500, Nasdaq 100, Dow 30 & major China ADRs
- **Hong Kong (679)**: HSI, HSTECH & Stock Connect constituents
- **China A-Shares (800)**: CSI 300 & CSI 500 constituents

> **Disclaimer:** Historical financial statistics and valuation percentiles only. Not investment advice. No buy/sell ratings, price targets, or forward earnings forecasts.

## Preview Before Connecting

Inspect **16 full, no-login sample tear sheets** at [https://pepbmap.com/quickfs-alternative](https://pepbmap.com/quickfs-alternative) (including `AAPL`, `NVDA`, `MSFT`, `TSLA`, `PDD`, `BABA`, `00700.HK`, `09988.HK`, `01810.HK`, `01211.HK`, `00005.HK`, `600519.SH`, `300750.SZ`, `002594.SZ`, `600036.SH`, `601088.SH`).

## Remote Endpoint & Auth

- **URL:** `https://pepbmap.com/mcp`
- **Transport:** Streamable HTTP (`POST`, `DELETE`, `OPTIONS`)
- **Auth:** Bearer Token (`pbm_live_...`), issued at [https://pepbmap.com/account?lang=en#mcp](https://pepbmap.com/account?lang=en#mcp)
- **Plan Requirement:** PePbMap **Annual (`$49/yr` early-bird, reg. `$79`)** or **1-Year Pass (`$49` one-time, no auto-renew)**. Monthly plans are not eligible.

## Client Configuration

Works with Claude Desktop, Cursor, Codex, and WorkBuddy:

```json
{
  "mcpServers": {
    "pepbmap": {
      "url": "https://pepbmap.com/mcp",
      "headers": {
        "Authorization": "Bearer pbm_live_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

## Included Read-Only Tools (4)

| Tool | Description |
| :--- | :--- |
| `search_stocks` | Search 2,069 covered companies by ticker or EN/CN/TW name (up to 20 matches). |
| `screen_stocks` | Filter & rank by market, sector, index tag, PE/PB/DY/ROE, and 10Y valuation percentiles (hard cap 20 rows/call, no offset pagination). |
| `get_company_fact_pack` | Fetch sanitized 10-year annual financials, historical valuation bands, and latest TTM snapshot for one company. Re-reads on the same day do not consume extra daily quota. |
| `get_my_watchlist` | Pull your cloud-synced PePbMap watchlist tags, personal notes, and latest valuation snapshot. |

## Rate Limits

- Burst limit: **15 requests / minute**
- First 14-day cooling period: **10 unique companies / day**, **30 total**
- After cooling period: **50 unique companies / day**

## License

This configuration and documentation repository is released under the [MIT License](LICENSE). Access to live/historical financial data requires a valid PePbMap Annual or 1-Year Pass subscription.
