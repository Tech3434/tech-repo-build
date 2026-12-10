## 1.0.6
- **Continuous rails**: the rail is now one connected track. Each stretch starts exactly where the last one ended, a new end within 1 m of an old one snaps onto it, and a stretch along an existing rail carries on from the closest point on it, so new and old rails always join.
- **Tall ceilings**: it now rides up to 9 m high (was 6 m) and looks for the ceiling up to 16 m above the floor (was 10 m). Lamps, chains and beam ends in the way (less than 1.5 m wide) no longer count as the ceiling, so it stops riding at normal room height in tall halls.
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.0.5
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.0.4
- No more stacks of rails on the ceiling: riding the same route again (within 1 m sideways) reuses the rail instead of laying a new one beside it, a stretch it hasn't ridden for 90 s retracts, and at most 150 segments show at once. Config `RailLifetime` (0 = rails stay all game) and `RailMaxSegments`.

## 1.0.3
- It now really hurts: before, damage only came from a drop of 2 m or more, which normal ceilings almost never allow, so it mostly just carried players to its prize chute. The claw closing on a player now hurts once (10 damage, config `PinchDamage`), and a player delivered into the "PRIX" hatch is slammed into it (20 damage on landing, `ChuteSlamDamage`, or the drop damage if higher): 30 for a full catch under a normal ceiling.

## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.
- Fixed: it never detected the ceilings, so it ignored the real room heights.

## 1.0.1
- Fixed: its prize chute ("PRIX") could be placed 1.5 m under the floor, only the sign showing.
- Better at leaving rooms: it looks ahead along its path for low door frames, and drops to its lowest height for 4 s when it gets stuck.
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Pince**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
