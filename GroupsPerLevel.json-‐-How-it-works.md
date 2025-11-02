This page will teach you how to use the GroupsPerLevel.json config file! Keep reading below.
***
### What can you do using this file?
- Customize how many enemy groups of each tier can spawn based on the level

### Example config
```json
[
  {
    "level": 1,
    "possibleGroupCounts": [
      {"counts": [2,0,1], "weight": 1}
    ]
  },
  {
    "level": 4,
    "possibleGroupCounts": [
      {"counts": [1,2,2], "weight": 8},
      {"counts": [1,0,3], "weight": 6},
      {"counts": [3,3,2], "weight": 1}
    ]
  }
]
```

### Notes
Above you can see a valid example of a GroupsPerLevel config featuring custom settings for levels 1 and 4. Each level in the file must have at least one entry in the possibleGroupCounts list. The "counts" property of each of these entries contains the number of enemy groups to spawn for the three difficulty tiers (in ascending order). For example, the entry for level 1 here has two difficulty 1 groups, zero difficulty two groups and one difficulty 3 group.

When you enter a level the game will randomly pick one of the possibleGroupCounts that is configured for it. Entries with a higher weight are more likely to be selected.

More details:
- The levels must be configured in ascending order (lowest at the top)
- If you don't include a level in your config then the game will simply use the settings of the previous level. In the above example levels 2 and 3 would both automatically end up using the same possible group counts as level 1. Similarly, every level after level 4 would use the values configured for level 4
- The entry for level 1 is required! Enemy spawning will break completely if it is missing