# ZalTrack

![ZalTrack](./assets/logo.png)

ZalTrack tracks Zalando prices for you. Search Zalando or paste the link of a Zalando item to add it to your watchlist, and ZalTrack checks its price on a schedule, keeps every price as history and emails you when it drops, reaches your target or is back in stock. Each color is tracked on its own, at the price Zalando shows for it: sizes can differ in price. Ask how a price has moved before you buy, or which tracked items got cheaper. It works on Zalando in Germany, France, Italy, Spain and the United Kingdom, with prices in euros or pounds.

## What you need

A ZalTrack account. Sign up for free at [zaltrack.dev](https://www.zaltrack.dev): the free plan tracks up to 50 items, checked daily, with the last 30 days of price history and 200 requests a month from the plugin. The first time you use the plugin, you log in to ZalTrack and allow access.

## Install in OpenClaw

```bash
openclaw plugins install clawhub:@zaltrack/zaltrack
```

The plugin adds the ZalTrack connector and its skill. On first use, sign in to ZalTrack with the **Sign in** button OpenClaw shows in a direct chat, or run `openclaw mcp login zaltrack` while the Gateway runs.

## What you can ask

- "Which items on my watchlist dropped in price?"
- "Is now a good time to buy these sneakers? Check the price history of https://www.zalando.fr/nike-sportswear-air-force-1-07-baskets-basses-white-ni112n022-a11.html."
- "Find the Nike Air Force 1 on zalando.fr and email me when the pair I pick goes under 80 €."
- "Track this Zalando item and email me when it goes under 80 €."
- "What's out of stock on my watchlist?"
- "Pause the items I haven't looked at in a month."

The agent can search Zalando by name and confirm the right item with you before tracking it, or add an item from its Zalando link (an article reference works for an item ZalTrack already knows).

## What's inside

- **ZalTrack connector**: ZalTrack's MCP server at `https://www.zaltrack.dev/api/mcp`. It searches Zalando, manages your watchlist and reads price history.
- **zalando-price-tracking skill**: teaches the agent when to use each tool, which ones spend credits, and to confirm before removing an item.

## Data and privacy

The plugin talks only to ZalTrack's server at `www.zaltrack.dev`. It sends what you ask the agent to look up or change: search keywords, Zalando article references and links, target prices and alert settings. ZalTrack stores your watchlist and its price history in your account; it never sees your Zalando account or your orders. Read the [privacy policy](https://www.zaltrack.dev/privacy-policy) and the [terms](https://www.zaltrack.dev/terms).

Each price check of a tracked item costs 1 credit, and an item checked daily uses about 30 credits a month. Each alert email costs credits too, from 20 on the free plan down to 1 on Business, and the free plan emails alerts for 5 items. The agent tells you before running a tool that spends credits.

## Support

Write to [contact@zaltrack.dev](mailto:contact@zaltrack.dev) or visit [zaltrack.dev/support](https://www.zaltrack.dev/support). Full documentation: [zaltrack.dev/docs](https://www.zaltrack.dev/docs).

ZALANDO® is a registered trademark of Zalando SE. ZalTrack is not affiliated with, endorsed or sponsored by Zalando.
