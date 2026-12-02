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
