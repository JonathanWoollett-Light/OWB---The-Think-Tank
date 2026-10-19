# [OWB - The Think Tank](https://steamcommunity.com/sharedfiles/filedetails/?id=3342313594)
*A submod for [Old World Blues](https://steamcommunity.com/sharedfiles/filedetails/?id=2265420196)*

![Steam Subscriptions](https://img.shields.io/steam/subscriptions/3342313594)
![Steam Favorites](https://img.shields.io/steam/favorites/3342313594)
![Steam Update Date](https://img.shields.io/steam/update-date/3342313594)

## Local installation

To develop or play the local copy of the mod (instead of the Steam Workshop version):

1. Subscribe to [Old World Blues](https://steamcommunity.com/sharedfiles/filedetails/?id=2265420196)
   (this mod depends on it).
2. If you cloned the repository somewhere other than `C:\Users\jonat\code\OWB---The-Think-Tank`, edit
   the `path` line in [`owb_the_think_tank_local.mod`](owb_the_think_tank_local.mod) to point at
   this repository's `mod_folder` (use forward slashes, e.g. `path="C:/path/to/repo/mod_folder"`).
3. Copy `owb_the_think_tank_local.mod` into the Paradox mod directory:
   ```
   copy owb_the_think_tank_local.mod "%USERPROFILE%\Documents\Paradox Interactive\Hearts of Iron IV\mod\"
   ```
4. Open the Hearts of Iron IV launcher. Create a playset with *Old World Blues* followed by
   *OWB - The Think Tank (Local)*. Don't also enable the Workshop version of the Think Tank.

Changes to files in `mod_folder` take effect the next time the game is started. Copy the `.mod`
file again only if you change it (e.g. its `path`). Keep its `version` and `supported_version` in
step with `mod_folder/descriptor.mod`.

## Update process

1. Get [WinMerge](https://winmerge.org/)
2. Go through every file in the mod and compare to OWB files, updating mod files.
   Don't worry about being too thorough here, just check every file for obvious easy things to
   update, smaller thhings can be fixed in play testing.
  1. Set 1st folder as `C:\Program Files (x86)\Steam\steamapps\workshop\content\394360\2265420196\`
  2. Set 2nd folder as `mod_folder\`
  3. Untick `View > Show Left Unique Items`.
  4. **Optional:** Right click each item, and click `Hide Item` as you go through them to keep track of progress.
  5. **Optional:** If you need to move a file, copy the contents, delete the old file, create the new file in the mod, then right click and `Refresh Selected` the subdirectory with the file in winmerge.
  6. Delete the `.bak` files after.
3. Play game to test.
4. Done.

## Plan

### Very High Priority

- need to do another playthrough to re-balance things
- focus icons for attacking tar walkers and ouroboros are duplicated and wrong. Fix this.
- tnk and lul when ai controlled seem to never train new units likely bug in base mod, this should be fixed in recent update, test this.
- add custom intelligence agency icon
- add robot agents portraits

### High Priority

- add post-ces/ncr war alien invasion
- add post-ces/ncr war civil war
- add focuses that give civ/mils in capital (maybe some missions that allow economic raids with neighbours to steal civs/mils)
- balance robo-scorpions and other units so think tank is forced to have a varied army e.g. also using infantry (lobotomites).

### Medium Priority

- add these guns https://fallout.fandom.com/wiki/Category:Old_World_Blues_weapons
- change convergance to be a decision category with a bunch of missions that spawn negative events related to the convergance (e.g. lobotomites escapes, robots self destruct, factories deconstructs itself, etc.) to give a more impactful feeling of things falling apart.
- G.E.V should have a nice decision category image
- should add 1 more focus and/or mission before giving claim against each small neighbor that allows a mission to destabilize them so you can beat them early and early war is more viable
- need to add more motivation to engage in earlier wars and have fun as tnk should add extra expeditions which need wars and gives clear good rewards
- add content that is works with the enclave mod
  - if player is playing enclave have think tank spawn, take-over mojave from whoever (brotherhood, ncr, ceasar, vegas) and basically be a very strong turtley vegas that blocks enclave from hoover dam making their life a bit harder, maybe also add fun decisions category.
  - if player is think tank they can follow a focus sub-tree that decides whether to fight or work with enclave

### Low Priority

- when triggering the broken mojave event which the "Almost makes you wish for a nuclear winter" it would be fun to play an audio clip of the npc saying "patrolling the mojave almost makes you wish for a nuclear winter".
- Make AI Think Tank more interesting
  - Always beats Mojave Brotherhood
  - Spawn with more units
  - Code AI path through focus tree
- add a blowing up the hoover damn decisions/focus (bc whole point is for the think tank is that they fck around and find out)
- a new countries (aliens, dwemer and vikings) for expeditions paths
- use better decisions/mission icons
- should add later focus after allying vegas that allows backstabbing them
- add more narrative events, could add a diplomatic tree where you send crazy robots to annoy other people and give them small debuffs or buffs could be funny
