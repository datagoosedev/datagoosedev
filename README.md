# Data Goose

**Data Goose** builds hosted Streamable-HTTP Model Context Protocol (`MCP`) servers for primary public records, regulatory filings, procurement notices, and market data on [Apify](https://apify.com/data-goose).

## Hosted Streamable-HTTP MCP Servers (`io.github.datagoosedev/*`)

All servers expose stateless JSON-RPC 2.0 Streamable-HTTP endpoints and typed schemas documented in **[datagoose-mcp-docs](https://github.com/datagoosedev/datagoose-mcp-docs)**:

- **SEC EDGAR Form D & Insider Filings MCP** — Structured Form D private placements and Form 4 insider transactions directly from SEC EDGAR.
- **UK Companies House Filings & Officers MCP** — Company profiles, PSC beneficial ownership, officers, and filing histories.
- **US Federal Procurement & Grants MCP** — SAM.gov contract opportunities and Grants.gov federal funding notices.
- **UK Public Tenders (`OCDS`) MCP** — Find a Tender and Contracts Finder notices normalized to the Open Contracting Data Standard.
- **Prediction Markets (`Polymarket` & `Kalshi`) MCP** — Live event contract probabilities, orderbook implied odds, and resolution rules.
- **Substack Markdown RAG MCP** — Clean Markdown extraction and feed indexing for Substack publications.
- **Wayback Machine Archive Diff MCP** — Historical snapshot retrieval and text diffs via the Internet Archive CDX & Wayback APIs.

## Documentation & Schemas

- **Schemas & Client Configuration:** [datagoosedev/datagoose-mcp-docs](https://github.com/datagoosedev/datagoose-mcp-docs)
- **Apify Publisher Profile:** https://apify.com/data-goose
