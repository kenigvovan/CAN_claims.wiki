# GUI Overview

CAN Claims has one main window with tabbed pages, several small HUD panels, a plot info panel, and its own layer on the world map. An older ImGui interface still ships alongside it, but the main window is where features land first.

## Hotkeys

| Hotkey | Interface |
|--------|-----------|
| **Ctrl+Shift+U** | Main window (cities, plots, alliances, wars, heraldry) |
| **K** | Plot Info HUD - the plot you are standing on |
| **Ctrl+B** | Boat sharing, while looking at a boat you own |
| **U** | Legacy ImGui interface |

All hotkeys are registered under `HotkeyType.GUIOrOtherControls` and can be rebound in the standard Vintage Story controls menu.

## Main Window (`Ctrl+Shift+U`)

The top row holds icon buttons; hover any icon for a tooltip.

| Icon | Tab | Purpose |
|------|-----|---------|
| Citadel | **City** | Name, mayor, founding date, plots used and available, treasury, coat of arms, actions |
| Magnifying glass | **Player** | Your personal info - friends, titles, next payment, browsers for all cities and alliances |
| Price tag | **Prices** | Every current cost: plot types, ransoms, city and alliance fees |
| Flat platform | **Plot** | The plot at your position - owner, name, price, type, permissions, claim/unclaim |
| Prisoner | **Prison** | Criminal list, prison cells, add/remove |
| Magic portal | **Summon** | Summon points - list, use, add, remove |
| Huts village | **Plot Groups** | Your plot groups - create, manage, invitations |
| ID card | **Admin** | Server admin pages: world flags, cities, war settings, players (admins only) |

### Pages reached from the tabs

| Page | Reached from | Shows |
|------|--------------|-------|
| Ranks / Rank info | City | City ranks, their permissions and members |
| City log | City | Event log of the city |
| City map | City | Map of the city's own plots |
| Plot colour | City | Colour picker for this city's plots on the world map |
| **Coat of arms** | City / Alliance | The heraldry editor - see [Heraldry](Heraldry) |
| Cities list | Player | Every city in the world, sortable, with arms and a join button |
| Alliance list | Player / Alliance | Every alliance in the world, sortable, with arms |
| Alliance info | City | Your alliance - leader, member cities, treasury, prefix, arms |
| Conflicts / Conflict info | Alliance or City | Running wars, their score, battle windows and parties |
| Conflict letters | Conflicts | War declarations, peace offers, ultimatums and their replies |
| Union letters | Alliance | Union offers and dissolutions between alliances |
| Plot group info / invites | Plot Groups | A single group's members and permissions, its fee and the button to accept an announced raise; pending invitations |
| Land market | City | Plots other cities offer at a fixed price - see [Land Market](Land-Market) |
| Bids / Past deals | Land market | Running auctions, and the record of closed deals |

Anything the window does is also available as a chat command - see [Commands](Commands).

## HUD Panels

Small always-on panels, each toggled by its own command:

| Command | Panel |
|---------|-------|
| `/claimshud` | Your balance and your city's balance |
| `/warhud` | Live war score while a battle window is open |
| `/bounties` | The public bounty board |

Each panel hides itself when it has nothing to show, and the toggle is remembered between sessions.

## Plot Info HUD

Opened with **K**, and also shown automatically when you cross into a new plot (if enabled).

| Line | Content |
|------|---------|
| 1 | City name (or "Wild Lands" if the plot is unclaimed) |
| 2 | Plot name, if the owner set one |
| 3 | Plot group name, if the plot belongs to a group |
| 4 | Alliance affiliation, if the city is in one |
| 5 | Flags - PvP, use, build, attack |

The HUD closes after **15 seconds** of inactivity. Configure when it appears with:

```
/plot plotmsgs <0-3>
```

| Mode | Behavior |
|------|----------|
| 0 | Nothing shown on plot change |
| 1 | Chat message only |
| 2 | HUD only |
| 3 | Both chat message and HUD |

## World Map Integration

CAN Claims registers its own map layer called **Plots**. When it is enabled, every claimed plot is drawn in its city's colour.

Point at a plot to get its city name, its sale price if it is for sale, and the city's **coat of arms** drawn right in the tooltip.

Default colours (from `claims.json`, all RGBA):

| Setting | Default | Meaning |
|---------|---------|---------|
| `PLOT_BORDERS_COLOR_WILD_PLOT` | `[64, 255, 255, 0]` | Unclaimed land |
| `PLOT_BORDERS_COLOR_OUR_CITY_PLOT` | `[143, 5, 146, 0]` | Your city's plots |
| `PLOT_BORDERS_COLOR_OTHER_PLOT` | `[16, 49, 158, 0]` | Plots of other cities |

Each city can override its colour with `/city set color <color>` or `/city set colorint <int>`, which is also what the plot colour page does.

The server can choose how plot boundaries are drawn:

```
CITY_AREA_VISIBILITY_STATE = ALL | WITHOUT_BORDER | WITHOUT_INNER
```

### In-World Plot Borders

Plot borders can also be drawn in the world around you:

```
/plot borders on
/plot borders off
```

## Legacy ImGui Interface (`U`)

The older interface built on the VSImGui framework is still included and covers most of the same ground: city, player, prices, plot, prison, summon and plot groups, with their own popup dialogs.

It is no longer where new features are added - heraldry, the war HUD, the bounty board and the admin pages exist only in the main window - and both interfaces call the same server commands.

## Display Settings Reference

| Setting | Default | Description |
|---------|---------|-------------|
| `PLOT_BORDERS_COLOR_WILD_PLOT` | `[64, 255, 255, 0]` | Map colour for unclaimed plots |
| `PLOT_BORDERS_COLOR_OUR_CITY_PLOT` | `[143, 5, 146, 0]` | Map colour for your city plots |
| `PLOT_BORDERS_COLOR_OTHER_PLOT` | `[16, 49, 158, 0]` | Map colour for other cities' plots |
| `CITY_AREA_VISIBILITY_STATE` | `ALL` | Border rendering mode (ALL / WITHOUT_BORDER / WITHOUT_INNER) |
| `GUI_SHOW_DEBT` | `true` | Show city debt in the city tab |
| `USE_MOD_CHAT_WINDOW` | `true` | Use the dedicated chat window named `CHAT_WINDOW_NAME` |
| `CHAT_WINDOW_NAME` | `"claims"` | Name of the chat window created by the mod |

See [Configuration](Configuration) for the complete settings list.
