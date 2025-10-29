The mod uses a CAN Economy for players'/cities' money accounts.
There are 2 options: <br>
* virtual accounts from which you can withdraw money or deposit on it
* chests-banks in which coins will be stored

With virtual ones accounts are created automatically for every city/player. With commands deposit/withdraw/pay <br>
you can transfer money.<br>

With chest-banks accounts:
To create a bank for a player, you need to place a chest and place a sign on any of its sides (w/n/e/s). After that<br>
you need to write [player]YourNickname and save.<br>
[If it doesn't fit on the line, then just continue writing on the next line.]<br>
If the bank was successfully created, there will be a message in the chat.<br>

For a city, this is done in a similar way, but you need to write [city]CityName,<br>
and it can only be created within the border of a chunk attached to the city.<br>

[CONFIG]<br>
For normal work of commands or chest-bank you need to change CAN Economy config, 
SELECTED_ECONOMY_HANDLER = "", otherwise it will create default handler. <br>
In CAN Claims config you also select which type it will be for SELECTED_ECONOMY_HANDLER "VIRTUAL_MONEY"/"REAL_MONEY",
[Without one of the listed selected mod won't work properly.]
