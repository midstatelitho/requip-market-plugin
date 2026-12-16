# Requip Market

Search [used production machinery](https://requipmarket.com/browse) by make, model or keyword. Buyers can compare listings and find manuals. Sellers can check the number of comparable machines with published asking prices before drafting an ad.

## Connect

Use this folder as an Agent Plugin or add the following remote MCP server using Streamable HTTP. No account, API key, custom headers or local process are required.

```text
https://requipmarket.com/api/agents/v1/mcp
```

For Claude Code, run `claude mcp add --transport http requip-directory https://requipmarket.com/api/agents/v1/mcp`. For Codex, run `codex mcp add requip-directory --url https://requipmarket.com/api/agents/v1/mcp`. In a client that supports Agent Plugins, the included skill also guides comparisons and listing drafts.

## Try it

- Find used paper cutters and compare asking prices and locations.
- I want to sell a Horizon folder. How many Horizon machines have public asking prices?
- Find a Haas lathe manual and link to its public page.

## What the connection can do

| Tool | Result |
| --- | --- |
| `search_listings` | Approved active machines, with pagination |
| `get_listing` | Details and availability by public ID or slug |
| `get_asking_range` | Sample size and asking-price statistics for a category, make or model |
| `get_market_snapshot` | Inventory counts and market-wide price statistics |
| `search_manuals` | Public manual records and links |
| `get_glossary_term` | Equipment terminology and a source link |

The directory sends tool arguments such as keywords, makes, models and public IDs to Requip Market. Keep private contact and payment details out of searches. All tools are read-only. They have no access to private messages or accounts. Asking prices do not establish realized sale prices. Open a listing to inquire or [start a seller listing](https://requipmarket.com/sell) on the website.

[API guide](https://requipmarket.com/for-agents) · [Support](https://requipmarket.com/contact) · [Privacy](https://requipmarket.com/privacy) · [Terms](https://requipmarket.com/terms)

## License

The plugin files in this repository are available under the [MIT License](LICENSE). The license does not cover the hosted service or catalog data.
