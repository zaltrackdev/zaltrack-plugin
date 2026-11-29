---
name: zalando-price-tracking
description: Track Zalando prices with ZalTrack. Use only for items sold on Zalando, when the user wants to find an item on Zalando, follow an item's price, judge whether a price is good, see what dropped on their ZalTrack watchlist, or set a target price or a drop alert.
---

# Track Zalando prices with ZalTrack

ZalTrack checks the price of each item on the user's watchlist on a schedule (daily on the free plan, down to every 5 minutes on paid plans), keeps every check as price history (the free plan reads its last 30 days and makes 200 requests a month: `get_account` says how many are left) and emails the user when a price drops, reaches their target or the item is back in stock. It covers Zalando in Germany (`de`), France (`fr`), Italy (`it`) and Spain (`es`), in euros, and the United Kingdom (`co.uk`), in pounds.

ZalTrack's tools cover Zalando items and the ZalTrack watchlist only. When other price trackers are connected too and the user asks about "my watchlist" without saying which, ask which one, or answer for each by name.

## Track an item

1. If the user names an item without its link, call `search_zalando` with a few keywords (and `marketplace` when it isn't the user's default country site). It costs no credit but can take up to 30 seconds. Show the matching results with their name and price, and confirm the right one with the user before tracking it.
2. Otherwise, ZalTrack adds items from the link of a Zalando article page, like `https://www.zalando.fr/nike-sportswear-air-force-1-07-baskets-basses-white-ni112n022-a11.html`. The article reference at the end of the link, before `.html` (`NI112N022-A11`: nine letters and digits, a dash and three more), works only for an article ZalTrack already knows, such as a search result; otherwise tracking fails with `invalid_product`, and you ask the user for the link or search for the item.
3. One article is one color, and its sizes can have different prices: ZalTrack follows the price Zalando shows for the article (the cheapest size in stock when it shows none), and the article counts as in stock while any size is. It doesn't follow a single size. To follow another color, track its own link.
4. Call `track_product` with the Zalando link (its country site sets the marketplace), or with the `article_id` of a search result or a known reference, plus `marketplace` when it's on another country site than the user's default. It checks the price right away and returns it. Set `target_price` or `interval_minutes` only when the user asks for them.
5. If `last_error` is `product_not_found` and `found_on` lists other marketplaces, tell the user where the item is sold and offer to track it there.

## Answer questions about prices

- "Is this a good price?" or "how has it moved?": call `get_article_history`. It uses no credit and works on any reference, tracked or not, but only has prices for items someone tracked. Compare the latest price with the lowest, highest and average price of the period.
- For a tracked item, `get_price_history` returns every check of that item.
- Questions about the whole watchlist: call `list_products` with `filter` set to `drops` (what got cheaper), `target` (what reached its target), `out_of_stock` or `attention` (anything wrong).

Prices are in the marketplace's currency. A `null` price means the item wasn't for sale at that check. Never invent a price that isn't in a tool's result.

## Credits and changes

Each scheduled price check costs 1 credit, and so does `check_product`. Say so before calling a tool that spends credits. `get_account` shows the plan and the remaining credits. When credits run out, tell the user they can see the plans at https://www.zaltrack.dev/pricing.

Each alert email (a drop, a target price reached or back in stock) costs credits too: 20 on the free plan, 10 with credit packs, 10 on Starter, 3 on Pro and 1 on Business; without enough credits, it isn't sent. On the free plan, alerts email only for the first 5 items with an alert set; the others stay tracked without emails (`alerts_paused: true`). Say so when you set a target price or a drop alert.

`untrack_product` removes an item and its price history: ask the user to confirm first. Use `update_product` to change a target price, drop alerts, the check interval or to pause an item.

When a tool fails, its text ends with the error code in parentheses, such as `(product_limit)`. Explain the error in plain words.
