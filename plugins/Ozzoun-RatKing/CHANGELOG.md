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
