balance/deposit/withdraw commands will work only with VIRTUAL_MONEY implementation
* balance - player account balance
* deposit 
* withdraw [AMOUNT]
* pay [PLAYER_NAME] [NUMBER]
* plotsgroupaccept [CITY_NAME] [GROUP_NAME]
* plotsgroupleave [CITY_NAME] [GROUP_NAME]
************************************************************************************

* accept [CITY_NAME] - accept invite to a city

************************************************************************************
### PERMGROUP = friend, citizen, stranger
### PERMTYPE = build, use, attack (attack entities)

***

###  /city

* new/create [NEW_CITY_NAME]
* delete
* claim
* unclaim
* extraplot 
* outpost
* here - print info about city which owns current plot
* info [CITY_NAME]
* invite/uninvite/kick [PLAYERNAME] - invite/remove invite/kick to a city
* list
* join [CITY_NAME] - join a city if it's open
* leave
* invitesent  - list of sent invitations (from this city to players)
* invite(deny/accept)  [CITYNAME] -  d/a invitation to an alliance
* set
  * name [NEW_NAME]
  * invmsg [MSG]
  * fee [NUMBER]
  * open [on/off] - see /city join
  * pvp/fire/blast [on/off]
  * p/permissions [PERMGROUP] [PERMTYPE] [on/off]
  * mayor [CITIZEN_NAME]
  * title [CITIZEN_NAME] [NEW_PREFIX] - set prefix for a player
  * color [COLOR(string)] - set color of plots on map
  * colorint [COLOR(number)] - same but using a number
* rank
  * add/remove [RANK_NAME] [PLAYERNAME]
  * list
  * list [PLAYERNAME]
  * create [NEW_RANK_NAME]
  * delete [RANK_NAME]
  * addperm [RANK_NAME] [PERMISSION_NAME]
  * removeperm [RANK_NAME] [PERMISSION_NAME]
* prison
  * list
  * addcell - create a new prison cell point on player's position
  * remove cell [CELL_NUMBER]
* criminal
  * list
  * add [PLAYER_NAME]
  * remove [PLAYER_NAME]
* summon
  * list
  * set
	* point
	* name [SUMMON_POINT_NAME]
	* cname [SUMMON_POINT_POSITION] [SUMMON_POINT_NAME]
	* use [SUMMON_POINT_NAME]
* plotsgroup/pg
    * create [GROUP_NAME]
	* delete [GROUP_NAME]
	* list
	* listplayers [GROUP_NAME]
	* add [GROUP_NAME] [PLAYER_NAME]
	* kick [GROUP_NAME] [PLAYER_NAME]
	* plotadd [GROUP_NAME]
	* plotremove [GROUP_NAME]
	* set
      * pvp [on/off]
	  * fire [on/off]
	  * blast [on/off]
	  * permissions/p [PERMGROUP] [PERMTYPE] [on/off]
balance/deposit/withdraw commands will work only with VIRTUAL_MONEY implementation
* balance - city account balance
* deposit
* withdraw [AMOUNT]
************************************************************************************
### /citizen
  * friend add/remove [PLAYER_NAME]
  * info [PLAYER_NAME]
  * invitelist show #
  * set
     * p [PERMGROUP] [PERMTYPE] [on/off]
  * nextdaytimer
  * prices
************************************************************************************
### /plot
  * here
  * claim  -  command to buy plot with "for sale" state
  * unclaim  -  return back plot to the city (give up ownership of the plot)
  * forsale/fs [NUMBER]  -  set plot for sale (citizens can buy it) for # payment items. Also if it's a embassy plot then everybody can buy it.
  * notforsale/nfs  -  remove "for sale" state
  * borders [on/off]  -  turn on/off highlight of plot borders<br>
  * plotmsgs [on/off]  - turn on/off msg of current plot<br>             
  * set
    * p [PERMGROUP] [PERMTYPE] [on/off]
    * name - change name of the plot, which will be written to player, when he go inside the borders
************************************************************************************	
### /alliance
  * create/new [ALLIANCE_NAME]
  * delete/remove
  * leave
  * kick [CITY_NAME]
  * invite [CITY_NAME]
  * listinvites
  * set 
    * name
	* fee
	* capital [CITY_NAME] - change alliance main city, mayor of the new capital will become a leader of the alliance
	* prefix [PREFIX_STRING]
  * conflict/c
    * declare [ALLIANCE_NAME]
	* revoke [ALLIANCE_NAME]
	* accept [ALLIANCE_NAME]
	* deny [ALLIANCE_NAME]
	* offerstop [ALLIANCE_NAME]
	* denystop [ALLIANCE_NAME]
	
  
balance/deposit/withdraw commands will work only with VIRTUAL_MONEY implementation
* balance - alliance account balance
* deposit
* withdraw [AMOUNT]

************************************************************************************
### /cadmin
  * nday
  * nhour
  * plot
	* set 
	  * permissions/p [PERMGROUP] [PERMTYPE] [on/off]
	  * pvp [on/off]
	  * fire [on/off]
	  * blast [on/off]
	* type 
	* fee [NUMBER]
	* fs
  * city
    * new/delete [CITY_NAME]
	* claim [CITY_NAME]
	* radiusclaim [CITY_NAME] [RADIUS]
	* unclaim [CITY_NAME]
	* kick [CITY_NAME] [PLAYER_NAME]
	* add [CITY_NAME] [PLAYER_NAME]
	* set 
	  * name [NEW_NAME]
      * fee [NUMBER]
      * open [on/off] - see /city join
      * pvp/fire/blast [on/off]
      * mayor [CITIZEN_NAME]
      * technical - if city upkeep should be collected
	  * bonusclaims [NUMBER]
  * world
    * info
	* set 
	  * blastew/pvpew/fireew/pvpfb/firefb/blastfb [on/off]
	* backup
