# Stalker (Le Traqueur)

A new monster for R.E.P.O.: a blind, armoured hunter on four high-kneed insect legs. Overlapping carapace plates with dorsal spines, an eyeless wedge-shaped head studded with glowing sensory pits (more of them along its flanks), a slit full of needle teeth, serrated mandibles, whip feelers, mantis sickles on its front legs and a barbed tail. It hears movement.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

## The scan
- Every **11 to 16 s** it stops and **scans for 2 s**.
- **Warning 1.5 s before**: its pits light up and its clicks speed up.
- During a scan (after a **0.5 s** grace), it hears every player moving faster than **1.2 m/s** (speed averaged over 0.3 s) within **13 m** in the open, or within **7 m** through walls. Standing still is safe.
- **Held objects** are never heard. **Thrown or falling objects** faster than **3 m/s** are: use them as decoys.

## The attack
- Heard something **within 7 m** with a clear line: a 0.25 s crouch, then it **pounces**.
- A pounce that lands on a player **pins** them **2.5 s** with a **bite of 40**. Then it has fed: it **ignores that player for 12 s** and patrols away from them.
- A pounce that catches nothing: it **sniffs 4 s** where it landed.
- Heard something farther: it **rushes** there (4.5 m/s) and **scans again** on arrival, with the usual warning.
- Patrol speed **2.6 m/s**, often towards where the players are.

## Counterplay
- A **heavy hit while it pins someone** (an object of 2 kg or more at 4 m/s or more) **stuns it 4 s** and frees the victim.
- It cannot be held: grabbed with the beam, it thrashes free after 0.5 s.
- **300 HP**, tier 3.

## Spawning
Part of the game's normal monster draw (config `PoolWeight`, 100 = as likely as a vanilla monster, 0 = never). Optional extra copy on top (`BonusChance`, off by default).

## Debug
`F5` brings it 4 m in front of you, or spawns it (host only). Off by default: `EnableSpawnKey = true` in the config.

## Configuration
`BepInEx/config/maxime.repo.traqueur.cfg`: every number above. Updating from 1.0.x moves the values you never changed to the new defaults; values you changed are kept.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Stalker | Traqueur | Pirscher | Acechador | Segugio | Perseguidor | Следопыт | Tropiciel | 追跡者 | 추적자 | 追猎者 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Traqueur**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
