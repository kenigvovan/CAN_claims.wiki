# Villages

A **village** is the small, cheap settlement a player starts with when a full city is out of reach.
It is the same object as a city under the hood, so plots, permissions, the map and the interface all
work the same way - but a village lives on supplies instead of money, stays out of politics
entirely, and pays for that with one hour of vulnerability every day.

> Villages are **off by default**. A server enables them with `VILLAGE_ENABLED` in `claims.json`
> or with `/cadmin setcfg village_enabled true`.

## Founding one

```
/village create <name>
```

or press **Found a village** on the city tab when you have no settlement yet. Founding is free by
default (`VILLAGE_CREATE_COST`), unlike a city.

Two blocks appear straight away in the middle of your plot:

| Block | What it does |
|-------|--------------|
| **Village pole** | The heart of the settlement. Villagers respawn here, and it is what a raider has to break. |
| **Village granary** | The clay vessel next to it. Food and firewood go in here — that is what the village lives on. |

## Supplies

Every hour the village spends one hour of its stock. When the stock runs out it takes **one food and
one fuel** out of the granary, which buys another day (`VILLAGE_SUPPLY_HOURS_PER_ITEM`, 24 hours by
default).

- It is all or nothing: bread without firewood feeds nobody, and neither is touched.
- With nothing left to take, the village starts to decay and falls apart after
  `VILLAGE_DECAY_HOURS` (72 hours). Citizens are warned when it starts and once a day after that.
- The granary window shows how long the current stock lasts, and the pole shows the same on hover.
- Nothing is spent while nobody is around: if the chunk holding the granary is unloaded, the village
  simply waits. A village cannot starve because no one visited it.

What counts as food or fuel is set by `VILLAGE_FOOD_ITEMS` and `VILLAGE_FUEL_ITEMS`. The granary
refuses everything else outright, so you find out by trying — and hovering over the slots lists what
it takes.

## The daily raid window

A village cannot be declared war on, cannot join an alliance and cannot be attacked with capture
flags. Instead it is **exposed for one hour every day, at the same time of day it was founded**,
starting a week after it was put down (`VILLAGE_RAID_GRACE_DAYS`).

While the window is open:

- the village loses its block protection completely — outsiders may dig, build and open containers;
- the pole can be broken. It absorbs `VILLAGE_ANCHOR_BREAKS` (50) hits; the last one destroys the
  village. Everything stored in the granary drops on the ground.

Outside the window nothing of the village can be touched, not even the pole.

**Who knows when.** Citizens see the schedule in `/village info`, on their city tab, and get a
message when the window opens and closes. Outsiders are told nothing from afar: the only way to
learn the hour is to walk up to the pole and hit it, which answers with the schedule instead of
breaking anything.

## After a village falls

Losing a village costs its people the land, not their future:

- every former citizen has to wait `VILLAGE_REFOUND_COOLDOWN_HOURS` (72) before founding anything;
- the site itself is blocked for `VILLAGE_SITE_COOLDOWN_HOURS` (72) — for a city too, so the penalty
  cannot be sidestepped by founding a different kind of settlement on the same spot;
- **joining an existing city or village is never blocked** — you can move in with the neighbours the
  same minute.

Giving a village up yourself (`/village abandon`) costs less: `VILLAGE_ABANDON_COOLDOWN_HOURS` (24).
It is not allowed while the raid window is open, so a village cannot be dissolved to dodge a raid
and rebuilt an hour later.

## What a village cannot do

| Feature | Village |
|---------|---------|
| Plots | `VILLAGE_MAX_PLOTS` (4), plot types `default`, `farm`, `orchard` only |
| Citizens | `VILLAGE_MAX_CITIZENS` (8) |
| Treasury, daily upkeep, citizen fees | none — claiming plots and renaming are free |
| Alliances, wars, peace terms, vassalage | no |
| Prison, summon points, outposts, extra plots | no |
| Plot groups, custom ranks, coat of arms | no |
| Respawn | at the village pole |

The head of a village gets the `VILLAGE_MAYOR` permission group instead of `MAYOR` — a deliberately
short whitelist in `claims_permissions.json`, which a server admin can narrow further.

## Growing into a city

```
/village upgrade
```

or the **Grow into a city** button on the village tab. It costs `VILLAGE_UPGRADE_COST` (150), paid
by the head personally, and needs `VILLAGE_UPGRADE_MIN_CITIZENS` citizens (1 by default, so the head
alone is enough).

The pole and the granary come down — their contents drop — the settlement stops having a raid
window, and everything a city can do becomes available.

## Commands

| Command | Description |
|---------|-------------|
| `/village create <name>` | Found a village (alias: `new`, `/v`) |
| `/village info` | Your village, including its raid window |
| `/village upgrade` | Turn it into a full city |
| `/village abandon` | Dissolve it |

## Server settings

All of these can be edited live with `/cadmin setcfg <key> <value>`:

| Key | Default | Meaning |
|-----|---------|---------|
| `village_enabled` | `false` | Villages exist at all |
| `village_create_cost` | `0` | Cost of founding |
| `village_max_plots` | `4` | Plot limit |
| `village_max_citizens` | `8` | Citizen limit |
| `village_min_distance` | `2` | Plots away from other settlements |
| `village_supply_hours_per_item` | `24` | Hours one portion buys |
| `village_decay_hours` | `72` | Hours without supplies before it falls apart |
| `village_raidable` | `true` | Daily raid window at all |
| `village_raid_duration_seconds` | `3600` | Length of the window |
| `village_raid_grace_days` | `7` | Days of untouchability after founding |
| `village_anchor_breaks` | `50` | Hits the pole absorbs |
| `village_refound_cooldown_hours` | `72` | Wait before founding again |
| `village_site_cooldown_hours` | `72` | How long the ruins block the spot |
| `village_abandon_cooldown_hours` | `24` | Wait after dissolving one yourself |
| `village_ruin_radius_plots` | `1` | How far the ruins reach |
| `village_upgrade_cost` | `150` | Cost of becoming a city |
| `village_upgrade_min_citizens` | `1` | Citizens needed to become a city |

An admin can also move a settlement between the two tiers by hand:

```
/cadmin city set tier <name> city|village
```

A city turned into a village gets a pole and a granary automatically.
