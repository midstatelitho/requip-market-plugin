# Requip Market

Search [used production machinery](https://requipmarket.com/browse) by make, model or keyword. Buyers can compare listings, find manuals, message sellers and make offers. Sellers can check comparable asking prices, list machines with photos and answer buyers.

## Connect

The plugin adds two remote MCP servers using Streamable HTTP.

| Server | URL | Sign-in |
| --- | --- | --- |
| `requip-market` (public directory) | `https://requipmarket.com/api/agents/v1/mcp` | None |
| `requip-market-account` (buy and sell) | `https://requipmarket.com/mcp` | Your Requip Market account, through OAuth |

The directory works with no account. The account server asks you to sign in once and choose what the agent may do (read, or read and write). Clients that can't open a browser can send a personal API key from Account Settings as `Authorization: Bearer rm_…`.

For Claude Code, run `claude mcp add --transport http requip-market-account https://requipmarket.com/mcp`, then `/mcp` to sign in. For Codex, run `codex mcp add requip-market-account --url https://requipmarket.com/mcp`, then `codex mcp login requip-market-account`. For Grok, run `grok mcp add --transport http requip-market-account https://requipmarket.com/mcp`. The included skills guide comparisons, listing drafts, inquiries and offers.

## Try it

- Find used paper cutters and compare asking prices and locations.
- I want to sell a Horizon folder. How many Horizon machines have public asking prices?
- Find a Haas lathe manual and link to its public page.
- Offer $18,000 on that Polar cutter, buyer arranges rigging, and tell me when the seller answers.
- List my 2014 Baum folder at $8,500 with these photos and submit it for review.

## What the connection can do

| Tool | Result |
| --- | --- |
| `search_listings` | Approved active machines, with pagination |
| `get_listing` | Details and availability by public ID or slug |
| `get_asking_range` | Sample size and asking-price statistics for a category, make or model |
| `get_market_snapshot` | Inventory counts and market-wide price statistics |
| `search_manuals` | Public manual records and links |
| `get_glossary_term` | Equipment terminology and a source link |

The directory tools are read-only and have no access to private messages or accounts.

The account server acts as the signed-in member. Main buy and sell tools:

| Tool | Result |
| --- | --- |
| `get_seller_profile` | A seller's public profile and all their live listings |
| `message_seller`, `send_inquiry` | Ask a seller about a machine |
| `make_offer` | Send a non-binding offer with price, terms and an open-until date |
| `read_conversation`, `list_my_sent_inquiries` | Follow the seller's answers |
| `create_listing`, `update_my_listing` | Draft and edit your own listing |
| `add_listing_photo`, `remove_listing_photo` | Manage photos (location data is removed) |
| `submit_listing_for_review`, `set_my_listing_sold` | Publish through moderation and close out a sale |
| `list_my_inquiries`, `reply_to_inquiry`, `send_message` | Answer buyers |
| `report_content`, `block_member` | Report spam or scams and block a member |

Offers are messages, not payments. Requip Market takes no payment between members; buyer and seller arrange payment and pickup themselves. Never share card or bank details through these tools. Messages and listings are visible to other members and go through moderation. Asking prices do not establish realized sale prices.

[API guide](https://requipmarket.com/for-agents) · [Support](https://requipmarket.com/contact) · [Privacy](https://requipmarket.com/privacy) · [Terms](https://requipmarket.com/terms)

## License

The plugin files in this repository are available under the [MIT License](LICENSE). The license does not cover the hosted service or catalog data.
