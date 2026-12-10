## 1.1.2
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.1
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.1.0
- **New look**: rebuilt from scratch. Overlapping carapace plates with worn rims, keels, rolled edges and a row of dorsal spines over ribbed flesh and a pale ribbed belly; glowing sensory pits on its eyeless wedge-shaped head and along its flanks (they all flare when it listens); a slit mouth full of needle teeth, serrated sickle mandibles, two whip feelers; insect legs with spiny femurs, knee and ankle joints, mantis sickles on the front pair, three claws; a ringed tail ending in a barbed stinger.
- **Less punishing** (it felt too aggressive): bite 60 -> 40, pin 3 -> 2.5 s. **After pinning someone it has fed**: it ignores that player for 12 s and patrols away from them (config `SpareTime`).
- Scans every 11 to 16 s (was 8 to 12), warning 1.5 s before (was 1 s), 0.5 s grace (was 0.3 s). Hearing 13 m in the open (was 15) and only 7 m through walls (new, config `RangeThroughWalls`).
- Pounce from 7 m (was 8). Rush 4.5 m/s (was 5.5) and on arrival it now warns before scanning again; patrol 2.6 m/s (was 3), less drawn to the players.
- Your config: values you never changed move to the new defaults; values you changed are kept.

## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.
- Fixed: its sight checks went through walls.

## 1.0.1
- Fixed: its own sound effects did not load in 1.0.0 (only the game's sounds played). They are back.
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Traqueur**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
