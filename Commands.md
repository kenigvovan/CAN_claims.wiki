# Commands Reference

Complete list of all commands in CAN Claims. Commands use `/` prefix.

## Chat Commands

| Command | Description |
|---------|-------------|
| `/gc` | Switch to Global chat |
| `/cc` | Switch to City chat |
| `/lc` | Switch to Local chat (100 block range) |

## Citizen Commands (`/citizen` or `/ci`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/ci info` | `<player>` | View player information |
| `/ci prices` | - | List all costs and prices |
| `/ci nextdaytimer` | - | Time until next mod day (alias: `ndt`) |
| `/ci invitelist` | - | List your pending city invitations |
| `/ci friend info` | - | Show your friends list |
| `/ci friend add` | `<player>` | Add a friend |
| `/ci friend remove` | `<player>` | Remove a friend |

## Agreement Commands

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/agree` | - | Accept all pending agreements |
| `/accept` | `[cityName]` | Accept a city invitation |
| `/deny` | `[cityName]` | Deny a city invitation |
| `/plotsgroupaccept` | `<city> <group>` | Accept plots group invitation |
| `/plotsgroupleave` | `<city> <group>` | Leave a plots group |

## Village Commands (`/village` or `/v`)

See [Villages](Villages) for what a village is and how it differs from a city.

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/v create` | `<name>` | Found a village (alias: `new`) |
| `/v info` | - | Your village, including its daily raid window |
| `/v upgrade` | - | Turn the village into a full city |
| `/v abandon` | - | Dissolve the village |

Everything else — claiming plots, inviting people, settings — uses the ordinary `/city` commands,
minus the features a village does not have.

## City Commands (`/city` or `/c`)

### General

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c create` | `<name>` | Create a new city (alias: `new`) |
| `/c delete` | - | Delete your city |
| `/c list` | - | List all cities |
| `/c here` | - | City info at current plot |
| `/c info` | `<city>` | Detailed city info |
| `/c join` | - | Join an open city |
| `/c leave` | - | Leave your city |
| `/c claim` | - | Claim current plot for city |
| `/c unclaim` | - | Unclaim current city plot |
| `/c extraplot` | - | Buy an extra plot |
| `/c outpost` | - | Buy an outpost plot |
| `/c invite` | `<player>` | Invite player to city |
| `/c uninvite` | `<player>` | Cancel invitation |
| `/c kick` | `<player>` | Kick player from city |
| `/c inviteaccept` | `<alliance>` | Accept alliance invitation |
| `/c invitesent` | `[page]` | List sent invitations |

### City Settings (`/c set`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c set name` | `<name>` | Rename city |
| `/c set open` | `on/off` | Toggle open/closed |
| `/c set mayor` | `<player>` | Transfer mayor role |
| `/c set fee` | `<amount>` | Set citizen fee |
| `/c set pvp` | `on/off` | Toggle PvP |
| `/c set fire` | `on/off` | Toggle fire spread |
| `/c set blast` | `on/off` | Toggle explosions |
| `/c set color` | `<color>` | Set city color |
| `/c set colorint` | `<int>` | Set city color (integer) |
| `/c set title` | `<player> <title>` | Set citizen title |
| `/c set invmsg` | `[message]` | Set invitation message |
| `/c set permissions` | `<group> <perm> <on/off>` | Set default permissions (alias: `p`) |
| `/c set emblem` | `[layers]` | Set the coat of arms, e.g. `color_red;cross_white`; empty clears it |
| `/c set boatshare` | `personal\|city\|alliance` | Who may use the boat you are looking at |
| `/c set respawn` | `nearest\|home\|camp` | Where you reappear after death |
| `/c set info` | - | View city settings |

### Ranks (`/c rank`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c rank create` | `<name>` | Create custom rank |
| `/c rank delete` | `<name>` | Delete rank |
| `/c rank add` | `<rank> <player>` | Assign rank to player |
| `/c rank remove` | `[rank] [player]` | Remove rank from player |
| `/c rank addperm` | `<rank> <perms>` | Add permission to rank |
| `/c rank removeperm` | `<rank> <perms>` | Remove permission from rank |
| `/c rank list` | `[player]` | List ranks |

### Prison (`/c prison`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c prison list` | - | List prison cells |
| `/c prison addcell` | `<x> <y> <z>` | Add a prison cell |
| `/c prison removecell` | `<number>` | Remove cell by number |
| `/c prison cremovecell` | `<x> <y> <z>` | Remove cell by coordinates |

### Criminals (`/c criminal`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c criminal list` | - | List criminals |
| `/c criminal add` | `<player>` | Mark as criminal |
| `/c criminal remove` | `<player>` | Remove criminal status |

### Summon (`/c summon`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c summon list` | - | List summon points |
| `/c summon set point` | - | Set summon at current location |
| `/c summon set name` | `<name>` | Name the summon point |
| `/c summon set cname` | `[x y z] <name>` | Name summon by coordinates |
| `/c summon use` | `<name>` | Teleport to summon point |

### Plot Groups (`/c plotsgroup` or `/c pg`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c pg create` | `<name>` | Create plot group |
| `/c pg delete` | `<name>` | Delete plot group |
| `/c pg list` | - | List plot groups |
| `/c pg listplayers` | `<name>` | List group members |
| `/c pg add` | `<group> <player>` | Add player to group |
| `/c pg unadd` | `<group> <player>` | Remove player from group |
| `/c pg kick` | `<group> <player>` | Kick player from group |
| `/c pg plotadd` | `<group>` | Add current plot to group |
| `/c pg plotremove` | `<group>` | Remove current plot from group |
| `/c pg set pvp` | `on/off` | Set group PvP |
| `/c pg set fire` | `on/off` | Set group fire spread |
| `/c pg set blast` | `on/off` | Set group blast |
| `/c pg set fee` | `<group> <amount>` | Daily fee the members pay. A raise waits for them to accept it |
| `/c pg set permissions` | `...` | Set group permissions (alias: `p`) |
| `/c pg acceptfee` | `<group>` | Agree to an announced fee raise of a group you are in |

A raise is only ever announced: everyone keeps paying the old rate for a waiting period, and when it
is over the members who accepted move to the new fee and the rest leave the group. See
[Economy](Economy#plots-group-fees). In the GUI the button sits on the group's own page — open the
group from the plot groups list.

### War (`/c war`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c war declare` | `<target>` | Declare war (alias: `d`) |
| `/c war revoke` | `<target>` | Revoke declaration (alias: `r`) |
| `/c war accept` | `<target>` | Accept war (alias: `a`) |
| `/c war deny` | `<target>` | Deny war |
| `/c war offerstop` | `<target>` | Offer peace |
| `/c war acceptstop` | `<target>` | Accept peace |
| `/c war denystop` | `<target>` | Deny peace offer |
| `/c war offerpeace` | `<target> none\|reparations <amount>\|vassalage\|cession` | Offer peace with terms (cession: stand on the plot) |
| `/c war cb` | - | List whom you hold a casus belli against |
| `/c war vassals` | - | Show your overlord and your vassals |
| `/c war rebel` | - | Break free from your overlord |

#### Camps and bounties

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c war claimcamp` | - | Claim a war camp on the free plot you stand on |
| `/c war unclaimcamp` | - | Remove the camp you stand on |
| `/c war camptp` | - | Teleport to your city's war camp (channelled) |
| `/c war bounty place` | `<player> <amount>` | Put a bounty on a player's head |
| `/c war bounty cancel` | `<player>` | Withdraw your own bounty and get it refunded |
| `/c war bounty list` | `<player>` | Show the bounty standing on a player |

#### Non-aggression pacts (`/c war nap`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c war nap offer` | `<target> [days]` | Offer a pact (default 14 days) |
| `/c war nap accept` | `<target>` | Accept a pact offer |
| `/c war nap deny` | `<target>` | Deny a pact offer |
| `/c war nap list` | - | List your active pacts |
| `/c war nap break` | `<target>` | Break a pact early (penalty + casus belli for them) |

#### Ultimatums (`/c war ultimatum`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/c war ultimatum offer` | `<target> money <amount>` / `<target> plot` | Demand money, or the plot you stand on |
| `/c war ultimatum accept` | `<target>` | Comply |
| `/c war ultimatum deny` | `<target>` | Refuse (grants them a justified war) |
| `/c war ultimatum list` | - | Justifications you hold from refused ultimatums |

## Plot Commands (`/plot`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/plot here` | - | View current plot info |
| `/plot borders` | `on/off` | Toggle plot border display |
| `/plot claim` | - | Claim plot (personal) |
| `/plot unclaim` | - | Unclaim plot |
| `/plot fs` | `[price]` | Set plot for sale (alias: `forsale`) |
| `/plot nfs` | - | Remove from sale (alias: `notforsale`) |
| `/plot innerclaim` | - | Manage inner claims (taverns) |
| `/plot plotmsgs` | `0-3` | Message display mode |
| `/plot set permissions` | `<group> <perm> <on/off>` | Set permissions (alias: `p`) |
| `/plot set pvp` | `on/off` | Toggle PvP |
| `/plot set fire` | `on/off` | Toggle fire spread |
| `/plot set blast` | `on/off` | Toggle explosions |
| `/plot set name` | `<name>` | Set plot name |
| `/plot set fee` | `<amount>` | Set plot fee |
| `/plot set type` | `<type>` | Set plot type |

**Plot types:** `default`, `farm`, `temple`, `summon`, `embassy`, `tavern`, `tournament`, `camp`, `prison`

### Land Market (city to city)

Selling a plot to another **city** — the land changes hands together with the ground it stands on.
Off by default (`CITY_PLOT_TRADE_ENABLED`); auctions need `CITY_PLOT_AUCTION_ENABLED` on top of it.
See [Land Market](Land-Market).

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/plot citysell` | `<price> [audience] [cityName]` | Offer the plot you stand on to other cities at a fixed price |
| `/plot citynfs` | - | Withdraw the plot from the market |
| `/plot citybuy` | `[plotX plotZ] [expectedPrice]` | Buy an offered plot (coordinates only if remote buying is on) |
| `/plot auction` | `<startPrice> <hours> [increment] [buyout] [audience] [cityName]` | Put the plot up for timed bidding |
| `/plot auctioncancel` | - | Withdraw the lot (impossible once a bid has been placed) |
| `/plot bid` | `<amount> [plotX plotZ]` | Bid on a plot lot |
| `/plot bidcity` | `<cityName> <amount>` | Bid on a bankrupt city put up whole |
| `/plot auctioninfo` | `[plotX plotZ]` | State of the lot: price, current bid, time left |

**Audience:** `everyone`, `nonhostile` (nobody you are in a conflict with), `allies`, `city` (one
named city, given as the next argument). Omitted, it is **`allies`** — a forgotten argument never
widens the offer.

## Alliance Commands (`/alliance` or `/a`)

### General

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/a create` | `<name>` | Create alliance (alias: `new`) |
| `/a delete` | - | Delete alliance (alias: `remove`) |
| `/a leave` | - | Leave alliance (alias: `l`) |
| `/a kick` | `<city>` | Kick city from alliance |
| `/a invite` | `<city>` | Invite city |
| `/a listinvites` | - | List pending invitations |

### Alliance Settings (`/a set`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/a set name` | `<name>` | Rename alliance |
| `/a set fee` | `<amount>` | Set alliance fee |
| `/a set capital` | `<city>` | Change capital city |
| `/a set prefix` | `<prefix>` | Set chat prefix (max 3 chars) |
| `/a set emblem` | `[layers]` | Set the alliance coat of arms; empty clears it |

### Conflicts (`/a conflict`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/a conflict declare` | `<alliance>` | Declare conflict (alias: `d`) |
| `/a conflict revoke` | `<alliance>` | Revoke conflict (alias: `r`) |
| `/a conflict accept` | `<alliance>` | Accept conflict (alias: `a`) |
| `/a conflict deny` | `<alliance>` | Deny conflict |
| `/a conflict offerstop` | `<alliance>` | Offer peace |
| `/a conflict acceptstop` | `<alliance>` | Accept peace |
| `/a conflict denystop` | `<alliance>` | Deny peace |

### Unions (`/a union`)

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/a union declare` | `<alliance>` | Propose union (alias: `d`) |
| `/a union accept` | `<alliance>` | Accept union (alias: `ac`) |
| `/a union decline` | `<alliance>` | Decline union (alias: `dn`) |
| `/a union revoke` | `<alliance>` | Revoke union (alias: `r`) |

## Map Command

| Command | Description |
|---------|-------------|
| `/cmap` | Open city map display |

## HUD Toggles (client)

| Command | Description |
|---------|-------------|
| `/claimshud` | Toggle the balance panel |
| `/warhud` | Toggle the live war score panel |
| `/bounties` | Toggle the bounty board |

The choice is remembered between sessions. See [GUI](GUI) for the hotkeys.
