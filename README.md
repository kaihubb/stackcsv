# StackCSV — B2B Company Lists by Tech Stack (CSV, SQLite & Read-Only MCP)

**[StackCSV](https://stackcsv.com/)** publishes downloadable B2B company datasets filtered by detected frontend technology signals, alongside a free read-only Model Context Protocol (MCP) server.

- **Website:** [https://stackcsv.com/](https://stackcsv.com/)
- **All 34 Lists:** [https://stackcsv.com/lists](https://stackcsv.com/lists)
- **Free 50-Row HubSpot Sample CSV:** [https://stackcsv.com/sample/hubspot-sample-50.csv](https://stackcsv.com/sample/hubspot-sample-50.csv)
- **Read-Only MCP Endpoint:** `POST https://stackcsv.com/mcp` ([Setup & Playground](https://stackcsv.com/agents))
- **Maintainer:** Kai (`hello@stackcsv.com`)

---

## Dataset Overview (December 2026 Crawl)

The December 2026 crawl attempted **1,000,000** ranked domains from the [Majestic Million](https://majestic.com/reports/majestic-million), recorded **378,308** HTTP 200 responses (and 121,663 WAF blocks), and yielded **47,520 clean companies** across **34 technology and combination lists** after excluding 20 multi-tool integration directories.

Key segments include:
- **8,113** companies using HubSpot ([HubSpot list](https://stackcsv.com/lists/companies-using-hubspot))
- **4,727** HubSpot Split-Stack companies running HubSpot alongside WordPress, Webflow, or separate marketing tools ([HubSpot + Disjointed Stack](https://stackcsv.com/lists/hubspot-disjointed-stack))
- **3,014** companies running HubSpot + WordPress ([HubSpot + WordPress](https://stackcsv.com/lists/hubspot-and-wordpress-companies))
- **12,253** companies using Shopify ([Shopify + Klaviyo](https://stackcsv.com/lists/shopify-plus-klaviyo))

### One-Time Pricing & Delivery

- **$149 once** — Single technology or combination list (34 segments to choose from)
- **$249 once** — All-Tech Bundle (all 34 segments + full SQLite database)
- **$399/yr** — Monthly Refresh + Hosted MCP (all lists, monthly releases, and hosted MCP access)

Every export delivers immediately as a ZIP archive containing both **CSV** and **SQLite**, with unlimited internal team seats and no recurring subscription required for single or bundle exports. See [Pricing](https://stackcsv.com/pricing) and [Methodology](https://stackcsv.com/methodology).

### Guides & Comparisons

- [All 34 Technology & Combination Lists](https://stackcsv.com/lists)
- [BuiltWith Alternative (One-Time CSV & SQLite)](https://stackcsv.com/alternatives/builtwith-alternative)
- [Wappalyzer Alternative (Bulk Export Without Subscriptions)](https://stackcsv.com/alternatives/wappalyzer-alternative)
- [Free CSV Samples](https://stackcsv.com/sample)
- [Crawl Methodology & Exclusions](https://stackcsv.com/methodology)
- [About StackCSV](https://stackcsv.com/about)
- [Agent Discovery (`llms.txt`)](https://stackcsv.com/llms.txt)

---

## Included Free Sample CSVs (`samples/`)

All sample files in [`samples/`](./samples) are direct mirrors of the public sample CSVs on [stackcsv.com/sample](https://stackcsv.com/sample). They are built strictly from public web responses and Majestic Million (CC BY 3.0) data and **contain no personal named email addresses or phone numbers**.

| File | Rows | Segment Focus | Live Download |
| --- | ---: | --- | --- |
| [`samples/hubspot-sample-50.csv`](./samples/hubspot-sample-50.csv) | 50 | Flagship HubSpot sample | [hubspot-sample-50.csv](https://stackcsv.com/sample/hubspot-sample-50.csv) |
| [`samples/hubspot-disjointed-25.csv`](./samples/hubspot-disjointed-25.csv) | 25 | HubSpot Split-Stack companies | [hubspot-disjointed-25.csv](https://stackcsv.com/sample/hubspot-disjointed-25.csv) |
| [`samples/hubspot-wordpress-25.csv`](./samples/hubspot-wordpress-25.csv) | 25 | HubSpot + WordPress | [hubspot-wordpress-25.csv](https://stackcsv.com/sample/hubspot-wordpress-25.csv) |
| [`samples/hubspot-webflow-25.csv`](./samples/hubspot-webflow-25.csv) | 25 | HubSpot + Webflow | [hubspot-webflow-25.csv](https://stackcsv.com/sample/hubspot-webflow-25.csv) |
| [`samples/shopify-klaviyo-25.csv`](./samples/shopify-klaviyo-25.csv) | 25 | Shopify + Klaviyo | [shopify-klaviyo-25.csv](https://stackcsv.com/sample/shopify-klaviyo-25.csv) |
| [`samples/cross-tech-sample-25.csv`](./samples/cross-tech-sample-25.csv) | 25 | Cross-technology overview | [cross-tech-sample-25.csv](https://stackcsv.com/sample/cross-tech-sample-25.csv) |

### 12-Column Company-Level Schema

| Column | Type | Description |
| --- | --- | --- |
| `domain` | `TEXT` | Root company domain |
| `global_rank` | `INTEGER` | Majestic Million rank |
| `title` | `TEXT` | Crawled homepage title |
| `primary_targets` | `TEXT` | Detected primary tools (JSON array) |
| `context_tech` | `TEXT` | Supporting frontend technology signals (JSON array) |
| `mx_valid_count` | `INTEGER` | Public role/company addresses with verified DNS MX routing |
| `has_paid_ads_pixel` | `INTEGER` | Paid advertising tag detected (`0` or `1`) |
| `hubspot_disjointed_stack` | `INTEGER` | HubSpot split-stack indicator (`0` or `1`) |
| `linkedin_company` | `TEXT` | Public LinkedIn company page URL |
| `final_url` | `TEXT` | Final URL observed after redirects |
| `ref_subnets` | `INTEGER` | Majestic referring subnets |
| `mx_email` | `TEXT` | Public same-domain role address with DNS MX routing |

---

## Read-Only MCP Server Quickstart

StackCSV exposes a free, zero-auth Streamable HTTP MCP server (`protocol 2025-03-26`) at `https://stackcsv.com/mcp` with three read-only tools:

- `lookup_domain` (`{"domain": "mapbox.com"}`) — Look up observed technology signals for a domain in the top-2,500 preview index.
- `count_segment` (`{"segment": "companies-using-hubspot"}`) — Return full-crawl company counts and signal coverage for any segment name or slug.
- `list_techs` (`{}`) — List all 19 single-technology packs and 15 combination lists.

### cURL Example (JSON-RPC 2.0)

```sh
curl -sS https://stackcsv.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup_domain","arguments":{"domain":"mapbox.com"}}}'
```

### MCP Client Configuration (Cursor / HTTP Clients)

```json
{
  "mcpServers": {
    "stackcsv": {
      "url": "https://stackcsv.com/mcp"
    }
  }
}
```

---

## Data Compliance & Attribution

- Built strictly from public HTTP responses, DNS MX checks, and the [Majestic Million](https://majestic.com/reports/majestic-million) seed list (distributed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)).
- Zero personal named emails (`first.last@`) or personal phone numbers are included in public samples or paid exports.
- Documentation and configuration examples in this repository are MIT-licensed; sample CSV rows carry Majestic Million attribution.
- Questions or support: `hello@stackcsv.com` ([About StackCSV](https://stackcsv.com/about)).
