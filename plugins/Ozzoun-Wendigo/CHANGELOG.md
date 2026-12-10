## 1.1.2
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.1
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.1.0
- **New look**: rebuilt from scratch. Elk skull with deep orbits, pinpoint glowing eyes, nasal cavity and fangs; huge gnarled antlers with many tines, torn velvet strips, bone charms, frost and icicles; grey skin shrink-wrapped over ribs, spine and shoulder blades; a shaggy fur ruff over a stitched hide cape, a tooth necklace with a small skull; long knuckled fingers going black with frostbite, black claws; furred thighs and shoulders; cloven hooves; a faceted ice block.
- **Less relentless** (it felt too aggressive): bite 45 -> 30, every 3 s instead of 2.5 s. **After biting someone it has fed**: it walks away from them and leaves them alone for 10 s, its gaze no longer freezing them meanwhile (config `SpareTime`).
- Senses: sight 16 -> 14 m and 110 -> 100 degrees; hears sprinting 12 -> 10 m, walking 6 -> 4 m, crouching 2 -> 1.5 m; gives up after 5 s instead of 6.
- Frost: gaze range 7 -> 6 m, the gauge fills in 15 s at range (was 12) and 7 s up close (was 5), empties in 2.5 s (was 3), slows by 20% from half (was 30%); the ice holds 4 s (was 5).
- 350 -> 300 HP.
- Your config: values you never changed move to the new defaults; values you changed are kept.

## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.
- Fixed: its sight and its gaze went through walls (its own body shares the walls' layer, and masking it out masked the walls out too).

## 1.0.1
- Fixed: its own sound effects did not load in 1.0.0 (only the game's sounds played). They are back.
- Rebalanced: it no longer senses everyone through walls. It sees you in front of it (110°, 16 m) and hears footsteps through walls (sprinting 12 m, walking 6 m, crouched 2 m, standing still = silent). It loses you after 6 s out of sight and silent (it checks the last place it noticed you first).
- Rebalanced: the frost gauge fills only while it looks at you (70° cone, 7 m, was 10 m in any direction) and empties in 3 s (was 5 s).
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Wendigo**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
