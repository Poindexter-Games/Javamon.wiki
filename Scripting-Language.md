# Commands Available to All Scripts  
`/*` This command starts a comment  
`*/` This command ends a comment  
# Dock Files  
# Level Files  
`setName(<LANG_CODE>,<NAME>)` Sets the level's name for a certain country, if country does not have a name, it will default to English or whatever is available(not implemented in code yet)  
`setWidth(<width>)` Sets the width of the level  
`setHeight(<height>)` Sets the height of the level  
`setSpawn(<x>,<y>,<dir>) Sets the spawn point`  
`setDefaultBlock(<imgnum>,<z>,<type>)` Sets the default blocks(not implemented in code yet)  
`setBlock(<x>,<y>,<imgnum>,<z>,<type>)` Sets an individual block  
`setRow(<y>,<imgnum>,<z>,<type>)` Sets a row of blocks  
`setCol(<x>,<imgnum>,<z>,<type>)` Sets a column of blocks  
`setArea(<x>,<y>,<toX>,<toY>,<imgnum>,<z>,<type>)` Sets an area of repetitive tiles  
`setDefinedArea(<x>,<y>,<toX>,<toY>,<imgnum>,<z>,<type>)` Sets an area of tiles based off of the spritesheet  
`addTeleport(<x>,<y>,<toX>,<toY>,<dir>,<zdir>,<steep>)` Creates a local (intra-level) teleport  
`addTeleport(<x>,<y>,<name>,<toX>,<toY>,<dir>,<zdir>,<steep>)` Creates a teleport to another level  
`addNPC` Adds an npc (use {} to instantiate the variables)
# Javamon Files  
  
# Parameters  
`<dir>` This is the direction variable. The values are UP, LEFT, DOWN, and RIGHT  
`<zdir>` This is the direction your character will go when they stand on a teleporter. 0 means they will walk onto it normally, 1 means that the player will walk upwards (for teleports located on stairs going up a floor), and -1 means that the player will walk downwards (for teleports located on stairs going down a floor)  
`steep` This sets the steepness of the teleporter, SHALLOW for going down stairs and STEEP for going upstairs (maybe this should be combined with the zdir at least on the level saving/loading side ~Karl)  
`r` This is the row number for the NPC character in the spritesheet `NPCs.png`
## Language Codes  
`en-US` U.S. English  
`ja-JP` Japanese  

##Examples
`addNPC{`  
`name.en_US=John Smith`  
`dialogue.ja_JP=山田太郎`  
`x=0`  
`y=0`  
`direction=DOWN`  
`r=0`  
`dialogue.en_US=Hello!\nI'm John.`
`dialogue.ja_JP=こんにちは！\n太郎です。`  
`}`  