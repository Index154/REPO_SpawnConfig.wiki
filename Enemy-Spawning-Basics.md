This page will help you understand how enemy spawning works in vanilla REPO. I recommend reading it so you can comprehend the ways SpawnConfig allows you to modify this behavior!

## Quick rundown
* Enemies always spawn in groups (though most vanilla groups only contain one enemy each)
* Every group is assigned a certain difficulty tier. There are three tiers in total: 1, 2 and 3
  * Tier 1 contains weaker enemies like the Duck
  * Tier 2 contains slightly tougher enemies like the Upscream
  * Tier 3 contains the toughest enemies such as the Robe as well as some rare groups of multiple weaker enemies (for example 3 Upscreams)
* The game will spawn certain amounts of enemy groups from each tier based on the current level. For example by default on level 1 there will always be one tier 1 group and one tier 3 group
* The enemy groups that will appear are only selected once at the start of the level. Even if enemies are killed, they will not be replaced by new groups! The killed enemies will simply respawn after a certain amount of time. For simplicity's sake this wiki and the mod will use the word "spawn" but what it really means is "being selected for spawning on the current level"
* For more information I recommend checking the REPO wiki