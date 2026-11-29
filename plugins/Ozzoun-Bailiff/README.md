# Bailiff (L'Huissier)

A new monster for R.E.P.O.: a tall, thin robot in a three-piece suit and bowler hat, with a briefcase and a rubber stamp instead of a right hand. TAXMAN's collection agent: it does not want to kill you, it wants what you carry.

- **Target**: it ignores empty-handed players and always goes for the most expensive loot in the level, held or lying around (cart included). Already-seized loot comes first. 2.2 m/s, it never runs.
- **Inspection**: carry loot within 3 m of it, in its sight, for 3 s and it stamps it **SAISI**: a red seal appears, the item loses 40% of its value and becomes twice as heavy. Loose loot gets stamped when it reaches it.
- **Confiscation**: if it touches a seized item (even in your hands), it shoves it into its briefcase and walks it to its archive room (the spot farthest from the truck, marked by a giant SAISI stamp on the floor), where you can go and get it back.
- **With InternalRevenueStorage**: if you have stored items, it seizes the whole bag.
- **Counterplay**: break its line of sight, drop the item (it moves on to the next), or hit it with a heavy object thrown at full speed (3 kg+ at 4 m/s+): stunned for 6 s. Shake a seized item hard for about 2 s and the seal tears off: it is light again and cannot be confiscated, but the 40% are lost. It pauses (nothing lost) while the Bailiff watches the item from within 6 m. Everyone sees the seal shaking loose, and a reminder shows up when you pick up a sealed item. If the Bailiff dies, all its seals fall off.
- **Contempt of court**: attack it from the front and it swings its briefcase (15 damage) and fines you: 60% speed for 4 s.
- **Killing it** (250 HP): the briefcase bursts open and gives back what it was carrying, plus an enemy orb.
- **Don't grab him**: grabbing him with the beam makes him angry. He breaks free and hunts the grabber at 4.5 m/s, swinging his briefcase every 1.5 s (25 damage), until shaken off: 5 s out of his sight (doors, tables and heavy furniture count) or 25 m away (60 s max). Hidden where his briefcase can't reach you (under a table, behind a heavy crate) for 3 s, he gives up.
- **Spawning**: it is part of the game's normal monster draw: it takes the place of a vanilla monster, never adds one, and is as likely as a standard vanilla monster (config `PoolWeight`, 100; 0 = never). An optional extra copy on top of the level's monsters exists (`BonusChance`, off by default).

The model, texture and animations are generated in code: no asset bundle.
Everyone in the lobby needs the mod. Requires REPOLib.

## Config (BepInEx/config/maxime.repo.huissier.cfg)
PoolWeight (normal draw), BonusChance (extra copy), tier, health, counter damage, fine, stun (duration, minimum mass and speed), walk speed, inspection range/time, value loss, mass multiplier, seal tearing time, IRS bag seizure.
Debug: the host can press **F11** in a level to bring the Bailiff 3 m in front of them, or spawn it if the level has none. Off by default: set `EnableSpawnKey = true` in the config to use it.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Bailiff | Huissier | Gerichtsvollzieher | Alguacil | Ufficiale Giudiziario | Oficial de Justiça | Пристав | Komornik | 執行官 | 집행관 | 执行官 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Huissier**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome.

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
