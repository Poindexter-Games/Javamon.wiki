In the future, anyone in the community will be able to craft their own packs. Packs are basically a collection of scripts that allow people to add their own levels (or even overwrite ours) or javamon to the game.

The "Packs" folder will be located under the Resources Folder. Then each pack will have a pack name (simmilar to a namespace in C++) and an actual name. The pack name and actual name will allow two mods to have the same name as long as their packs are different (Mod authors will be encouraged to have 1 pack name for all of their mods.)

-Resources  
    +Packs  
        +%auth%  
            +%pack%  
                +Dock.txt (This is where the game gathers general information about the add-on)  
                +%name%  
                    +Spritesheet.png  
                    +NPCs.png  
                    +Level.txt  
                +Javamon  
                    +%javamon%.txt  
                    +%javamon%Spritesheet.png  