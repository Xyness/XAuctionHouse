<p align="center">
  <img src="https://celestis.dev/banners/xauctionhouse.png" alt="XAuctionHouse">
</p>

<p align="center">
  <b>An auction house with fixed prices or live auctions, any currency, one market for the whole network.</b>
</p>

<p align="center">
  <a href="https://builtbybit.com/resources/xauctionhouse.103084/"><img src="https://img.shields.io/badge/version-2.1-cc85be?style=flat-square&labelColor=24292f" alt="Version 2.1"></a>
  <img src="https://img.shields.io/badge/Paper-1.21.1%2B-57606a?style=flat-square&labelColor=24292f" alt="Paper 1.21.1+">
  <img src="https://img.shields.io/badge/Folia-supported-57606a?style=flat-square&labelColor=24292f" alt="Folia supported">
  <img src="https://img.shields.io/badge/Java-21%2B-57606a?style=flat-square&labelColor=24292f" alt="Java 21+">
  <a href="https://github.com/Xyness/XCore"><img src="https://img.shields.io/badge/requires-XCore%202.1.1-4fb3a0?style=flat-square&labelColor=24292f" alt="Requires XCore 2.1.1"></a>
</p>

<p align="center">
  <a href="https://builtbybit.com/resources/xauctionhouse.103084/"><b>Get it on BuiltByBit</b></a>&nbsp;&nbsp;&middot;&nbsp;
  <a href="https://celestis.dev/plugins/xauctionhouse/wiki/getting-started">Documentation</a>&nbsp;&nbsp;&middot;&nbsp;
  <a href="https://discord.com/invite/6sRTGprM95">Discord</a>
</p>

<br>

Selling is the easy half. The hard half is the buyer who opens a menu, sees four hundred unsorted items and closes it. XAuctionHouse is built around finding things: categories worked out from the item itself, search by name, price or material, favorites, and a look inside a shulker box before paying for it.

The other half of the job is money, and there it is strict. An item changes hands only once the money is collected, an outbid player is refunded the moment they are beaten, and a seller who was offline when their item sold is paid at their next login, with a word about what went.

<p align="center">
  <a href="#what-it-does">What it does</a>&nbsp;&middot;
  <a href="#quick-start">Quick start</a>&nbsp;&middot;
  <a href="#on-a-network">On a network</a>&nbsp;&middot;
  <a href="#commands-and-permissions">Commands</a>&nbsp;&middot;
  <a href="#configuration">Configuration</a>&nbsp;&middot;
  <a href="#dashboard-and-integrations">Dashboard</a>&nbsp;&middot;
  <a href="#under-the-hood">Under the hood</a>
</p>

<br>

## What it does

### Built for browsing

Eleven categories: All, Equipment, Blocks, Redstone, Resources, Food, Potions, Enchanting, Decoration, Spawners and Other, plus Favorites. A category is computed from the item and never stored, so changing the set migrates nothing: the listings sort themselves again. The rules are ordered rather than guessed. Nearly all of redstone is made of blocks, so redstone is asked about first; brewing ingredients are edible, so potions come before food. Anything you would file differently goes under `categories:` in the config, and lands where you put it.

`/ah search <query> [min] [max] [material]` matches the material, the translated name or a custom name, within a price range. Listings sort by newest or oldest and filter by category or by listing type. Favorites have their own view and drop entries that are gone. A shulker box can be opened with a right click before buying, your own listing included.

What players see does a lot of the work. The buy or bid button turns into a red *Not enough money* or *Inventory full* before anyone clicks. Item names show in each player's own language, in chat and on the boss bar, and hovering one shows its enchantments and durability. Bedrock players get forms in place of the menus.

### Buy now, or bid

Two ways to sell in the same house. A fixed price sells the moment somebody pays it. An auction runs for a set time, between one hour and seven days by default. It shows in the house with an `[AUCTION]` tag, buyers left-click it to open the bid selector, and it settles itself at the end: the highest bidder gets the item, directly or to claim, and the seller is paid minus the tax.

| Mechanic | How an auction behaves |
|---|---|
| **Snipe protection** | A bid in the last five minutes adds five minutes, so the win goes to the highest bidder rather than the fastest clock |
| **Minimum raise** | A flat amount or a percentage of the current bid, whichever is larger |
| **Bid buttons** | `+` and `-` step by amounts that follow the auction's starting bid: 1, 10 and 50 under 100, then 10, 100 and 500 under 1,000, and so on |
| **Outbid** | Refunded the moment they are beaten, not at the end |
| **History** | Each item keeps its bid history |
| **Limit** | Five running auctions per player by default, apart from the fixed-price limit |
| **No bids** | The item goes back to the seller, or is marked expired |

An auction can also carry a buy-it-now price: `/ah auction <starting_bid> <duration> <currency> <buy_it_now_price>`. A buyer takes it with the drop key on the listing (<kbd>Q</kbd>, or <kbd>Ctrl</kbd> + <kbd>Q</kbd>), then the confirmation screen; shift + right-click only adds or removes a favorite. It stops being offered once the bidding has reached that price, and the standing bidder is refunded after the sale is claimed, under the same lock as any other purchase.

> [!NOTE]
> Buy it now ships switched off (`auction.buyout.enabled: false`). It moves money, and money paths deserve a test on your own server before they face your players. While it is off, auctions carry no buy-it-now price.
>
> Its lore line is the `lore-buyout-drop` language key, which replaces `lore-buyout`. A wording you customised there has to be copied across by hand: carried over as it was, the old text would tell players to shift + right-click, which now stars the listing instead of buying it.

### Money that cannot go missing

An item changes hands only once the money is collected: a refused withdrawal aborts the purchase. A purchase goes straight to the buyer's inventory when they are online with room, and otherwise waits in My Purchases, as does an auction win; players are told on join that something is waiting, and a claimed item stays in the history marked as claimed. An offline seller is paid on their next login and told what sold.

Amounts stay within what the currency can hold. A price finer than that is refused: two decimals for a Vault economy, the currency's own `decimals` for an XCore currency. The tax is rounded the same way, so a currency without decimals is taxed in whole numbers. `maximum-price` caps a price, an auction's starting bid and its buy-it-now price.

The tax and who pays it are yours to choose, on fixed-price sales and auctions alike. Under `SELLER` it comes off the payout; under `BUYER` it is added to the bid when the bid is placed. `ah.tax.<name>` gives a rank its own rate, and the lowest rate a player holds wins, so a rank can only ever lower the commission.

```yaml
tax:
  enabled: true
  rate: 0.05          # 5%
  type: SELLER        # SELLER or BUYER
  rates:              # ah.tax.<name>, the lowest rate held wins
    vip: 0.03
    mvp: 0.02
```

The rate is the seller's, read from their permissions; when the seller is offline at the moment the tax is worked out, the flat rate applies. Listings can be priced in any currency of XCore's economy, each shown with its own symbol, and every sale feeds the price history.

<details>
<summary><b>Limits, expiry and housekeeping</b></summary>

<br>

- **Sell limits.** `ah.limit.<N>` sets how many fixed-price listings a player may have at once. The highest one they hold wins, a player with none gets one listing, and `ah.admin` has no limit. Auctions count apart, under `auction.max-active-auctions`.
- **Expiry.** A fixed-price listing lasts `duration` (three days by default), then waits in the seller's Expired tab. `auto-return-expired: true` hands expired items back on join instead.
- **Abandoned listings.** An expired listing nobody reclaims used to stay in memory and be reloaded at every start, for good. After `purge.expired-days` (30) it is handed back to its seller through XCore's mailbox, so they get it on their next login whenever that is, and the row goes. `purge.history-days` (90) sets how long a fully settled sale stays as history. Either window is disabled by setting it to 0.
- **UUID changes.** When XCore recognises a returning player under a new UUID (the server switched between online and offline mode, or moved behind a proxy), their listings, purchases, bids, alerts, favorites and auction-house ban move with them before they are let in.

</details>

### Knowing what things are worth

| You type | What happens |
|---|---|
| `/ah price DIAMOND_SWORD` | Average, lowest, highest and last sale price over the past seven days, from what sold |
| `/ah price` | The same for the item in your hand |
| `/ah alert add ELYTRA 50000` | You are told when an elytra is listed at 50,000 or less, or at your next join if you were offline |
| `/ah buy ELYTRA 50000` | Buys the cheapest one at that price or under, through the usual confirmation |

A favorite watches an item that exists; an alert watches for one that does not yet. Alerts are checked when a listing is created, so they cost nothing until one matches, and each player can hold ten by default. The window behind `/ah price` is `price-history.days`, and the same figures feed a Market page on the dashboard, which ranks materials by volume.

### The server's shop, and the scammer's ban

**Server listings** make the auction house a money sink that looks like a shop. `/ah serverlist <price> [infinite] [currency]` puts the item in your hand on sale with the server as the seller: the buyer pays, nobody is paid, and the money leaves the economy. A `single` listing is consumed on purchase, an `infinite` one stays in stock. They never expire and show the configurable `Server` seller name.

**Auction bans** keep a scammer out of the market without banning them from the server. `/ah ban <player> <duration|def> [reason]` works on offline players too, `def` being permanent, and the duration is required: `/ah ban Steve scam` prints the usage instead of banning for good. Selling, buying, bidding and opening the house are four separate switches, each holding for every way in, Bedrock forms included.

```yaml
bans:
  block-sell: true     # /ah sell and /ah auction
  block-buy: true
  block-bid: true
  block-open: false    # left false, a banned player can still claim what they own
```

`block-open` closes `/ah`, `/ah my`, `/ah cancel`, `/ah search`, `/ah favorites` and `/ah buy`. A banned player's listings are removed on the spot and returned if they are online. `ah.admin` players are exempt by default, and bans sync across servers.

**What may be sold** is checked all the way down. Blocked materials, names and anvil names apply to what an item holds, so an elytra in a bundle inside a shulker box is still an elytra, and more than six levels of nesting is refused. `max-item-size` turns away anything heavier than 32 KB once saved: a shulker box full of written books weighs tens of kilobytes, and it is sent whole to every player who opens the page it sits on. `restricted-materials` works the other way round, with a material only the ranks holding `ah.sell.<material>` may list.

<br>

## Quick start

1. **Install [XCore 2.1.1](https://github.com/Xyness/XCore) and Vault.** XCore is the free framework XAuctionHouse runs on: database, economy, sync, menus, dashboard, and XAuctionHouse 2.1 does not load on an older one. Vault is required, and the economy behind it can be XCore's own, which registers itself with Vault, or any other Vault economy.
2. **Put `XAuctionHouse.jar` in `plugins/`**, next to XCore.
3. **Start the server.** XAuctionHouse writes its configuration, languages and menus to `plugins/XAuctionHouse/` and creates its tables in XCore's database. `/ah` opens the house; edit `config.yml`, then run `/ah reload`.

> [!IMPORTANT]
> Without Vault, XAuctionHouse does not start, and the console says so: *Vault is required but not installed. Disabling the plugin.* With Vault but no economy registered yet, it keeps looking for about a minute, so an economy plugin that loads late is still picked up.

### Upgrading from 1.x

XAuctionHouse used to live inside XCore as an addon. Since 2.0 it is a Paper plugin of its own: stop the server, replace XCore with 2.1.1, put the XAuctionHouse 2.1 jar in `plugins/` and delete the old one from `plugins/XCore/addons/`, then start. On that first start it moves its folder by itself, settings and data included:

> `Moved plugins/XCore/addons/XAuctionHouse/ to plugins/XAuctionHouse/: XAuctionHouse is a plugin since XCore 2.0, and its settings and data come with it.`

The database does not change. Commands keep their names; only the namespaced forms become `/xauctionhouse:ah` and `/xauctionhouse:pah`. On a network, update every server together. The steps in full, the network case and how to roll back are on **[Upgrading to 2.0](https://celestis.dev/plugins/xcore/wiki/upgrading)**.

<br>

## On a network

One house for the whole network. The servers share XCore's database, and with XCore's cross-server sync on (`cross-server.enabled` in XCore's `config.yml`), a listing posted on survival shows up on skyblock, a bid placed on one server refunds the outbid player on another, and a sale or a cancellation reaches every server, over Redis or over the database. Every five minutes each server also holds its listings against the database, so a lost message cannot leave a sold listing on show. Auction bans sync the same way.

> [!NOTE]
> Update every server of the network together. A 2.0 server ignores the sync messages of a 1.x server, and says once which server is behind.

More about the sync: [Cross-server sync](https://celestis.dev/plugins/xauctionhouse/wiki/integrations#cross-server-sync).

<br>

## Commands and permissions

**Players**

| Command | What it does |
|---|---|
| `/ah` | Open the auction house |
| `/ah sell <price> [quantity] [currency]` | List the item in your hand at a fixed price |
| `/ah auction <starting_bid> [duration] [currency]` | Start an auction |
| `/ah my`, `/ah cancel` | Your items: for sale, expired, sold, bought and active bids |
| `/ah search <query> [min] [max] [material]` | Search |
| `/ah price [material]` | Average, lowest, highest and last sale price |
| `/ah buy <material> [max price]` | Buy the cheapest match in the default currency |
| `/ah alert add\|remove\|clear` | Standing alerts; `/ah alert` alone lists them |
| `/ah favorite <item_uuid>` | Toggle a favorite on a listing that is on sale |
| `/ah favorites` | Your favorites |
| `/ah stats` | What you have listed, sold and bought, one total per currency |
| `/ah help` | Help |

**Admins**, all with `ah.admin`

| Command | What it does |
|---|---|
| `/ah stats <player>` | Another player's totals |
| `/pah <player>` | View a player's items |
| `/ah serverlist <price> [infinite] [currency]` | Create a server listing |
| `/ah ban <player> <duration\|def> [reason]` | Ban from the auction house |
| `/ah unban <player>` | Lift the ban |
| `/ah purge-expired` | Hand expired items back to their sellers through the mailbox, then delete them |
| `/ah purge-bought` | Delete the sales that are fully settled: collected, paid and notified |
| `/ah reload` | Reload config, language files and menus |

**Permissions**

| Permission | Grants |
|---|---|
| `ah.admin` | Every admin command and no sell limit; exempt from auction bans while `exempt-admins` is on |
| `ah.admin.remove` | Force-remove a listing with shift + left-click |
| `ah.limit.<N>` | Fixed-price listings allowed at once (one without any) |
| `ah.tax.<name>` | Tax rate for a rank, lowest wins |
| `ah.sell.<material>` | Sell a restricted material |

Without `[currency]`, the default currency is used: `default-currency`, or the primary Vault currency when that is empty. Auction durations are `1h`, `6h`, `12h`, `1d`, `3d` and `7d`, between `auction.min-duration` and `auction.max-duration`, defaulting to `auction.default-duration`.

Extra command names go under `command-aliases`: `command-aliases.ah: [hdv, auctionhouse]` adds `/hdv` and `/auctionhouse`. `ah` and `pah` always work, and aliases ignore case and cover every subcommand. Every command also answers to its namespaced form, `/xauctionhouse:ah`.

<br>

## Configuration

Everything lives in `plugins/XAuctionHouse/config.yml`, and `/ah reload` applies a change.

<details>
<summary><b>The main settings, with their defaults</b></summary>

<br>

```yaml
# Extra names for /ah and /pah
command-aliases:
  ah:
    - auctionhouse
  pah: []

duration: 3d              # how long a fixed-price listing lasts
maximum-price: 1000000000 # also caps an auction's starting bid and buy-it-now price
default-currency: ""      # empty = primary Vault currency

tax:
  enabled: true
  rate: 0.05              # 5%
  type: SELLER            # SELLER or BUYER
  rates:                  # ah.tax.<name>, the lowest rate held wins
    vip: 0.03
    mvp: 0.02

auction:
  enabled: true
  default-duration: 1d
  min-duration: 1h
  max-duration: 7d
  min-starting-bid: 1
  min-bid-increment: 1.0
  min-bid-increment-percent: 0    # fraction of the current bid (0.05 = 5%); the larger of the two applies
  max-active-auctions: 5
  buyout:
    enabled: false
  snipe-protection:
    enabled: true
    threshold: 5m
    extension: 5m
  # Button amounts, by the auction's starting bid
  bid-increments:
    - threshold: 100
      values: [1, 10, 50]
    - threshold: 1000
      values: [10, 100, 500]
    - threshold: 10000
      values: [100, 1000, 5000]
    - threshold: -1          # fallback
      values: [1000, 10000, 50000]

blocked-materials: [ELYTRA]  # case does not matter, as in restricted-materials
blocked-names: [fuck]
blocked-anvil-names: [fuck]
restricted-materials: []  # listing one needs ah.sell.<material>
max-item-size: 32768      # bytes once saved, 49000 at most; heavier items are refused

categories:               # put any material in the category you want
  SPAWNERS: [SPAWNER]
  EQUIPMENT: [ELYTRA, TOTEM_OF_UNDYING]

announcements:
  sales: true
  auctions: true
  bids: true
  wins: true
  type: BOSSBAR           # CHAT, ACTION_BAR, TITLE, SUBTITLE, BOSSBAR

auto-return-expired: false

favorites:
  enabled: true           # false hides favorites everywhere

alerts:
  enabled: true
  max-per-player: 10

price-history:
  days: 7                 # how far back /ah price and the dashboard look

purge:
  expired-days: 30        # unreclaimed listings go back to their seller, 0 = off
  history-days: 90        # settled sales kept as history, 0 = off

discord-sales:
  enabled: false
  webhook-url: ""          # or in secrets.yml, see below
discord-admin:
  enabled: false
  webhook-url: ""

bans:
  default-reason: "Scam"
  exempt-admins: true            # ah.admin players cannot be banned
  cancel-listings-on-ban: true
  block-sell: true               # /ah sell and /ah auction
  block-buy: true
  block-bid: true
  block-open: false

server-listings:
  enabled: true
  display-name: "Server"
```

</details>

<details>
<summary><b>Menus</b></summary>

<br>

Seven screens, each in its own file in `plugins/XAuctionHouse/guis/`. The four browsing screens share one implementation, load their listings off the main thread on every open and every page turn, and redraw in place when a sort or a filter changes.

| File | Screen |
|---|---|
| `auction.yml` | Main browse (TimeSort, CategorySort, ListingTypeFilter, BackPage, MyItems, NextPage, Search) |
| `my_items.yml` | A player's items (TimeSort, CategorySort, Filter, BackPage, BackToAH, NextPage) |
| `confirm.yml` | Purchase confirmation (Confirm, Cancel) |
| `search.yml` | Search results, plus ClearSearch |
| `player_auction.yml` | Admin view of a player |
| `viewer.yml` | Shulker viewer |
| `bid_amount.yml` | Bid selector, whose Confirm button is the bid's confirmation (Plus1/10/100, Minus1/10/100, Display, Back, Confirm) |

Items accept `material`, `target-title`, `target-lore`, `target-button-on` and `off`, `permission`, `sound`, `custom_model_data_value`, `item_model_key` and `actions`.

</details>

### Keeping secrets out of config.yml

A webhook address lets whoever holds it post in the channel, and `config.yml` gets pasted into support threads, shown by the dashboard's configuration editor and copied from server to server. Both addresses can live in `secrets.yml` instead, next to it in `plugins/XAuctionHouse/`, under the same keys:

```yaml
discord-sales:
  webhook-url: "https://discord.com/api/webhooks/..."
discord-admin:
  webhook-url: "https://discord.com/api/webhooks/..."
```

A non-empty value in `secrets.yml` wins over `config.yml`; leave `webhook-url` empty there, and keep `enabled` in `config.yml`. The plugin only reads `secrets.yml`: it never creates or rewrites it, and never copies its values into `config.yml`. Without the file, everything is read from `config.yml` as before. `/ah reload` picks up a change.

Every key, explained: [Configuration](https://celestis.dev/plugins/xauctionhouse/wiki/configuration#config-overview).

<br>

## Dashboard and integrations

### Web dashboard

XAuctionHouse adds its pages to XCore's dashboard: listings, expired items, sales, statistics, a Market page, a Bans page and the editor of its `config.yml`. A player's listings, sales and purchases show on their dashboard profile. Cancelling a listing from the browser removes it from the in-game menu at once. A ban from the dashboard carries the name of the admin signed in, spares online and offline staff under `exempt-admins`, tells the player and reaches the Discord admin webhook.

<details>
<summary><b>Dashboard permissions</b></summary>

<br>

None of these nodes is registered, so they all default to op: ops keep everything.

- **Reading.** Every page needs `xcore.dashboard.xauctionhouse`. A player's auction data (the profile card and its history) needs `ah.admin` and `xcore.dashboard.players` as well.
- **Acting.** Cancelling a listing needs `ah.admin.remove` or `ah.admin`; clearing expired items, banning and unbanning need `ah.admin`, like the commands.
- **Saving the configuration** needs `xcore.dashboard.config`, `xcore.dashboard.config.save` and `ah.admin`. Saving a configuration is trusted like the console, and every save is logged with its author. Secrets are shown as `<hidden>`; saving `<hidden>` unchanged keeps the stored value.

Every node of the dashboard: [Dashboard roles](https://celestis.dev/plugins/xcore/wiki/configuration#dashboard-roles).

</details>

<details>
<summary><b>Web API</b></summary>

<br>

Base path `/api/xauctionhouse`.

| Endpoint | Returns |
|---|---|
| `GET /listings` | Active listings, with currency, type and bid info |
| `GET /sales` | Recent sales |
| `GET /stats` | Aggregate statistics |
| `GET /player/{name}` | A player's listings, sales and purchases, a page at a time (`page`, `limit`) |
| `POST /expired/clear` | Hands expired items back to their sellers and removes them, 500 per call (`{player}` for one player) |
| `GET /bans` | Auction-house bans |
| `POST /bans/add` | Ban (`{player, duration, reason}`, `def` = permanent, an invalid duration is refused), under the admin's name, with the same exemptions and notifications as `/ah ban` |
| `POST /bans/remove` | Unban (`{player}`) |

Every route follows the permissions above. The complete reference: [Web Dashboard API](https://celestis.dev/plugins/xauctionhouse/wiki/integrations#web-api).

</details>

### Discord

Two webhooks. `discord-sales` posts the public side: listings, auctions, purchases, bids, auction wins and server sales. `discord-admin` is a full audit trail, every player and admin action from a withdrawal to a purge. Both are sent through XCore, up to ten embeds per request, so a busy market delays notifications rather than losing them.

### PlaceholderAPI

| Placeholder | Returns |
|---|---|
| `%xauctionhouse_sell_limit%` | Listings allowed |
| `%xauctionhouse_sell_count%` | Active listings |
| `%xauctionhouse_expired_count%` | Expired items |
| `%xauctionhouse_active_auctions%` | Running auctions |
| `%xauctionhouse_active_bids%` | Items where the player holds the highest bid |

<br>

## Under the hood

**Languages.** `lang/<code>.yml`, following XCore's `language` setting. English and French are bundled; a language the plugin does not ship falls back to English. New keys are added at startup, and existing values are never overwritten. Bedrock forms take their texts from the `bedrock-*` keys, so they follow the server language too.

<details>
<summary><b>Database tables</b></summary>

<br>

| Table | Contents |
|---|---|
| `xauctionhouse` | Listings |
| `xauctionhouse_bids` | Bid history |
| `xauctionhouse_favorites` | Favorites |
| `xauctionhouse_price_history` | Sale prices |
| `xauctionhouse_bans` | Auction-house bans |

On MySQL the `item` column of `xauctionhouse` is `MEDIUMTEXT`; an older table is converted once, at startup.

</details>

<br>

## Support

Questions, bug reports and ideas go to the [Discord](https://discord.com/invite/6sRTGprM95). Every command, setting and screen is documented on [celestis.dev](https://celestis.dev/plugins/xauctionhouse/wiki/getting-started).

<p align="center">
  <sub>XAuctionHouse is part of the XCore family, with <a href="https://celestis.dev/plugins/xbans">XBans</a>, <a href="https://celestis.dev/plugins/xlogin">XLogin</a>, <a href="https://celestis.dev/plugins/xantilag">XAntiLag</a>, <a href="https://celestis.dev/plugins/xshop">XShop</a> and <a href="https://celestis.dev/plugins/xpass">XPass</a>. Made by <a href="https://github.com/Xyness">Xyness</a>.</sub>
</p>
