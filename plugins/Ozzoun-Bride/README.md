# Bride (La Mariée)

A new monster for R.E.P.O.: a corpse bride who never found her groom. Grey-blue gaunt face, glowing pinpoint eyes, black tear streaks and a hanging jaw, long wet black hair under a crown of wilted roses, a long lace-edged veil, a laced corset bodice with a lace ruffle, a folded satin gown under a torn tulle overskirt going grey with mould at the hem, a sash with a big bow, tattered lace cuffs, black nails, a bouquet of dead roses. She has a chapel somewhere in the level.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

## The bouquet
- She throws her **bouquet** at a player in sight within **12 m**. **Whoever touched it last is the chosen one**: hit by it, or walking over it (1 m).
- The chosen one holds it and can **throw it with G** (configurable) to pass the curse to someone else.
- Anti ping-pong: the thrower **cannot be chosen again for 10 s**; a new chosen one **cannot throw for 1 s**, and she switches to them only after that second.
- **Nobody touches it for 10 s**: she takes it back and throws it again.
- **Bouquet brought into the truck or an extraction point** (held 1.5 s there, or thrown in): she **vanishes for 2 min**.
- **Bouquet thrown on another monster**: she **marries it**, both vanish **2 min**. Once per level.

## The pursuit
- She drifts after the chosen one at **1.6 m/s**. She goes through doors, not walls.
- **Hiding works**, like with the vanilla monsters: she only follows the chosen one while she perceives them, with a clear line of sight within **25 m**, **12 m** if they crouch, **6 m** if they crawl, or within **2 m** unless they crawl. Out of her sight for **4 s**, she goes to where she last saw them and gives up there, or after **6 s** more of searching: she sobs and vanishes **60 s**. Config `SightRange`, `LoseSightTime`, `SearchTime`.
- Within **12 m** and in sight: she **wails 2 s**, then **rushes at 3.5 m/s for 4 s** (15 s between two wails).
- After **120 s** of pursuit she gives up and vanishes **60 s**.

## The chapel
- **Her touch does 10** and takes the chosen one **with her** to **her chapel**: a far room she furnishes for herself (carpet aisle with petals, pews, altar with candelabras under a dead-flower arch with cobwebs, four floor candles with real lights, a spectral organ). She clears the room first: its plain furniture (tables, chairs, shelves and what stands on them) disappears for every player, and loot standing there is set down beside the chapel. Doors, cabinets, lights on the walls, traps and the room's structure stay. She never picks a room with a hole in the floor where the ceremony takes place (from 1.5 m left to 1.7 m right of the aisle, over its whole length): the floor is checked every 0.5 m.
- **The ceremony**: you appear with her at the bottom of the aisle, bound by ghost ribbons, a ribbon running from her hand to your wrists, while **the organ plays** (follow the music). She walks you up the aisle at **0.8 m/s** (slower on a short aisle: the walk lasts at least **6 s**), turns to you at the altar and **lifts her veil** (**2.5 s**), then **kisses you** (**2.5 s**): **40 damage** drained over the kiss, **never deadly** (it stops at 1 HP).
- A teammate coming within **2 m** of you, or a **heavy hit** on her, stops the ceremony at any moment. Afterwards she vanishes **90 s**.

## Combat
- **Heavy hits** (an object of 2 kg or more at 4 m/s or more) **stun her 5 s**; during the ceremony, one frees her victim. She cannot be grabbed.
- **200 HP**, tier 2.

## Spawning
Part of the game's normal monster draw (config `PoolWeight`, 100 = as likely as a vanilla monster, 0 = never). Optional extra copy on top (`BonusChance`, off by default).

## Debug
`F3` brings her 4 m in front of you, or spawns her (host only). Off by default: `EnableSpawnKey = true` in the config.

## Configuration
`BepInEx/config/maxime.repo.mariee.cfg`: every number above, and the throw key.

## Languages
The name shown when you grab it and its on-screen messages follow the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Bride | Mariée | Braut | Novia | Sposa | Noiva | Невеста | Panna Młoda | 花嫁 | 신부 | 新娘 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Mariee**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
