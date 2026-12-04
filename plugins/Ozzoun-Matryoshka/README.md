# Matryoshka (La Matriochka)

A new monster for R.E.P.O.: a giant Russian nesting doll in lacquered metal, with a brass wind-up key in its back. It rolls toward you, rocking from side to side, with the mechanical laugh of an old automaton. Its painted face gets less sweet with each size.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

## Division
- Below **50%** health it shakes, its top half lifts (**0.8 s**), then it splits into **two** smaller, faster dolls.
- **1 large → 2 medium → 4 small.** The opened halves stay on the floor for a few seconds.
- The **small ones** go for **valuables first** (within 15 m): every bite breaks part of the item. They only hunt players when no loot is nearby.
- Only the **last** doll of a family drops the orb.

## Hiding
- Like the vanilla monsters, a doll only goes for a player it perceives: clear line of sight within **20 m**, **10 m** if they crouch, **5 m** if they crawl, or within **2 m** unless they crawl. Nobody in sight: it roams.
- Out of its sight for **4 s**, it goes to where it last saw you and gives up there, or after **6 s** more of searching. Config `[Hunt] SightRange`, `LoseSightTime`, `SearchTime`.

| Size | Health | Speed | Damage |
|---|---|---|---|
| Large (1.6 m) | 300 | 1.5 m/s | 25 |
| Medium (1.0 m) | 100 | 3 m/s | 15 |
| Small (0.55 m) | 30 | 5 m/s | 5 per hit |

## The wind-up key
It runs on a spring, and the brass key in its back shows it.
- **The spring runs down**: a full spring lasts **20 s** of chasing for the large doll, **15 s** for a medium, **10 s** for a small. Over the last quarter it slows down (to **40%** speed at the end), the key turns slower and its laugh sags like a tired music box.
- **Run down**: it stops dead and slumps forward (**0.6 s**), then rewinds itself on the spot for **3 s**, ratchet ticking, key spinning. It does not move or hit meanwhile: your window to hit it, or to run.
- **Grab the key**: hold it by its back, around the key, with your beam. The key spins backwards: it stops turning toward you and cannot strike, its spring empties in **1.5 s**, and it runs down. As long as you keep holding, it **cannot rewind**: it strains in place while your teammates hit it.
- **Not forever**: after **8 s** of holding (per stop) its spring jerks the key free with a twang and it shakes off everyone holding it; its key can't be held again for **8 s**.
- Mostly a tool against the **large doll**, which one player can't lift: the medium and small ones are grabbed whole and smashed (below). Every split gives the new dolls a full spring.

## Counterplay
- **Break the little ones by hand**: the medium and small dolls are carried by **one player**, like a gnome. Grabbing one stuns it, and slamming it into the floor, a wall or furniture breaks it: **15 / 30 / 48** damage (light knock / slam / hard slam) on the medium (100 HP: 2 slams open it), **10 / 20 / 32** on the small (30 HP: 2 slams or 1 hard slam). No need to empty a weapon on them. The large doll still takes 2 players to lift.
- **One big hit**: a lethal hit kills it before it can split. Heavy objects (**≥ 3 kg**) thrown at **≥ 5 m/s** deal **mass × speed × 4** damage: a cart thrown hard can one-shot the large doll.
- **The 0.8 s window**: you can still finish it while it is opening.
- **Pits**: a fall of more than **6 m** destroys it whole, without splitting. If it was the last doll of its family, its orb appears on the edge of the pit (where it last stood over a floor, about 1.2 m back from the rim).

## Spawning
It is part of the game's normal monster draw: it takes the place of a vanilla monster, never adds one, and is as likely as a standard vanilla monster (config `PoolWeight`, 100; 0 = never). An optional extra copy on top of the level's monsters exists (`BonusChance`, off by default).

## Debug
`F7` spawns it in front of you, or brings back the existing one (host only). Off by default: set `EnableSpawnKey = true` in the config to use it.

## Configuration
`BepInEx/config/maxime.repo.matriochka.cfg`: spawn chance, health / speed / damage for each size, split threshold, opening time, one-player carry and slam damage of the inner dolls, wind-up spring (`[WindUp]`: spring length per size, rewind time, unwind time, key hold limit and cooldown, or off), valuable range, impact thresholds and factor, pit height, debug key.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Matryoshka | Matriochka | Matrjoschka | Matrioska | Matrioska | Matrioska | Матрёшка | Matrioszka | マトリョーシカ | 마트료시카 | 套娃 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Matriochka**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
