## 1.1.2
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.1
- The dolls let go of hidden players, like the vanilla monsters: a doll only goes for a player it perceives (line of sight up to 20 m, 10 m when they crouch, 5 m when they crawl, or within 2 m when they are not crawling). Out of its sight for 4 s, it goes to where it last saw them and gives up there, or after 6 more seconds of searching. Nobody in sight: it roams. Before, every doll always went for the nearest player, wherever they were. Config `[Hunt] SightRange`, `LoseSightTime`, `SearchTime`.
- **Orb for void kills**: a doll that falls into a pit (more than 6 m) is still destroyed whole, but it now drops the orb when it is the last doll of its family, on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit. Also fixed: when the last doll alive was one of the extra dolls born from a split, it dropped no orb at all.

## 1.1.0
- **The wind-up key**: it runs on a spring. A full spring lasts 20 s of chasing (large), 15 s (medium) or 10 s (small); it slows over the last quarter, then runs down: it stops, slumps, and rewinds itself on the spot for 3 s, harmless. Grab it by the key with your beam: the key spins backwards, it can't strike, its spring empties in 1.5 s and, as long as you hold on, it can't rewind while your teammates hit it (8 s per stop, then it shakes everyone off and its key can't be held for 8 s). New sounds: ratchet, run-down music box, spring twang. The key is bigger, easier to aim at. Config section `[WindUp]`.
- **Break the little ones by hand**: the medium and small dolls are carried by one player, like a gnome. Grabbing one stuns it, and slamming it into the floor, a wall or furniture breaks it (medium: 15 / 30 / 48 damage for a light knock / slam / hard slam; small: 10 / 20 / 32). Before, they took two players to lift and several rounds of a weapon. The large doll still takes 2 players. Config `[Counterplay] InnerDollsByHand`, `MediumSlamDamage`, `SmallSlamDamage`.

## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.

## 1.0.1
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Matriochka**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
