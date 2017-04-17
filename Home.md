This repo offers a modified configuration for a vanilla minecraft server, that does the following:

* nerfs AFK fish farms, by making enchanted book an extremely rare item of loot
* significantly increases the dungeon count
* dungeons, abandoned mineshafts, blacksmiths and desert pyramids now contain between 0 and 3 enchanted books, including treasured books, (e.g. mending books)
* chests in strongholds might contain an elytra
* the ender dragon, will drop an elytra on death

The idea of this modification is that it forces players on a multiplayer server to explore to obtain loot rather than set up an OP AFK fish farm. The better loot, will give players an incentive to explore to obtain the loot.

I use this configuration on my dedicated server, with the following additional modifications:

* keepInventory = true
* modGreifing = false
* a set of command blocks to make players lose XP on death
* a set of command blocks to enable single player sleeping

The command blocks are configured as follows:

#Single Player Sleeping