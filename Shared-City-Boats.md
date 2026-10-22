# Shared City Boats

A city can share a boat with its citizens, or with its whole alliance, while outsiders stay locked out. Boat protection mods tag a boat to one player; C&N Claims widens that tag to the 
owner's **city**, or to the city **and its alliance**.

## Requirements

The feature works on top of vanilla entity ownership (`EntityBehaviorOwnable`). Vanilla boats do **not** have it on their own.
You need a mod that adds ownership tags to boats, for example [Boat Tags](https://mods.vintagestory.at/boattags). It patches the vanilla sailboat 
as well as boats from Shipwright and canoe mods, and adds the tag items themselves.

C&N Claims does not depend on that mod. Without it there is simply nothing to share.

## How to use it

1. Attach an ownership tag (medallion) to your boat. This is the other mod's mechanic and makes the boat *yours*.
2. Walk up to the boat, look at it, and press **Ctrl+B**.
3. Pick who may use it.

| Mode | Who may use the boat |
|---|---|
| **Only me** | Just the owner, as without this mod |
| **My city** | Every citizen of the owner's city |
| **My city and alliance** | The city and every city of its alliance |

A newly tagged boat is shared with the owner's city by default.

You can do the same from chat, also while looking at the boat:

```
/city set boatshare personal
/city set boatshare city
/city set boatshare alliance
```

## Server configuration

| Setting | Default | Description |
|---|---|---|
| `BOAT_SHARE_WITH_CITY` | true | Master switch for the whole feature |
| `BOAT_SHARE_WITH_ALLIANCE` | false | Allow the "city and alliance" mode |

Both can be changed live:

```
/cadmin setcfg boat_share_with_city off
/cadmin setcfg boat_share_with_alliance on
```

Turning a mode off narrows what players picked instead of breaking it. With alliance sharing off, a boat set to "city and alliance" is treated as "my city".

## See also
- [[Cities]]
- [[Alliances]]
- [[Admin Guide|Admin‐Guide]]
