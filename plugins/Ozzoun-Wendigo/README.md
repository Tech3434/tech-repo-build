# Wendigo (Le Wendigo)

A new monster for R.E.P.O.: a gaunt antlered skeleton from the frozen woods. Lights dim around it and its eye sockets glow blue.

## Senses
- It **sees** a player in front of it (**110°** field of view, clear line of sight) within **16 m**.
- Through walls it only **hears footsteps**: a **sprinting** player within **12 m**, a **walking** player within **6 m**, a player moving **crouched** within **2 m** (half that from another floor). **Standing still makes no noise.**
- It walks to its prey at **2 m/s**. It never runs.
- When it neither sees nor hears its prey any more, it walks to **the last place it noticed them**, looks around, and **gives up** after **6 s** (or 4 s of searching there). Otherwise it roams the level.

## Frost
- Your frost gauge fills only while it **looks at you**: within **7 m**, inside a **70° cone** around where its head faces, with a clear line of sight. **12 s** at 7 m, **5 s** at 2 m (linear in between).
- From **half** the gauge you are **30% slower**. Once it stops looking at you, a full gauge empties in **3 s**.
- Full gauge: you are **trapped in a block of ice for 5 s**.
- A teammate breaks the ice with **2 hits** (any object thrown or swung at it, 2.5 m/s or more).
- Otherwise the Wendigo comes for you (it always knows where its ice is, within 20 m): its **bite does 45** (and shatters the ice).
- Each player has their own gauge, shown as frost creeping in from the edges of the screen.

## Combat
- It also bites any player it reaches (45, every 2.5 s).
- **Heavy hits** (an object of 2 kg or more at 4 m/s or more) **stun it 5 s**.
- It cannot be held: grabbed with the beam, it tears itself free after 0.5 s and comes for the grabber.
- **350 HP**, tier 3.

## Spawning
Part of the game's normal monster draw (config `PoolWeight`, 100 = as likely as a vanilla monster, 0 = never). Optional extra copy on top (`BonusChance`, off by default).

## Debug
`F6` brings it 4 m in front of you, or spawns it (host only). Off by default: `EnableSpawnKey = true` in the config.

## Configuration
`BepInEx/config/maxime.repo.wendigo.cfg`: every number above (sections `Senses`, `Gaze`, `Frost`), plus the light dimming (7 m, down to 20%).

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Wendigo | Wendigo | Wendigo | Wendigo | Wendigo | Wendigo | Вендиго | Wendigo | ウェンディゴ | 웬디고 | 温迪戈 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Wendigo**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome.

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
