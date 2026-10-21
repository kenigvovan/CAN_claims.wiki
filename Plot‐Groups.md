# Plot Groups

A plot group bundles some of a city's plots under shared rules and gives a list of players — its
members — the rights of a citizen there. Use it for a district, a market street, or land a few people
build on together. A city may have up to **5** groups (`MAX_PLOTS_GROUP_PER_CITY`).

## Making a group

```
/city plotsgroup create <group>          (alias: /city pg)
/city pg plotadd <group>                 - add the plot you stand on
/city pg plotremove <group>              - take it out again
/city pg delete <group>
/city pg list
```

A plot that a [[sub-plot|Sub-Plots]] reaches into cannot be added to a group. The sub-plot itself
can join a group with `/subplot group <group>`.

## Members

```
/city pg add <group> <player>            - invite a player
/city pg unadd <group> <player>          - take the invitation back
/city pg kick <group> <player>           - remove a member
/city pg listplayers <group>
```

The invited player answers with:

```
/plotsgroupaccept <city> <group>
/plotsgroupdeny <city> <group>
```

and can leave later with `/plotsgroupleave <city> <group>` (with no arguments it lists their groups).

## Rules

```
/city pg set permissions <group> citizen <build|use|attack> on|off    (alias: p)
/city pg set pvp <group> on|off
/city pg set fire <group> on|off
/city pg set blast <group> on|off
/city pg set nomobspawn <group> on|off
```

Members get the group's **citizen** rights on its plots and in its sub-plots. The flags apply to
every plot of the group.

## Membership fee

A group can charge each member a daily fee, paid into the city treasury. The mayor pays nothing.

```
/city pg set fee <group> <amount>        - at most 50 (MAX_PLOTSGROUP_FEE)
/city pg acceptfee <group>               - a member agrees to an announced raise
```

A raise is never applied outright:

1. Everyone keeps paying the old rate for **24 hours** (`PLOTSGROUP_FEE_RAISE_DELAY_HOURS`; 0 lets
   raises apply at once).
2. Members who want to stay accept it — with the command or the button on the group's page.
3. When the wait is over, whoever accepted moves to the new fee and **the rest leave the group**.

Nobody is charged a rate they did not accept. Lowering the fee applies at once.

## In the window

The **Plot groups** tab lists your groups and invitations. Each group has its own page with its
members (a ✕ removes one), its flags and rights, its fee, and the button to accept a raise.

## Permissions

`CITY_PLOTSGROUP_CREATE`, `_REMOVE`, `_ADD_PLAYER`, `_KICK_PLAYER`, `_ADD_PLOT`, `_REMOVE_PLOT`,
`_LIST`, `_SET`, `_SET_PVP`, `_SET_FIRE`, `_SET_BLAST`, `_SET_MOBSPAWN`, `_SET_FEE` — see
[[Permissions and Ranks|Permissions-and-Ranks]].

## See also
- [[Plots]]
- [[Sub-Plots]]
- [[Economy]]
