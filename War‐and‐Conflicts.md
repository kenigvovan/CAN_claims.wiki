# War & Conflicts

Wars are declared through diplomacy, fought in scheduled battle windows, and can be won by points, by conquest, or at the negotiating table. This page covers the whole process and its settings.

## Overview

Wars follow a formal process:
1. **Declaration** - one side proposes war (may cost money and require a casus belli)
2. **Acceptance** - the other side agrees, if required by config
3. **Scheduling** - both sides propose battle windows; matching ones become the battle schedule
4. **Battle** - combat happens only inside those windows
5. **Resolution** - by war score, by taking the last plot, or by a peace agreement

Villages cannot be at war. See [[Villages]].

## City Wars

Cities without an alliance wage war on their own:

```
/city war declare <cityOrAllianceName>     - Declare war
/city war revoke <cityOrAllianceName>      - Revoke a pending declaration
/city war accept <cityOrAllianceName>      - Accept an incoming declaration
/city war deny <cityOrAllianceName>        - Deny an incoming declaration
/city war offerstop <cityOrAllianceName>   - Offer to end the war
/city war acceptstop <cityOrAllianceName>  - Accept peace
/city war denystop <cityOrAllianceName>    - Deny the peace offer
/city war cession accept <name>            - Agree to cede your city's plot
/city war cession deny <name>              - Refuse to cede your city's plot
```

Cities that belong to an alliance fight through their alliance instead - see below.

`/city war cession accept|deny` is used when a peace or an ultimatum demanded a plot of your city from your alliance. Your city confirms or refuses giving it up.

## Alliance Conflicts

```
/alliance conflict declare <name>     - Declare conflict
/alliance conflict accept <name>      - Accept conflict
/alliance conflict deny <name>        - Deny conflict
/alliance conflict revoke <name>      - Revoke declaration
/alliance conflict offerstop <name>   - Offer peace
/alliance conflict acceptstop <name>  - Accept peace
/alliance conflict denystop <name>    - Deny peace
```

When an alliance goes to war, its allies are pulled in as well: separate conflicts are created for them against the same enemy.

## Neutrality

A neutral city or alliance can neither declare war nor be declared upon. Neutrality is paid daily: **25** for a city, **50** for an alliance. Details are in [[Cities|Cities#neutrality]] and [[Alliances]].

## Conflict States

| State | Description |
|---|---|
| **Proposal** | War has been declared, awaiting response |
| **Created** | Both sides agreed, battle windows not settled yet |
| **Active** | Battle schedule is set; fighting happens in its windows |
| **First Won / Second Won** | The war is over and has a winner |

## Battle Scheduling

Battles are scheduled:

- **War ranges** define when battles can occur (day of week + time window)
- Each alliance can propose up to **2** ranges (`WARRANGE_PER_ALLIANCE`); a battle happens where both sides' proposals overlap
- Minimum battle duration: **60 minutes** (`MIN_WARRANGE_DURATION_MINUTES`)
- Minimum days between battles: **3** (`MINIMUM_DAYS_BETWEEN_BATTLES`)
- Activation delay: **300 seconds** after the conflict is accepted (`DELAY_FOR_CONFLICT_ACTIVATED`)
- Members are warned **10 minutes** before a window opens (`WAR_BATTLE_WARN_MINUTES`)

### Battle days and time zone

- Battles can be limited to chosen weekdays with `WAR_ALLOWED_BATTLE_DAYS`, a list such as `[Saturday, Sunday]`. Empty means any day.
- `WAR_SCHEDULE_TIMEZONE` is the clock those days and times are read on. Use a zone id like `Europe/Berlin` (or `W. Europe Standard Time` on Windows). Empty means the server machine's zone.

Both can be changed live:

```
/cadmin setcfg war_allowed_battle_days ...
/cadmin setcfg war_schedule_timezone ...
```

## Capture Flags

During an open battle window, attackers seize enemy plots with **Capture Flag** blocks:

1. Place a flagpole on an enemy plot the war rules allow you to reach
2. Raise a cloth banner on it - the pole now flies the **coat of arms** of the attacking city (or its alliance), so defenders can see who is storming the plot
3. The capture takes **60 seconds** (`FLAG_CAPTURE_DURATION_SECONDS`)
4. The flag absorbs **10** hits before it breaks (`FLAG_REINFORCEMENT_AMOUNT`) - defenders must physically reach it
5. Defenders standing within **12 blocks** (`WAR_FLAG_DEFENDER_RADIUS`) push the progress back while they outnumber the attackers (`WAR_FLAG_DEFENDER_INTERRUPT_ENABLED`)
6. Up to **2** captures may run at once per war (`MAX_AMOUNT_OF_CAPTURE_FLAGS_ACTIVE`)

Which plots may be attacked at all is set by `WAR_DESTRUCTION_SCOPE` (all plots, border plots, plots bordering another city, flagged plots, or flagged plots and their neighbours).

Taking a city's **last** plot destroys the city outright and ends every war it was in.

## Winning a War

A war can end three ways:

| Path | What happens |
|---|---|
| **War score** | A side reaches `WAR_SCORE_TO_WIN` (100) and wins; the losing city survives |
| **Conquest** | The enemy's last plot is captured; the city is demolished |
| **Peace** | Both sides agree to stop, with or without terms |

### War Score

Enabled by default (`WAR_SCORE_ENABLED`). Points are awarded to the side that:

| Action | Points |
|---|---|
| Captures a plot | **25** (`WAR_SCORE_PER_PLOT_CAPTURE`) |
| Kills an enemy during an open battle window | **5** (`WAR_SCORE_PER_KILL`) |
| Holds contested ground, per minute | **1** (`WAR_SCORE_PER_HOLD_TICK` / `WAR_SCORE_HOLD_TICK_SECONDS`) |

The running score is visible in the conflict page and in the war HUD (`/warhud`). When a war ends, an after-action report is posted with the final score, captures, kills and pillage (`WAR_REPORT_ENABLED`).

Turn the score off with `/cadmin setcfg war_score_enabled off` and only conquest or peace can end a war.

## War Camps

Attackers can build a forward base instead of running back from home (`WAR_CAMP_ENABLED`):

```
/city war claimcamp     - Claim a camp on the free plot you stand on, during an active battle
/city war unclaimcamp   - Remove the camp you stand on
/city war camptp        - Teleport to your city's camp (channelled; moving cancels it)
```

- Only the mayor may claim one, only during an open battle window, and only on an unclaimed plot
- Up to **2** camps per conflict (`WAR_MAX_CAMPS_PER_CONFLICT`)
- The plot must be at least **2** plots away from any other city (`WAR_CAMP_MIN_DISTANCE_FROM_OTHER_CITY`)
- A camp is held by its anchor block, which survives **5** breaks (`WAR_CAMP_ANCHOR_BREAKS`) - destroy it and the camp is gone
- Camps are removed after the battle by default (`WAR_CAMP_REMOVE_AFTER_BATTLE`)
- Teleport: **10 s** cast, **300 s** cooldown (`WAR_CAMP_TP_CAST_SECONDS`, `WAR_CAMP_TP_COOLDOWN_SECONDS`)

Camps also serve as forward respawn points; choose where you reappear with `/city set respawn <nearest|home|camp>`.

Players who respawn get a short safe zone: **15 seconds** within **20 blocks** of the respawn point (`WAR_RESPAWN_SAFEZONE_*`).

## Spoils of War

| Mechanic | Default | Notes |
|---|---|---|
| **Pillage** | 20% (`WAR_PILLAGE_PERCENT`) | Capturing a plot takes a share of the enemy city's treasury |
| **Plunder on kill** | 5% (`WAR_PLUNDER_ON_KILL_PERCENT`) | Killing an enemy during a battle window takes a share of their wallet |
| **Bounties** | min 10 (`WAR_BOUNTY_MIN`) | Coins escrowed on a player's head, paid to whoever kills them |

Bounties are placed with `/city war bounty place <player> <amount>`. The money leaves your account immediately, several players can add to the same head, and the whole pool goes to the killer. The public board is shown by `/bounties`.

## Peace Terms & Vassalage

Beyond a plain ceasefire, peace can carry terms (`WAR_PEACE_TERMS_ENABLED`):

```
/city war offerpeace <name> none
/city war offerpeace <name> reparations <amount>
/city war offerpeace <name> vassalage
/city war offerpeace <name> cession           (stand on the enemy plot you want)
```

A vassal pays a daily tribute of **20** (`WAR_VASSAL_TRIBUTE`) to its overlord for **14 days** (`WAR_VASSAL_DURATION_DAYS`). By default the tribute is split between the cities of the subdued side; `WAR_VASSAL_TRIBUTE_PER_CITY` charges every city in full instead.

```
/city war vassals   - Show your overlord and your vassals
/city war rebel     - Break free (gives your overlord a casus belli)
```

## Diplomacy Before the War

### Declaration cost and cooldown

- Declaring costs **100** (`WAR_DECLARATION_COST`)
- After a war ends, the same enemy cannot be attacked again for **3 days** (`WAR_REDECLARE_COOLDOWN_DAYS`)

### Casus belli

If `WAR_REQUIRE_CASUS_BELLI` is on, you need a reason to declare war. Grievances are recorded automatically when someone kills your citizens on your own land, and expire after **7 days** (`WAR_CASUS_BELLI_GRACE_DAYS`). Refused ultimatums, broken pacts and rebelling vassals also grant one.

```
/city war cb   - List whom you currently have a casus belli against
```

### Non-aggression pacts

```
/city war nap offer <name> [days]   - Offer a pact (default 14 days, max 90)
/city war nap accept <name>
/city war nap deny <name>
/city war nap list
/city war nap break <name>          - Break early: pays a penalty, gives them a casus belli
```

While a pact holds, war on that party is blocked. Breaking it early costs **200** (`WAR_NAP_BREAK_PENALTY`).

### Ultimatums

A peacetime demand: comply, or the other side gets a free, justified war.

```
/city war ultimatum offer <name> money <amount>
/city war ultimatum offer <name> plot            (stand on the plot you demand)
/city war ultimatum accept <name>                - Comply
/city war ultimatum deny <name>                  - Refuse
/city war ultimatum list                         - Justifications you now hold
```

Ignoring an ultimatum counts as a refusal after **48 hours** (`WAR_ULTIMATUM_EXPIRE_HOURS`).

## PvP During War

- Players from warring factions can attack each other on contested territory
- PvP is automatically enabled between enemies during active battles
- Criminals can be attacked by city citizens at any time

## Time-Based PvP

The server can restrict PvP to certain hours, independently of wars:
- **PvP window:** 19:00–6:00 by default
- Configurable via `PVP_TIME_START` and `PVP_TIME_END`
- Toggle: `PVP_DURING_PART_OF_THE_DAY`

## Configuration

War settings can be changed live with `/cadmin setcfg <key> <value>` (see [[Admin Guide|Admin-Guide]]) or in the admin war page of the main window.

| Setting | Default | Description |
|---|---|---|
| `NEED_AGREE_FOR_CONFLICT` | true | Require both sides to agree |
| `DELAY_FOR_CONFLICT_ACTIVATED` | 300 | Seconds before a conflict goes active |
| `MIN_WARRANGE_DURATION_MINUTES` | 60 | Minimum battle window length |
| `WARRANGE_PER_ALLIANCE` | 2 | Max war ranges per alliance |
| `MINIMUM_DAYS_BETWEEN_BATTLES` | 3 | Cooldown between battles |
| `WAR_BATTLE_WARN_MINUTES` | 10 | Warning before a battle window opens |
| `WAR_ALLOWED_BATTLE_DAYS` | empty | Weekdays battles may happen on; empty = any day |
| `WAR_SCHEDULE_TIMEZONE` | empty | Time zone for battle days and times; empty = server machine's zone |
| `MAX_AMOUNT_OF_CAPTURE_FLAGS_ACTIVE` | 2 | Max simultaneous capture flags |
| `FLAG_REINFORCEMENT_AMOUNT` | 10 | Flag hit points |
| `FLAG_CAPTURE_DURATION_SECONDS` | 60 | Time to capture a plot |
| `WAR_FLAG_DEFENDER_INTERRUPT_ENABLED` | true | Defenders nearby push capture progress back |
| `WAR_FLAG_DEFENDER_RADIUS` | 12 | Radius counted for that |
| `WAR_SCORE_ENABLED` | true | Win a war on points |
| `WAR_SCORE_TO_WIN` | 100 | Points needed for victory |
| `WAR_SCORE_PER_PLOT_CAPTURE` | 25 | Points per captured plot |
| `WAR_SCORE_PER_KILL` | 5 | Points per kill |
| `WAR_PILLAGE_ENABLED` / `WAR_PILLAGE_PERCENT` | true / 20 | Treasury taken on plot capture |
| `WAR_PLUNDER_ON_KILL_ENABLED` / `_PERCENT` | true / 5 | Wallet taken on a war kill |
| `WAR_BOUNTY_ENABLED` / `WAR_BOUNTY_MIN` | true / 10 | Bounties on players |
| `WAR_CAMP_ENABLED` | true | Forward war camps |
| `WAR_MAX_CAMPS_PER_CONFLICT` | 2 | Camps per conflict |
| `WAR_CAMP_ANCHOR_BREAKS` | 5 | Breaks the camp anchor survives |
| `WAR_RESPAWN_SAFEZONE_ENABLED` | true | Brief immunity after respawning |
| `WAR_DECLARATION_COST` | 100 | Cost to declare war |
| `WAR_REDECLARE_COOLDOWN_DAYS` | 3 | Cooldown before attacking the same enemy again |
| `WAR_REQUIRE_CASUS_BELLI` | false | Require a grievance to declare war |
| `WAR_PEACE_TERMS_ENABLED` | true | Allow reparations / cession / vassalage |
| `WAR_VASSAL_TRIBUTE` / `_DURATION_DAYS` | 20 / 14 | Tribute and its duration |
| `WAR_NAP_ENABLED` / `_DEFAULT_DAYS` / `_MAX_DAYS` | true / 14 / 90 | Non-aggression pacts |
| `WAR_ULTIMATUM_ENABLED` / `_EXPIRE_HOURS` | true / 48 | Ultimatums and their deadline |
| `WAR_REPORT_ENABLED` / `WAR_HUD_ENABLED` | true / true | After-action report and live war HUD |
| `CAPTURED_PLOTS_DO_NOT_BLOCK_CLAIMS` | true | Captured plots don't prevent new claims |

## See also
- [[Alliances]]
- [[Cities]]
- [[Heraldry]]
- [[Admin Guide|Admin-Guide]]
