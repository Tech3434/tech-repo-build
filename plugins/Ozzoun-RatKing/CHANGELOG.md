## 1.1.3
- **Bare-handed kill**: slamming it while held (or right after a throw) now also uses the game's own impact detection, the one that breaks a vase you bash. A heavy hit deals SlamDamage (40), a medium hit half (20), 120 HP: 3 heavy slams. Before, only a hit at 4 m/s or more counted, too fast for most slams with the beam.
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.2
- Inside the walls it only follows players it hears (within 20 m, config `NoticeRange`), goes to where it last heard someone and forgets them after 8 s (`ForgetTime`); otherwise it roams. Before, it crept after the nearest player within 60 m wherever they were.
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.1.1
- Slam it: held with the beam, smashing it into the floor, a wall or furniture at 4 m/s or more deals 40 damage (120 HP: 3 slams). Config `SlamDamage`, `SlamSpeed`.
- Fixed: let go or thrown, it bounced off the floor and floated away (it has no gravity, it lives in the walls). Now it drops like a weight, doesn't bounce, lies dazed 1.2 s and only then scurries off to a wall from where it landed.

## 1.1.0
- **New look**: rebuilt from scratch. 24 proper rats (one smooth body with haunches, a narrow neck and cheeks, dark back and pale belly fur, pink nose, cupped ears, red beady eyes, yellow incisors, pink paws and long feet, long ringed scaly tails, whiskers; some bare their teeth) whose tails really knot together around a filthy matted core, with a bottle cap, a bone and straw caught in it. The biggest one sits on top and wears a tiny tarnished crown set with red stones.
- The rats of the waves use the new rat too, kept light (under 1,000 triangles each) so a wave of 70 stays cheap to draw.
- **It can be carried**: while it is out, one player can grab and carry it (it used to wriggle free at once). Held, it cannot get back into its wall; it wriggles free after 5 s, longer when several players hold it (config `HoldTime`, 0 = cannot be held).
- **It flees into a wall** instead of vanishing on the spot: when its time out is over, or as soon as it is let go, it scurries to the nearest wall (from wherever it was carried) and burrows into it head first.

## 1.0.2
- Fixed: its wall checks ignored the walls, so it couldn't settle inside them and fell back on the floor.

## 1.0.1
- Fixed: its own sound effects did not load in 1.0.0 (only the game's sounds played). They are back.
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Roi des rats**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
