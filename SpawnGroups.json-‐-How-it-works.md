This page will teach you how the SpawnGroups.json config file works and how you can use it.
***
### What can you do using this file?
- Add new enemy groups or modify existing ones
- Change which enemy groups (and by extension which enemies) can spawn in which tier
- Change how likely the groups are to spawn in relation to each other
- Add a random chance for groups to sometimes have more or less enemies
- Prevent certain enemies from spawning entirely by removing all groups containing them

### Example config
```json
[
  {
    "name": "Some Ducks",
    "levelRangeCondition": true,
    "minLevel": 1,
    "maxLevel": 5,
    "runsPlayed": 0,
    "spawnObjects": [
      "Enemy - Duck",
      "Enemy - Duck"
    ],
    "difficulty1Weight": 100.0,
    "difficulty2Weight": 0.0,
    "difficulty3Weight": 0.0,
    "levelWeightMultipliers": {"Arctic": 1.0, "Manor": 1.0, "Museum": 1.0, "Wizard": 1.0},
    "thisGroupOnly": false,
    "allowDuplicates": true,
    "alterAmountChance": 0.75,
    "alterAmountMin": -1,
    "alterAmountMax": 2
  },
  {
    "name": "1 Robe",
    "levelRangeCondition": false,
    "minLevel": 0,
    "maxLevel": 0,
    "runsPlayed": 0,
    "spawnObjects": [
      "Enemy - Robe"
    ],
    "difficulty1Weight": 0.0,
    "difficulty2Weight": 0.0,
    "difficulty3Weight": 25.0,
    "levelWeightMultipliers": {"Arctic": 0.5, "Manor": 1.0, "Museum": 0.0, "Wizard": 2.0},
    "thisGroupOnly": false,
    "allowDuplicates": false,
    "alterAmountChance": 0.0,
    "alterAmountMin": 0,
    "alterAmountMax": 0
  }
]
```

Above you can see a valid example of a SpawnGroups config. The list of groups must be enclosed by square brackets []. Each individual group is surrounded by curly braces {} and there must be a comma between groups.

### Details about all the settings available for each group
  - `name`: The name of the group. Must be unique
  - `levelRangeCondition`: If set to true then the settings minLevel and maxLevel will be enabled
    - `minLevel`: If levelRangeCondition is true then this group can not spawn on levels lower than this number
    - `maxLevel`: If levelRangeCondition is true then this group can not spawn on levels higher than this number. A maxLevel of 0 is considered as "no maximum"
    - > In the example above the group 'Some Ducks' can only spawn on levels 1, 2, 3, 4 and 5
    - > The example group '1 Robe' can spawn on any level
  - `runsPlayed`: The group can only spawn if the host player's total sum of runs played is larger than this number
  - `spawnObjects`: This is the list of enemies that will spawn when the group is selected for spawning. For a list of all vanilla spawnObject names you can check [this page](https://github.com/Index154/REPO_SpawnConfig/wiki/Vanilla-spawnObjects-(Enemy-Names)). The names of all enemies, including modded ones, will also be logged to the console when you start the game
    - > The names in the spawnObjects list must be exact matches! `"Duck"` would NOT work for example. It has to be `"Enemy - Duck"`!
    - > If a group contains an invalid enemy name then you will see a corresponding error in the log when you launch the game. A group containing an invalid enemy name will be ignored entirely by default. You can change a setting in the global config file `Index154.SpawnConfig.cfg` to make it so all invalid enemies will simply be removed from the group if you prefer. In that case the group will still be able to spawn as long as it contains at least one valid enemy
    - > You can put different kinds of enemies into the same group if you want. There are no restrictions on this
  - `difficulty1Weight`: The weight of this group to be selected when the game tries to spawn a tier 1 group
  - `difficulty2Weight`: The weight of this group to be selected when the game tries to spawn a tier 2 group
  - `difficulty3Weight`: The weight of this group to be selected when the game tries to spawn a tier 3 group
    - > Weights are NOT chances. Think of it like this as an example: A difficulty1Weight of 10 means that 10 balls with the name of that group are put into the tier1 bag alongside the balls from all the other groups. When it wants to spawn a tier 1 group the game then pulls a random ball out of this bag. The group which the chosen ball belongs to will be spawned. If all your enemy groups have the same weight then they are all EQUALLY likely, no matter what the number is. You can calculate the actual spawn chance of a group as `[Weight] divided by [Sum of weights of all groups for that difficulty tier]`
    - > If you want a group to be UNABLE to spawn at all then just set all of its weights to 0
    - > You can give a group weights in all three spawn tiers if you want, allowing it to spawn in any of them. There are no restrictions here
    - > The example config above has no enemy groups with a difficulty2Weight which means that the game won't be able to fill any tier 2 spawn slots. You should avoid scenarios like this!
  - `levelWeightMultipliers`: All three spawn weights (see above) of the group will be multiplied by the number configured for whichever level you're currently in. You can use this setting to make a group more or less common depending on the level type
    - > In the example config above the group '1 Robe' effectively has the following difficulty3Weight values: 12.5 in McJannek Station ('Arctic'), 25.0 in Headman Manor, 0 in the Museum (meaning it can never spawn there!) and 50.0 in the Swiftbroom Academy ('Wizard')
    - > If a new level is added in an update or by a mod then your config file will have the weight multiplier for that level automatically added to every enemy group (with the default value of 1.0)
  - `thisGroupOnly`: If set to true then this group will prevent any other groups from spawning on the level (including duplicates of itself)
  - `allowDuplicates`: Prevents the group from spawning more than once per level if set to false
  - `alterAmountChance`: The chance for the group to have more or less enemies in it on a given level. Must be between 0 and 1. A value of 0.5 is equivalent to a 50% chance while 1.0 is 100% for example. Set to 0 to disable. If this chance triggers then the game will pick a random number between `alterAmountMin` and `alterAmountMax` (see below). The result determines how many enemies will be added to or removed from the group for the duration of the current level. If your group has multiple types of enemies then it is random which of them you may get more or less of
    - `alterAmountMin`: The minimum number of enemies to add if alterAmountChance triggers. Make it a negative value to remove enemies
    - `alterAmountMax`: The maximum number of enemies to add if alterAmountChance triggers. Make it a negative value to remove enemies
    - > If you have 2 Ducks and 1 Robe in a group then the chance for alterAmount to duplicate or remove the robe is 1/3
    - > In the example config above the 'Some Ducks' group has a 75% chance to have its enemy count altered. If that happens then it can either have 1 duck removed, 0 ducks removed, 1 duck added or 2 ducks added (all of these cases are equally likely)