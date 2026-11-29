# Bride (La Mariée)

A new monster for R.E.P.O.: a ghostly bride in a torn veil, who never found her groom. She has a chapel somewhere in the level.

## The bouquet
- She throws her **bouquet** at a player in sight within **12 m**. **Whoever touched it last is the chosen one**: hit by it, or walking over it (1 m).
- The chosen one holds it and can **throw it with G** (configurable) to pass the curse to someone else.
- Anti ping-pong: the thrower **cannot be chosen again for 10 s**; a new chosen one **cannot throw for 1 s**, and she switches to them only after that second.
- **Nobody touches it for 10 s**: she takes it back and throws it again.
- **Bouquet brought into the truck or an extraction point** (held 1.5 s there, or thrown in): she **vanishes for 2 min**.
- **Bouquet thrown on another monster**: she **marries it**, both vanish **2 min**. Once per level.

## The pursuit
- She drifts after the chosen one at **1.6 m/s** and **always knows where they are**. She goes through doors, not walls.
- Within **12 m** and in sight: she **wails 2 s**, then **rushes at 3.5 m/s for 4 s** (15 s between two wails).
- After **120 s** of pursuit she gives up and vanishes **60 s**.

## The chapel
- **Her touch does 50** and takes the chosen one to **her chapel**: a far room she furnishes for herself (carpet aisle with petals, pews, altar with candelabras under a dead-flower arch with cobwebs, four floor candles with real lights, a spectral organ).
- The victim is **held at the altar 20 s**, bound by ghost ribbons, while **the organ plays** (follow the music).
- A teammate coming within **2 m** frees them. Afterwards she vanishes **90 s**.

## Combat
- **Heavy hits** (an object of 2 kg or more at 4 m/s or more) **stun her 5 s**. She cannot be grabbed.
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

Translations were made with AI: corrections from native speakers are welcome.

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
