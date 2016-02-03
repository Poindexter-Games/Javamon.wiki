# Commands Available to All Scripts  
`/*` This command starts a comment  
`*/` This command ends a comment  
# Dock Files  
# Level Files  
`setName,<LANG_CODE>,<NAME>;` Sets the level's name for a certain country, if country does not have a name, it will default to English or whatever is available  
`setWidth,<width>;` Sets the width of the level  
`setHeight,<height>;` Sets the height of the level  
`setSpawn,<x>,<y>;` Sets the spawn point  
`setSpawnX,<x>;` Sets the spawn y  
`setSpawnY,<y>;` Sets the spawn x  
`setDefaultBlock,<imgnum>,<z>,<type>;` Sets the default blocks  
`setBlock,<x>,<y>,<imgnum>,<z>,<type>;` Sets an individual block  
`setRow,<y>,<imgnum>,<z>,<type>;` Sets a row of blocks  
`setCol,<x>,<imgnum>,<z>,<type>;` Sets a column of blocks  
`setNumTeleports,<#>;` Sets the number of teleports in the level, this statement must be included  
`addLocalTeleport,<x>,<y>,<toX>,<toY>,<dir>,<zdir>;` Creates a local (intra-level) teleport  
`addTeleport,<x>,<y>,"<name>",<toX>,<toY>,<dir>,<zdir>;` Creates a teleport to another level  
`setNumNPCS,<#>;` Sets the number of NPC's  
# Javamon Files  
  
# Parameters  
`<dir>` This is the direction variable. 0 is up. 1 is left. 2 is down. 3 is right. May write a thing that converts UP, LEFT, DOWN, and RIGHT to these values  
    ` w `` 0 `  
    `asd``123`  
`<zdir>` This is the direction your character will go when they stand on a teleporter. 0 means they will walk onto it normally, 1 means that the player will walk upwards (for teleports located on stairs going up a floor), and -1 means that the player will walk downwards (for teleports located on stairs going down a floor)  
## Language Codes  
`en-US` U.S. English  
`ja-JP` Japanese  