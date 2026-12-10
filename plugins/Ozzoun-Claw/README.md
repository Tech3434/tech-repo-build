# Claw (La Pince)

A new monster for R.E.P.O.: a fairground claw machine riding rails just under the ceiling, all neon and light bulbs, playing a little arcade tune while it moves. You hear it before you see it. It lays its rail on the ceiling wherever it goes, as one connected track, so its route shows: a route it rides again reuses the same rail, and a stretch it hasn't ridden for 90 s retracts (at most 150 m of rail at once). Under a tall ceiling it rides up to 9 m high (lamps and beams in the way don't count as the ceiling).

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

## The grab
- Picks a **player in sight** or the **biggest valuable** within **10 m** (65% player / 35% loot when both are there).
- **Warning**: neons turn red and it beeps **3 times** (1.2 s), then the claw drops at **6 m/s**.
- **35%** of catches slip out after a short lift (1-1.5 m), like a rigged arcade claw: "game over" jingle.
- Otherwise it lifts its catch up to **6 m** (less under a lower ceiling) and carries it at **3 m/s** to **another monster** within 40 m, or to its **prize chute**: a neon "PRIX" hatch in a far room. Then it lets go.
- **Pinch**: the claw closing on a player hurts once, **10 damage**, even if they slip out afterwards.
- **Prize chute**: a player delivered into the "PRIX" hatch is slammed down into it: **20 damage** on landing (or the drop damage if higher). A full catch costs **30** under a normal ceiling.
- **Drop damage**: dropped anywhere else from **2 m** or more, 8 x height, 15 to 50 (6 m = 48).
- **6 s** cooldown between catches.

## Counterplay
- **Tug of war**: each teammate holding the victim with the beam slows the carriage by 40%. **2 players** holding for **2 s** (cumulative) and it lets go; no drop damage if someone is holding the victim.
- **The motor**: the glowing orange coils are its **only hitbox** (thrown objects, weapons, guns). Every hit shuts it down for **15 s** (neons off, claw open): whatever it holds falls.
- **150 HP**.

## Spawning
It is part of the game's normal monster draw: it takes the place of a vanilla monster, never adds one, and is as likely as a standard vanilla monster (config `PoolWeight`, 100; 0 = never). An optional extra copy on top of the level's monsters exists (`BonusChance`, off by default).

## Debug
`F8` brings it above a point 4 m in front of you, or spawns it (host only). Off by default: set `EnableSpawnKey = true` in the config to use it.

## Configuration
`BepInEx/config/maxime.repo.pince.cfg`: every number above.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Claw | Pince | Greifarm | Garra | Artiglio | Garra | Клешня | Chwytak | クレーン | 집게 | 铁爪 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Pince**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
