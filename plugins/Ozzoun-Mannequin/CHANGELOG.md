## 1.1.3
- **Carried like an object**: while held, the game's follow forces are switched off, it stays stunned and it weighs 2 kg. It no longer feels tied to the floor: it tips, swings and flies like a loose object.
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.2
- It lets go of hidden players, like the vanilla monsters: it only picks and keeps a prey it perceives (line of sight from its head up to 30 m, 15 m when they crouch, 7.5 m when they crawl, or within 2 m when they are not crawling). Out of its sight for 5 s, it goes to where it last saw them and loses interest there (BoredTime), or after 8 more seconds of searching. Nobody in sight: it wanders. Before, it went for the nearest player within 60 m wherever they were. Config `SightRange`, `LoseSightTime`, `SearchTime`.
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.1.1
- It can really be carried now: grabbing it makes it go limp, like a gnome (it used to stay anchored upright). It tips, swings and can be thrown; dropped, it lies there 2 s before getting back up (a stuck one stands back up on its own after 2.5 s).
- Slam it: held (or thrown less than 1 s ago), smashing it into a wall, the floor or furniture at 6 m/s or more counts as a heavy hit and breaks a limb; 3 = dead. Config `SlamSpeed` (0 = off).

## 1.1.0
- **New look**: rebuilt from scratch. Aged carved beech with real wood grain instead of a plain varnish; anatomical blocks (briefs-shaped pelvis, abdomen, chest with pectorals, collarbones and shoulder blades); lathe-turned limbs with rings; darker walnut ball joints held by brass hinge pins; fully articulated hands (three-segment fingers and a thumb); carved feet with toes; an egg head carved with the faint hint of a face (brow, hollow eyes, nose, chin) and a long crack. Tailor's work in progress on it: a torn muslin toile pinned to the chest, chalk marks, a measuring tape round the neck, glass-headed pins, a price tag on the wrist, an inventory number stamped on the back and a brass stand socket.
- **One player can carry it**: frozen, a single player now grabs and carries it with the beam (before, it took two players pulling until it let go). It shakes free after 10 s, longer when several players hold it (config `HoldTime`).

## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.
- Fixed: looking at a wall it stood behind froze it as if you saw it (walls were ignored by the check).

## 1.0.1
- Fixed: its own sound effects did not load in 1.0.0 (only the game's sounds played). They are back.
- Fixed: it could still slide a few steps once looked at (its walking momentum). It now stops dead the moment someone looks at it.
- Several Mannequins hunting the same player come from different sides instead of walking inside each other.
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Mannequin**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
