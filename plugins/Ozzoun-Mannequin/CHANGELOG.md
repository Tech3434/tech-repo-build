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
