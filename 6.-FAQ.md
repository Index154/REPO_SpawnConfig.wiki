## FAQ / Specific use cases:

Q: "How do I make more enemies spawn? I just want more enemies, not all this weird mumbo-jumbo"

A: There is a setting called "Group count multiplier" in the mod's main config file `Index154.SpawnConfig.cfg` - You probably want to use this. If you specifically want more enemies of the same type spawning together then you can set alterAmountChance to 1.0 and alterAmountMin / alterAmountMax to a large number for every group in `SpawnGroups.json`

***

Q: "How do I make it so an enemy never spawns?"

A: Set the difficulty1Weight, difficulty2Weight and difficulty3Weight of every group the enemy appears in to 0.0 in `SpawnGroups.json`

(Alternatively you could also just delete the groups entirely if you don't want them taking up space in the file)

***

Q: "How can I include a newly added modded enemy in my config?"

A: Any spawn groups added by other mods will appear in the `SpawnGroups-ReadOnly.json` file (inside the `Defaults` folder) after launching the game once. You can just copy the group from that file to your `SpawnGroups.json`

***

Q: "I want to make a group start spawning after a specific level but with no maxLevel limit. How can I do this?"

A: If you set maxLevel to 0 then the max condition is ignored