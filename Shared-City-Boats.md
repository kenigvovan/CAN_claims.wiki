# Shared City Boats

Boat protection mods tag a boat to one player, which is a problem for a city that wants a shared ferry. CAN Claims widens that tag: a boat can belong to its owner's **city**, or to the city **and its alliance**, while outsiders are still locked out.

## Requirements

The feature works on top of vanilla entity ownership (`EntityBehaviorOwnable`), which vanilla boats do **not** have on their own. You need a mod that adds ownership tags to boats, for example [Boat Tags](https://mods.vintagestory.at/boattags) - it patches the vanilla sailboat as well as boats from Shipwright and canoe mods, and adds the tag items themselves.

CAN Claims does not depend on that mod: without it there is simply nothing to share.

## How to use it

1. Attach an ownership tag (medallion) to your boat - this is the other mod's mechanic and makes the boat *yours*
2. Walk up to the boat, look at it, and press **Ctrl+B**
3. Pick who may use it

| Mode | Who may use the boat |
|------|----------------------|
| **Only me** | Just the owner, as without this mod |
| **My city** | Every citizen of the owner's city |
| **My city and alliance** | The city and every city of its alliance |

A newly tagged boat is shared with the owner's city by default.

The same thing from chat, also while looking at the boat:

```
/city set boatshare personal
/city set boatshare city
/city set boatshare alliance
```

## Why you have to walk up to the boat

The setting lives on the boat, not on the player, and the server checks that you are standing at it (within 12 blocks) and that you own it. A whole fleet cannot be re-flagged from the other side of the world.

## What sharing covers

Sharing applies wherever the game asks "is this player the owner":

- taking the helm
- opening storage attached to the boat
- roping it
- damaging it (a fellow citizen no longer harms a shared boat)

## What others see

Looking at a boat shows the vanilla *Owned by X* line, and under it one of:

- *Shared with the citizens of \<city\>*
- *Shared with the citizens of \<city\> and its alliance*
- *Not shared with anyone*

The line is visible to everyone, so a stranger can tell a city's ferry from a private skiff.

## Notes and limits

- Ownership tags are limited by the tagging mod: vanilla ownership allows a player **one tagged entity per group**, so tagging a second boat drops the tag from the first. A city fleet therefore needs several owners.
- If the owner leaves the city, the boat stops being shared with it - the stamp is refreshed from live data.
- The map layer of the tagging mod shows only *your own* boats; shared city boats do not appear on fellow citizens' maps.

## Server configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `BOAT_SHARE_WITH_CITY` | true | Master switch for the whole feature |
| `BOAT_SHARE_WITH_ALLIANCE` | false | Allow the "city and alliance" mode |

Both can be changed live:

```
/cadmin setcfg boat_share_with_city off
/cadmin setcfg boat_share_with_alliance on
```

Turning a mode off narrows what players picked rather than breaking it: with alliance sharing disabled, a boat set to "city and alliance" is treated as "my city".
