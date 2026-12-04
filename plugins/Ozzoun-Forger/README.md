# Forger (Le Faussaire)

A new monster for R.E.P.O.: a mimic disguised as loot: a blue-and-white vase, a treasure chest, a mantel clock or a piggy bank.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

- **Disguised**: it sits among the loot, gets "discovered" with the same white frame as real valuables, shows up as a valuable dot on the map, behaves like a loose object (push it, knock it over) and shows a juicy fake price (4,000-9,000 $) when grabbed. Mods that detect monsters (e.g. FlashlightRework's flicker) do not see it. Tells: it breathes very slightly, and every 9-18 s its lid clinks on its own.
- **Four disguises**: at each spawn it draws one: the **vase** (fake price 4,000-9,000 $), a **treasure chest** in oak and iron whose lid bites (price x1.3), a **mantel clock** whose dial splits in two (x1) or a **piggy bank** whose back opens up (x0.6). Each one sounds like the loot it imitates. 25% each by default.
- **Reveal**: hold it for 0.35 s (or hit it) and the jaws snap open, yanking the grabber in and biting (20 damage).
- **Hunt**: its map dot vanishes and it hops after its target for 9 s (4.2 m/s), biting on contact. It leaps over steps, rims and low obstacles, and pounces at players standing on crates or behind low walls. **Hiding works**: out of its sight for **3 s** (config `LoseSightTime`), it gives up early. Then it closes up and pretends to be loot again.
- **Weak spots**: 80 HP, can be stunned by heavy hits, drops an enemy orb when killed.

**Spawning**: it is part of the game's normal monster draw: it takes the place of a vanilla monster, never adds one, and is as likely as a standard vanilla monster (config `PoolWeight`, 100; 0 = never). An optional extra copy on top of the level's monsters exists (`BonusChance`, off by default). It hides next to a valuable at least 15 m from the players. When it respawns, it reappears next to other loot.

The model, texture and animations are generated in code: no asset bundle.
Everyone in the lobby needs the mod. Requires REPOLib.

## Config (BepInEx/config/maxime.repo.faussaire.cfg)
PoolWeight (normal draw), BonusChance (extra copy), difficulty tier (orb size), health, bite damage, pull force, hunt duration/speed, reveal delay, fake price range, weight of each disguise (`VaseWeight`, `ChestWeight`, `ClockWeight`, `PiggyBankWeight`, 0 = never).
Debug: the host can press **F10** in a level to bring the level's Forger 2.5 m in front of them, or spawn it if the level has none; each press switches it to the next disguise. Off by default: set `EnableSpawnKey = true` in the config to use it.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Forger | Faussaire | Fälscher | Falsificador | Falsario | Falsário | Фальсификатор | Fałszerz | 贋作師 | 위조범 | 伪造者 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Faussaire**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
