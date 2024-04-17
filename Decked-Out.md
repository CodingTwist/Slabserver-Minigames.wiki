# Plugins
## Server Infrastructure & Gameplay
| Plugin | Description |
|--------|-------------|
|AxShulkers|Allows shulkers to opened without placing|
|Citizens|Used to create the NCPs in the lobby|
|CompassSwitcher*|Custom plugin to switch the world NBT of the compass. To "overworld" when dropped and the players dimension when picked up. So all the filters work|
|DecentHolograms|Creates floating text around the lobby|
|EssentialsX| Utility plugin to do the kits, spawn join message |
|EssentialsXSpawn|Addon for EssentialsX|
|InventoryRollbackPlus|Takes backups of the inventory so if a box is left in the world it can be restored|
|LPC (LuckPerms Chat)|Simple chat plugin to give chat colors from luckperms|
|LuckPerms| Permission system, mostly for the colors|
|MythicDungeons|The main plugin. This allows a instance of a world to be created. Then its managed and deleted once all players have left. Same thing I used for the April fools for vault hunters|
|NoStealingBook*| Custom plugin to just cancel taking a book from lectern without permission|
|TAB|Handles showing what dungeon the player is in, in tab |
|WorldGuard|Handles all the grief protection, for the main world|

## Dependency Plugins / APIs (other plugins need these to work)
| Plugin | Description |
| -----------|---------
| PlaceholderAPI| |
| ProtocolLib | Needed for MythicDungeons|
| worldedit | Needed for worldguard


`* Written by Slabbers!`
 
# Technical changes

## Server changes
Disabled nether and end.

## Compasses
I had to deal with the NBT data for the compass, The world changes every time they game is cloned. (overworld != deckedout_1). The compasses must be set to the correct world to work.
Firstly I tried using commands but this got harder in multiplayer, since you can't modify the player directly. So I wrote a very simple plugin to listen to pick up and drop and convert it.

## Respawning
The respawn mechanic in MythicDungeons isn't like how deckedout works. It uses a checkpoint system, where every player goes to the same point. This breaks CoOp so I made a commandblock watching for a death that tps the user into the respawn point for the team they joined when they entered the dungeons. (This means you don't actually need to sleep in the bed)

## Book stealing
MythicDungeons didn't give a option to disable taking books from a lecterns, but you can't return them and you can soft lock the tutorial. So was just a simple plugin to cancel the event for those without the permission globally.   
