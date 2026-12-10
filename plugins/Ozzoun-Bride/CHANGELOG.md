## 1.1.4
- **Spawns as far as the game's own monsters**: the first time at the level's first-spawn point, then at a level point at least 18 m from the closest living player and within 35 m of someone (the game's rule). Before, it could appear 15 m from a player, or even closer once the level got crowded.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.3
- **No more chapel over a pit**: she could pick a room with a hole in the floor, and with the altar or the aisle over the void, the ceremony ended in a fall to death. Her chapel spot now needs solid floor (level geometry within 0.4 m of the altar's height) every 0.5 m, from 1.5 m left to 1.7 m right of the aisle over its whole length, plus exactly under the altar, the aisle start and the chosen one's spots. Holes elsewhere in the room lower its score.

## 1.1.2
- She lets go of hidden players, like the vanilla monsters: she only keeps after the chosen one while she perceives them (line of sight up to 25 m, 12 m when they crouch, 6 m when they crawl, or within 2 m when they are not crawling). Out of her sight for 4 s, she goes to where she last saw them and gives up there, or after 6 more seconds of searching: she sobs and vanishes for GiveUpTime (60 s). Without a chosen one she drifts toward a player she perceives, or wanders. Before, she always knew where the chosen one was, for up to 2 minutes. Config `SightRange`, `LoseSightTime`, `SearchTime`.
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.1.1
- **A real ceremony**: she no longer just leaves you at the altar. Her touch (10 damage, was 50) takes you **with her** to the bottom of her chapel's aisle; bound by ghost ribbons, a ribbon from her hand to your wrists, she walks you up the aisle to the organ (0.8 m/s, at least 6 s), turns to you at the altar and lifts her veil (2.5 s), then **kisses you** (2.5 s): 40 damage drained over the kiss, never deadly (it stops at 1 HP). New kiss sound, new on-screen messages in the 21 languages.
- A teammate within 2 m of the victim, or now a heavy hit on her, stops the ceremony at any moment. Config: `AisleSpeed`, `VowsTime`, `KissTime`, `KissDamage` (`HoldTime` is gone); a `TouchDamage` you never changed moves to 10.

## 1.1.0
- **New look**: rebuilt from scratch. A gaunt grey-blue face carved with deep sockets, hollow cheeks and a nose, pinpoint glowing eyes, dark rings and black tear streaks, teeth and a hanging jaw; long wet black hair; a crown of real wilted roses and leaves; a long veil with a lace border; a laced corset bodice with boning and a lace ruffle off the shoulders, lace cap sleeves; a full satin gown with deep folds under a torn tulle overskirt, both going grey with mould towards the hem; a sash with a big bow and long trailing tails, a corsage of dead roses; thin bony arms with tattered lace cuffs, long fingers with black nails. Her bouquet: nine wilted roses, leaves, dried baby's breath, a lace wrap and ribbons.
- **The chapel too**: a red runner with gold borders and a damask pattern, pews with slatted backs, scrolled carved ends and kneelers, a stone altar with carved gothic panels and a lace cloth, candelabras and wrought-iron candlesticks with dripping wax, a twisted iron arch wound with a vine, dead roses and leaves, a carved organ with pipe mouths and pedals, curled rose petals on the floor. Same sizes as before, so the room clearing and placement are unchanged.
- Fixed: she held her bouquet upside down.

## 1.0.4
- She clears the chapel room instead of working around it: the room's plain furniture standing where the chapel goes (tables, chairs, shelves, and the plates, books or candles on them) disappears for every player, and loot standing there is set down beside the chapel, unbroken. Doors, cabinets with doors, wall lights, traps, stairs, railings and pillars are never touched; rooms where those would stand in the aisle are still avoided.

## 1.0.3
- The chapel now goes in an empty room: rooms with furniture in the aisle (a dining table, shelves, chairs...) are strongly avoided, and a pew, candle or the organ that would still stand inside furniture is left out or moved to the other side.

## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.
- Fixed: her chapel was never built ("No room for the chapel"), so her touch only did a plain hit instead of taking you to the altar. Her sight no longer goes through walls either.

## 1.0.1
- Fixed: its own sound effects did not load in 1.0.0 (only the game's sounds played). They are back.
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Mariee**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
