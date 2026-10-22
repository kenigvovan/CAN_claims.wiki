# Commands

Every player command on one page. `<x>` is required, `[x]` is optional. Admin commands are on
[[Admin Guide|Admin‐Guide]].

Commands that start with a **dot** (`.claimsborders`) are client commands: they only change what you
see.

## Chat and answers

| Command | What it does |
|---|---|
| `/gc` / `/cc` / `/lc` | Switch to global, city or local chat (local: 100 blocks) |
| `/agree` | Confirm what the mod asked you to confirm (a purchase, a deletion, a type change…) |
| `/accept [city]` / `/deny [city]` | Answer a city invitation |
| `/plotsgroupaccept <city> <group>` / `/plotsgroupdeny <city> <group>` | Answer a plot group invitation |
| `/plotsgroupleave [city] [group]` | Leave a plot group; with no arguments, list yours |

## Citizen (`/citizen`, `/ci`)

| Command | What it does |
|---|---|
| `/ci info <player>` | A player's city, titles and plots |
| `/ci prices` | Every current cost |
| `/ci nextdaytimer` | Time until the next daily charge (alias `ndt`) |
| `/ci invitelist [page]` | Your pending city invitations |
| `/ci friend info` / `add <player>` / `remove <player>` | Your friends, who get the `friend` rights on your plots |

## Village (`/village`, `/v`)

| Command | What it does |
|---|---|
| `/v create <name>` | Found a village (alias `new`) |
| `/v info` | Your village, its supplies and raid hour |
| `/v upgrade` | Turn it into a city |
| `/v abandon` | Dissolve it |

Everything else uses the ordinary `/city` commands. See [[Villages]].

## City (`/city`, `/c`)

### General

| Command | What it does |
|---|---|
| `/c create <name>` | Found a city (alias `new`) |
| `/c delete` | Delete your city, then `/agree` |
| `/c list` | All cities |
| `/c info <city>` | A city's details |
| `/c here` | The city on this plot |
| `/c join <city>` | Join an open city |
| `/c leave` | Leave your city |
| `/c invite <player>` / `uninvite <player>` | Invite a player, or take it back |
| `/c invitesent [page]` | Invitations your city sent |
| `/c kick <player>` | Remove a citizen |
| `/c inviteaccept <alliance>` | Accept an alliance's invitation for your city |

### Land

| Command | What it does |
|---|---|
| `/c claim` | Claim the plot you stand on |
| `/c unclaim` | Give it back to the wild |
| `/c extraplot` | Buy one more plot above the level limit |
| `/c outpost` | Claim a plot that does not touch the city |

### Treasury

| Command | What it does |
|---|---|
| `/c balance` | The city's money |
| `/c deposit` | Put the coins in your hand into the treasury. A debt is paid off first |
| `/c withdraw <amount>` | Take money out (needs `CITY_WITHDRAW_MONEY`) |

With real money (bank chests) deposits and withdrawals go through the city's bank chest instead.

### Settings (`/c set`)

| Command | What it does |
|---|---|
| `/c set name <name>` | Rename the city |
| `/c set open on\|off` | Let anyone join |
| `/c set mayor <player>` | Hand the city over |
| `/c set fee <amount>` | Daily fee every citizen pays |
| `/c set pvp\|fire\|blast on\|off` | Defaults for the city's plots |
| `/c set nomobspawn on\|off` | Keep hostile mobs off newly claimed plots |
| `/c set neutral on\|off` | Neutrality — see [[Cities\|Cities#neutrality]] |
| `/c set permissions <group> <use\|build\|attack> on\|off` | Default rights (alias `p`) |
| `/c set color <name>` / `colorint <int>` | The city's colour |
| `/c set title <player> <title>` | A citizen's title |
| `/c set invmsg [text]` | Text sent with invitations |
| `/c set emblem [layers]` | Coat of arms; empty clears it — see [[Heraldy]] |
| `/c set boatshare personal\|city\|alliance` | Who may use the boat you look at — see [[Shared Boats\|Shared‐City‐Boats]] |
| `/c set respawn nearest\|home\|camp` | Where you respawn |
| `/c set info` | Current settings |

### Ranks (`/c rank`)

| Command | What it does |
|---|---|
| `/c rank create <rank>` / `delete <rank>` | Make or remove a rank |
| `/c rank addperm <rank> <perms…>` / `removeperm <rank> <perms…>` | Change what a rank may do |
| `/c rank add <rank> <player>` / `remove [rank] [player]` | Give or take a rank |
| `/c rank list [player]` | Ranks of the city or of a player |

### Prison and criminals

| Command | What it does |
|---|---|
| `/c prison list` | Prison cells |
| `/c prison addcell` | Add a cell where you stand |
| `/c prison removecell <number>` / `cremovecell <x> <y> <z>` | Remove a cell |
| `/c criminal list` / `add <player>` / `remove <player>` | The city's criminals |

### Summon points (`/c summon`)

| Command | What it does |
|---|---|
| `/c summon list` | All points |
| `/c summon set point` | Put a point where you stand |
| `/c summon set name <name>` / `cname [x y z] <name>` | Name a point |
| `/c summon use <name>` | Teleport there |

### Plot groups (`/c plotsgroup`, `/c pg`)

| Command | What it does |
|---|---|
| `/c pg create <group>` / `delete <group>` / `list` | Groups of the city |
| `/c pg plotadd <group>` / `plotremove <group>` | Add or remove the plot you stand on |
| `/c pg add <group> <player>` / `unadd <group> <player>` | Invite a member, or take it back |
| `/c pg kick <group> <player>` / `listplayers <group>` | Members |
| `/c pg set pvp\|fire\|blast\|nomobspawn <group> on\|off` | The group's flags |
| `/c pg set permissions <group> citizen <build\|use\|attack> on\|off` | Members' rights (alias `p`) |
| `/c pg set fee <group> <amount>` | Daily membership fee |
| `/c pg acceptfee <group>` | Agree to an announced raise |

See [[Plot Groups|Plot‐Groups]].

### War (`/c war`, `/c w`)

For a city without an alliance. Alliances use `/alliance conflict`.

| Command | What it does |
|---|---|
| `/c war declare <target>` | Declare war (alias `d`) |
| `/c war revoke <target>` | Withdraw the declaration (alias `r`) |
| `/c war accept <target>` / `deny <target>` | Answer a declaration (alias `a`) |
| `/c war offerstop` / `acceptstop` / `denystop <target>` | Peace without terms |
| `/c war offerpeace <target> none\|reparations <amount>\|vassalage\|cession` | Peace with terms (cession: stand on the plot) |
| `/c war cession accept\|deny <target>` | Confirm or refuse ceding your plot that your alliance's peace demands |
| `/c war cb` | Whom you hold a casus belli against |
| `/c war vassals` / `rebel` | Your overlord and vassals; break free |
| `/c war claimcamp` / `unclaimcamp` / `camptp` | War camps |
| `/c war bounty place <player> <amount>` / `cancel <player>` / `list <player>` | Bounties |
| `/c war nap offer <target> [days]` / `accept` / `deny` / `list` / `break` | Non-aggression pacts |
| `/c war ultimatum offer <target> money <amount>` / `offer <target> plot` | Demand money or the plot you stand on |
| `/c war ultimatum accept` / `deny <target>` / `list` | Answer an ultimatum; list your justifications |

See [[War and Conflicts|War‐and‐Conflicts]].

## Plot (`/plot`)

| Command | What it does |
|---|---|
| `/plot here` | Everything about the plot you stand on |
| `/plot borders on\|off` | Highlight its borders |
| `/plot claim` | Buy the plot you stand on, then `/agree` |
| `/plot unclaim` | Give your plot back to the city |
| `/plot fs <price>` / `nfs` | Put it up for sale to citizens, or take it off (aliases `forsale`, `notforsale`) |
| `/plot set permissions <group> <use\|build\|attack> on\|off` | Access rights (alias `p`) |
| `/plot set pvp\|fire\|blast\|nomobspawn on\|off` | Flags |
| `/plot set name <name>` | Name it |
| `/plot set fee <amount>` | Daily tax the owner pays |
| `/plot set type <type>` | Change the type, then `/agree` |

Types: `default`, `temple`, `farm`, `orchard`, `summon`, `embassy`, `tavern`, `prison`. See [[Plots]].

### Land market (city to city)

| Command | What it does |
|---|---|
| `/plot citysell <price> [audience] [city]` | Offer the plot you stand on to other cities |
| `/plot citynfs` | Withdraw the offer |
| `/plot citybuy [plotX plotZ] [expectedPrice]` | Buy an offered plot |
| `/plot auction <startPrice> <hours> [increment] [buyout] [audience] [city]` | Timed bidding |
| `/plot auctioncancel` | Withdraw the lot (not once a bid is placed) |
| `/plot bid <amount> [plotX plotZ]` | Bid on a plot |
| `/plot bidcity <city> <amount>` | Bid on a bankrupt city sold whole |
| `/plot auctioninfo [plotX plotZ]` | State of a lot |

Audience: `everyone`, `nonhostile`, `allies` (the default), `city` (then the city's name). See
[[Land Market|Land‐Market]].

## Sub-plot (`/subplot`, `/sp`)

`[name]` can be left out: the sub-plot you look at, stand in, or picked with the wand is used.

| Command | What it does |
|---|---|
| `/sp wand` | Get the sub-plot wand |
| `/sp pos1` / `pos2` / `clearsel` | Mark corners at the block you look at, or forget them |
| `/sp create <name>` | Make a sub-plot of the marked box |
| `/sp addbox [name]` / `cutbox [name]` | Add or cut out the marked box |
| `/sp delete [name]` | Remove it |
| `/sp setowner <player> [name]` / `clearowner [name]` | Give it to a citizen, or take it back |
| `/sp addmember <player> [name]` / `removemember <player> [name]` | Share it |
| `/sp perm <citizen\|stranger\|ally\|friend> <use\|build\|attack> on\|off [name]` | Its rights |
| `/sp preset private\|shop\|open [name]` | Rights in one go |
| `/sp group <plotsGroup> [name]` / `ungroup [name]` | Put it into a plot group |
| `/sp fs <price> [name]` / `nfs [name]` | Sale to citizens |
| `/sp tax <amount> [name]` | Daily tax |
| `/sp buy [name] [price] [tax]` | Buy it |
| `/sp giveback [name]` | Give yours back |
| `/sp accepttax [name]` | Agree to an announced raise |
| `/sp info [name]` / `list` | About one, or all of your city's |

See [[Sub-Plots]].

## Alliance (`/alliance`, `/a`)

### General

| Command | What it does |
|---|---|
| `/a create <name>` | Found an alliance (alias `new`) |
| `/a delete` | Dissolve it (alias `remove`) |
| `/a leave` | Your city leaves (alias `l`) |
| `/a invite <city>` / `kick <city>` / `listinvites [page]` | Member cities |
| `/a balance` / `deposit` / `withdraw <amount>` | The alliance treasury |

### Settings (`/a set`)

| Command | What it does |
|---|---|
| `/a set name <name>` | Rename |
| `/a set fee <amount>` | Daily fee member cities pay |
| `/a set capital <city>` | Move the capital |
| `/a set prefix [text]` | Chat prefix (up to 3 characters) |
| `/a set emblem [layers]` | Coat of arms |
| `/a set neutral on\|off` | Neutrality |

### Conflicts (`/a conflict`, `/a c`)

| Command | What it does |
|---|---|
| `/a c declare` / `revoke` / `accept` / `deny <alliance>` | Start a war |
| `/a c offerstop <alliance> [none\|reparations <amount>\|vassalage]` | Offer peace, with terms |
| `/a c acceptstop` / `denystop <alliance>` | Answer a peace offer |
| `/a c cb` | Your casus belli |
| `/a c nap …` / `ultimatum …` | Same as the city versions |

### Unions (`/a union`)

| Command | What it does |
|---|---|
| `/a union declare <alliance>` | Propose a union (alias `d`) |
| `/a union accept` / `decline <alliance>` | Answer a proposal (aliases `ac`, `dn`) |
| `/a union revoke <alliance>` | Denounce it; takes effect after a delay (alias `r`) |
| `/a union cancelbreak <alliance>` | Call the denunciation off |
| `/a union dissolve <alliance>` | End it by mutual consent, at once |

See [[Alliances]].

## Client commands

| Command | What it does |
|---|---|
| `.claimsbanner` | City banner on/off |
| `.claimsborders` | Border grid on/off |
| `.claimsmarkers` | Plot markers on/off |
| `.claimsplotpanel` | Open the plot panel on every plot change |
| `.claimshud` / `.warhud` / `.bounties` | Balance, war score and bounty board panels |
| `.claimshudedit` | Move the HUD panels |

See [[GUI]].

## See also
- [[Admin Guide|Admin‐Guide]]
- [[GUI]]
- [[Getting Started|Getting‐Started]]
