# Commands Available to All Scripts  
`/*` This command starts a comment  
`*/` This command ends a comment  
# Dock Files  
# Level Files  
`setName(<LANG_CODE>,<NAME>)` Sets the level's name for a certain country, if country does not have a name, it will default to English or whatever is available  
`setWidth(<width>)` Sets the width of the level  
`setHeight(<height>)` Sets the height of the level  
`setSpawnX(<x>)` Sets the spawn y  
`setSpawnY(<y>)` Sets the spawn x  
`setSpawnDirection(<dir)` Sets the spawn direction  
`setDefaultBlock(<imgnum>,<z>,<type>)` Sets the default blocks(not implemented in code yet)  
`setBlock(<x>,<y>,<imgnum>,<z>,<type>)` Sets an individual block  
`setRow(<y>,<imgnum>,<z>,<type>)` Sets a row of blocks  
`setCol(<x>,<imgnum>,<z>,<type>)` Sets a column of blocks  
`setNumberOfTeleports(<#>)` Sets the number of teleports in the level, this statement must be included  
`setTeleport(<#>,<x>,<y>,<toX>,<toY>,<dir>,<zdir>)` Creates a local (intra-level) teleport  
`setTeleport(<#>,<x>,<y>,<name>,<toX>,<toY>,<dir>,<zdir>)` Creates a teleport to another level  
`setNumberOfNPCs(<#>)` Sets the number of NPC's  
# Javamon Files  
  
# Parameters  
`<dir>` This is the direction variable. The values are UP, LEFT, DOWN, and RIGHT  
`<zdir>` This is the direction your character will go when they stand on a teleporter. 0 means they will walk onto it normally, 1 means that the player will walk upwards (for teleports located on stairs going up a floor), and -1 means that the player will walk downwards (for teleports located on stairs going down a floor)  
## Language Codes  
`en-US` U.S. English  
`ja-JP` Japanese  