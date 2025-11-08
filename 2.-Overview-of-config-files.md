There are several files you can edit in order to fine-tune the enemy spawning to your liking. All of these will be found in your BepInEx config folder (`C:\Users\YourUsername\AppData\Roaming\r2modmanPlus-local\REPO\profiles\Default\BepInEx\config` if you are using r2modman) after launching the game once with the mod installed.

Here is a tree view of the folder and file structure:
- Main folder `config` of BepInEx:
  - `Index154.SpawnConfig.cfg`  =>  The global config of the mod with some general settings. Contains descriptions for each available setting and can be edited conveniently through your mod manager's config editor. [More info here](https://github.com/Index154/REPO_SpawnConfig/wiki/Index154.SpawnConfig.cfg-%E2%80%90-Basic-mod-settings)
    - Subfolder `SpawnConfig`:
      - `SpawnGroups.json`  =>  [More info here](https://github.com/Index154/REPO_SpawnConfig/wiki/SpawnGroups.json-%E2%80%90-How-it-works). I recommend using Notepad++ to edit this file
      - `GroupsPerLevel.json`  =>  [More info here](https://github.com/Index154/REPO_SpawnConfig/wiki/GroupsPerLevel.json-%E2%80%90-How-it-works). I recommend using Notepad++ to edit this file
        - Subfolder `Defaults`:
          - `SpawnGroups-Readonly.json`  =>  This file just exists as a reference and is not meant to be edited! It contains the configs for all groups the game has loaded before your custom config was applied. Enemy groups added by other mods will be found in here as well. The file is overwritten on every game launch
          - `GroupsPerLevel-Readonly.json`  =>  This file just exists as a reference and is not meant to be edited! It contains the vanilla groups per level configs. The file is overwritten on every game launch