# Land Market

Cities can hand land to one another for money instead of for blood: a plot is offered at a fixed
price or put up for timed bidding, and the winner receives the plot. The same mechanism sells off a bankrupt city.

Both features are **off by default** — they redraw borders without a war, so a host opts in
deliberately. Auctions additionally need a real economy mod: with the built-in no-op money provider
every city has an infinite balance, escrow means nothing and any bid would win.

## Selling a plot

Stand on a plot your city owns and offer it:

```
/plot citysell <price> [audience] [cityName]     fixed price
/plot auction <startPrice> <hours> [increment] [buyout] [audience] [cityName]
```

- **Audience** — `everyone`, `nonhostile` (nobody you are in a conflict with), `allies`, or `city`
  followed by a city name. Omitted, it is **`allies`**: a forgotten argument never widens the offer.
  A city with no alliance that leaves it at `allies` is warned — nobody would see the lot.
- **Buyout** — an auction lot with a buyout price is taken instantly by whoever pays it.
- **Increment** — the smallest step between two bids (`AUCTION_MIN_INCREMENT` when not named).

Withdraw a lot with `/plot citynfs` or `/plot auctioncancel`. **Once a bid has been placed the lot
cannot be withdrawn** — nor sold to a citizen, put into a plots group, unclaimed, or retyped around
the auction.

A plot carrying a prison, a summon point or a temple can still be sold, but the seller is warned
first: those installations go with it.

## Buying

```
/plot citybuy [plotX plotZ] [expectedPrice]
/plot bid <amount> [plotX plotZ]
```

By default the buyer's mayor has to **stand on the plot**, which keeps distant land from being
bought sight unseen; `CITY_PLOT_TRADE_REMOTE_BUY` allows buying and bidding from the market tab.
`expectedPrice` is a safety net: the deal is refused if the seller changed the price meanwhile.

Bids are held in **escrow** on a per-lot account, not taken from the treasury on trust. An outbid
city gets its money back at once; when the lot closes, the seller is paid exactly the winning bid
and anything left over is swept aside rather than burnt.

A bid placed in the last `AUCTION_EXTEND_WINDOW_SECONDS` (5 minutes by default) pushes the end of
the auction back by the same amount, so a lot cannot be won by a single bid in the final second.

Bought land arrives under the **buyer's** permissions, not the seller's — otherwise a plot could be
sold wide open as a doorway before a war.

## In the GUI

The **City** page has a price-tag button that opens **Land market** — the fixed-price offers your
city may take. From there you reach **Bids** (running auctions) and **Past deals** (closed ones).
The **Plot** page shows the lot the plot you stand on is part of, with the buttons to put it up,
withdraw it, buy it or bid. `CITY_PLOT_TRADE_GUI` hides the browser for hosts who want deals
arranged in chat; the commands keep working.

## Bankruptcy

When a city's debt passes `CITY_MAX_DEBT`, `CITY_BANKRUPTCY_MODE` decides what happens:

| Mode | What happens |
|------|--------------|
| `off` | The city is demolished outright, as before |
| `plots` | Its land is auctioned lot by lot so neighbours can take it, and the proceeds pay the debt |
| `whole_city` | The whole settlement goes up as a single lot and the winner absorbs it |

The fire sale runs for `CITY_BANKRUPTCY_GRACE_DAYS`; a city that still has not paid is demolished
after all. Lots start at `CITY_BANKRUPTCY_START_PRICE_FACTOR` × the plot claim price, and the
bidding decides the rest. Whatever is left after the debt is paid is **divided among the citizens**
of the bankrupt city. A city at war is not sold off while the war lasts — its land could not change
hands anyway — so the demolition simply waits.

Anything but `off` needs auctions enabled.

## Server settings

All of these can be edited live with `/cadmin setcfg <key> <value>`:

| Key | Default | Meaning |
|-----|---------|---------|
| `city_plot_trade_enabled` | `false` | Cities may sell plots to each other at all |
| `city_plot_trade_gui` | `true` | Show the market tab in the player window |
| `city_plot_trade_remote_buy` | `false` | Buy without standing on the plot |
| `city_plot_trade_require_adjacency` | `false` | Bought plot must touch the buyer's territory |
| `city_plot_trade_history_shown` | `50` | Past deals kept on screen |
| `city_plot_auction_enabled` | `false` | Timed bidding on top of fixed prices |
| `auction_min_hours` | `1` | Shortest lot |
| `auction_max_hours` | `168` | Longest lot |
| `auction_default_hours` | `24` | Duration the GUI opens a lot with |
| `auction_min_increment` | `1` | Smallest step between bids |
| `auction_extend_window_seconds` | `300` | Anti-sniping window |
| `city_bankruptcy_mode` | `off` | `off`, `plots` or `whole_city` |
| `city_bankruptcy_grace_days` | `3` | How long the fire sale runs |
| `city_bankruptcy_start_price_factor` | `1.0` | Starting price of a forced lot, × plot claim price |

## Permissions

| Permission | Meaning |
|------------|---------|
| `CITY_SELL_PLOT_TO_CITY` | Put the city's land up for sale or auction, and withdraw it |
| `CITY_BUY_PLOT_FROM_CITY` | Buy land from another city and place bids |

Both are mayor-level by default. On a server that existed before this feature they are not added to
an existing `MAYOR` group automatically — see [Permissions & Ranks](Permissions-and-Ranks).
