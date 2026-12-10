## 1.1.2
- **Spawns among the loot, as far as the game's own monsters**: at least 18 m from the closest player (30 m the first time, while everyone is still at the truck), else a level point by the game's rule (first-spawn point, then 18 to 35 m). Before, 15 m.
- **Void kills like vanilla**: its orb is no longer moved to the edge of the pit. It appears where the monster died and the pit launches it back out, like the orbs of the game's own monsters.

## 1.1.1
- It gives up on hidden players: out of its sight for 3 s during a hunt (config `LoseSightTime`), it closes up and pretends to be loot again. Before, it hopped after its target for the whole hunt even when it could not see them.
- **Orb for void kills**: when this monster is killed in a pit, its enemy orb now appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim) instead of down in the pit, out of reach.

## 1.1.0
- **Four disguises**: besides the blue-and-white vase, it can now pass for a **treasure chest** (oak planks, iron straps, brass lock; its lid is the jaw, fake price x1.3), a **mantel clock** (mahogany and brass, its dial splits in two along the middle, x1) or a **piggy bank** (glazed pink pig, its whole back opens up, x0.6). It draws one at each spawn, 25% each by default (config `VaseWeight`, `ChestWeight`, `ClockWeight`, `PiggyBankWeight`, 0 = never). Same creature inside: teeth, tongue and the eye on the roof of the mouth. Each disguise sounds like the loot it imitates, has its own collider and its own bite range. Debug key: each press shows the next disguise.

## 1.0.2
- The page now links to our Discord for feedback, bug reports and ideas. No gameplay change.

## 1.0.1
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Faussaire**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
