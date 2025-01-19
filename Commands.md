## load_level
Usage: ``load_level <barcode>`` <br>
Example: ``load_level mypallet.level.barcode`` <br>

Description: ``Sets the boot level from void.g114 to the specified level. If called multiple times, the most recent call will turn into the boot level. If <barcode> is set to default, void.g114 will be loaded.``

## spawn_object
Usage: ``spawn_object <barcode> <x> <y> <z>`` <br>
Example: ``spawn_object mypallet.spawnable.barcode 0 0 0`` <br>

Secondary Usage: ``spawn_object <barcode> front_of_player``

Description: ``Spawns an object from the assetwarehouse at the specified position when the player has been loaded into the level.``

## swap_avatar
Usage: ``swap_avatar <barcode>`` <br>
Example: ``swap_avatar mypallet.avatar.barcode`` <br>

Description: ``Swaps the avatar of your player when you are loaded into the level to the specified barcode.``
 
## log_ult_events
Usage: ``log_ult_events <true/false>`` <br>
Example: ``log_ult_events true`` <br>

Description: ``When set to true, the game will log every ulteventholder invoke call into the MelonLoader console. In the format of: path/to/ulteventholder.Invoke()``

# FUSION DEPENDANT
## start_fusion_server
Usage: ``start_fusion_server`` <br>
Example: ``start_fusion_server`` <br>

Description: ``If this command is in your launch instructions, a fusion server will be started automatically when the player loads using the network layer you have previously selected.``

## join_fusion_server
Usage: ``join_fusion_server <steamid>`` <br>
Example: ``join_fusion_server 18234764618342`` <br>

Description: ``If this command is in your launch instructions, it will attempt to join the desired steamId's fusion server if they are actively hosting a lobby when the player loads.``
