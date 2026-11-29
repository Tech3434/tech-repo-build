# Matryoshka (La Matriochka)

A new monster for R.E.P.O.: a giant Russian nesting doll in lacquered metal, with a brass wind-up key in its back. It rolls toward you, rocking from side to side, with the mechanical laugh of an old automaton. Its painted face gets less sweet with each size.

## Division
- Below **50%** health it shakes, its top half lifts (**0.8 s**), then it splits into **two** smaller, faster dolls.
- **1 large → 2 medium → 4 small.** The opened halves stay on the floor for a few seconds.
- The **small ones** go for **valuables first** (within 15 m): every bite breaks part of the item. They only hunt players when no loot is nearby.
- Only the **last** doll of a family drops the orb.

| Size | Health | Speed | Damage |
|---|---|---|---|
| Large (1.6 m) | 300 | 1.5 m/s | 25 |
| Medium (1.0 m) | 100 | 3 m/s | 15 |
| Small (0.55 m) | 30 | 5 m/s | 5 per hit |

## Counterplay
- **One big hit**: a lethal hit kills it before it can split. Heavy objects (**≥ 3 kg**) thrown at **≥ 5 m/s** deal **mass × speed × 4** damage: a cart thrown hard can one-shot the large doll.
- **The 0.8 s window**: you can still finish it while it is opening.
- **Pits**: a fall of more than **6 m** destroys it whole: no split and no orb.

## Spawning
It is part of the game's normal monster draw: it takes the place of a vanilla monster, never adds one, and is as likely as a standard vanilla monster (config `PoolWeight`, 100; 0 = never). An optional extra copy on top of the level's monsters exists (`BonusChance`, off by default).

## Debug
`F7` spawns it in front of you, or brings back the existing one (host only). Off by default: set `EnableSpawnKey = true` in the config to use it.

## Configuration
`BepInEx/config/maxime.repo.matriochka.cfg`: spawn chance, health / speed / damage for each size, split threshold, opening time, valuable range, impact thresholds and factor, pit height, debug key.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Matryoshka | Matriochka | Matrjoschka | Matrioska | Matrioska | Matrioska | Матрёшка | Matrioszka | マトリョーシカ | 마트료시카 | 套娃 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Matriochka**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome.

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
