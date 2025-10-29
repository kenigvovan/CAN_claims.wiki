The goal of the mod is to expand players' abilities to acquire territory and manage it. <br>

To be able to claim plots you need to create a city, for which you'll need to have some money.[Economy]<br>
The plot you were standing on when you created the city will be the first city's claimed plot.<br>
After that you can buy other plots, invite players.

[Plot is 16x16 area with the height of the world] 

In each plot you can configure access flags that allow - building/breaking, using blocks, damage to animals, as well as <br>
flags for pvp, spread of fire and explosions. Flags can be customized for a group - friend, city resident or stranger.

To manage the city there is a GUI, which also contains information about the city, invitations to the city, a list of friends and more.
Some functionality is not included in the GUI (at least for now), such as deleting a city, but you can always do this using chat commands.

Amount of plots city can have depends on amount of citizens.<br>
[But you can buy some extra plots although they in turn will cost more.]<br>

Every mod's day (by default real day duration - MOD_DAY_DURATION_IN_SECONDS) taxes are collected from cities and citizens.<br>
High of payment depends on city level (amount of citizens) which change "UnconditionalPayment" for city, on types of claimed<br>
plots - different plot types has different daily cost.<br>

By default new plot can be bought only if is placed on border with already claimed plot, but you can but an outpost which <br>
has no such limitation.<br>

* [Economy](https://github.com/kenigvovan/ClaimsWiki/wiki/Economy)
* [Commands](https://github.com/kenigvovan/ClaimsWiki/wiki/Commands)
* [Config](https://github.com/kenigvovan/ClaimsWiki/wiki/Config)
* [GUI](https://github.com/kenigvovan/ClaimsWiki/wiki/GUI)

<br><br><br>
[Random useful info]<br>
- all invitations are discarded after the server is restarted
- embassy plots can be bought by citizens from other cities or without a city at all and an owner will pay the same as ordinary citizen for
this plot
- the change in color of plots for the city will be visible only after relogging to the server
- tax collection time can be changed using HOUR_NEW_DAY_START (value in seconds), by default the time between collections is 24 hours MOD_DAY_DURATION_IN_SECONDS = 86400s
- if FALLING_BLOCKS_TO_CITY_PLOTS_PATCH is enabled, then loose blocks won't fall on claimed blocks from unclaimed once
- if WATER_FLOW_CITY_PLOTS_PATCH is enabled, then water won't flow into claimed plots from unclaimed
- using PREFIX_COLOR_PLAYER, NAME_COLOR_PLAYER, POSTFIX_COLOR_PLAYER you can change the colors (for all players at once) of the prefix, player name and postfix
- using CHAT_WINDOW_NAME change the name of the mod tab in the chat, where information from different commands is written, if USE_MOD_CHAT_WINDOW=true
- PROTECTED_MOB_TYPES contains the names of entities that will be protected in the plot if the flag for this is enabled
- COINS_VALUES_TO_CODE/ID_TO_COINS_VALUES are used only for displaying prices in the GUI, all calculations for withdrawing money are made in CAN Economy
- BLOCKED_NAMES contain names that cannot be used for cities
- if DELETE_CITIZEN_FROM_CITY_IF_DOESN_PAY_FEE=true, then the player will be kicked out of the city if he does not pay the tax, if false, then won't, but all his plots in the city will be taken away; their type will be set to default
- bombs placed and lit too close to the border of a plot with explosions turned off will simply go out
- in the upper left corner should be shown the name of the city or mark that plot is not claimed
- saved data about players and cities is stored in a sqlite3 file named DB_NAME(set in config) along the path PATH_TO_DB_AND_JSON_FILES, if configured, or in the ModConfig folder otherwise
- /citizen ndt - will show time until next day start

