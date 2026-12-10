# Mannequin (Le Mannequin)

A new monster for R.E.P.O.: a life-size antique tailor's mannequin (1.9 m) in aged carved beech, with walnut ball joints on brass hinge pins, fully articulated fingers and a cracked egg head carved with the faint hint of a face. A torn muslin toile is still pinned to its chest, a measuring tape hangs round its neck, a price tag dangles from its wrist. It never moves while someone is looking at it.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

## Watching
- It is **frozen** as long as at least one player looks at it: within **40 degrees** of the centre of their screen, within **20 m**, with a clear line of sight to its head, chest or knee.
- Nobody looking for **0.3 s**: it walks at **3 m/s** towards its prey, and freezes again mid-stride the moment someone looks.
- Its joints **creak** while it moves (and clack when it freezes): listen to know where it is.
- It opens doors only while unseen (it pushes them as it walks).

## Hunting
- It only picks a prey it perceives: clear line of sight from its head within **30 m**, **15 m** if they crouch, **7.5 m** if they crawl, or within **2 m** unless they crawl. Nobody in sight: it wanders.
- **Hiding works**, like with the vanilla monsters: out of its sight for **5 s**, it goes to where it last saw you and loses interest there, or after **8 s** more of searching. Config `SightRange`, `LoseSightTime`, `SearchTime`.
- It hunts the same player for **40 s** at most, then loses interest for **30 s** (wanders around).
- **Blow**: 70 damage, knocks the player down for 2.5 s. Looking at it during its 0.28 s swing cancels the blow.
- After a successful hit it also loses interest (config `BoredAfterHit`).

## Counterplay
- Frozen, **one player** can **grab and carry it** with the beam (no tug-of-war needed). It goes limp in your beam like a loose object (2 kg, no pull back to the floor): it tips, swings and can be thrown. It shakes free after **10 s** (longer when several players hold it); dropped, it lies there **2 s** before getting back up.
- **3 heavy hits** take it apart: left arm, right arm, then the head (death). A heavy hit is an object of 2 kg or more hitting it at 4 m/s or more, **or the Mannequin itself slammed into a wall, the floor or furniture at 6 m/s or more** while you hold it (or within 1 s of throwing it).
- **250 HP**, tier 3.

## Spawning
Part of the game's normal monster draw (config `PoolWeight`, 100 = as likely as a vanilla monster, 0 = never). Optional extra copy on top (`BonusChance`, off by default).

## Debug
`F4` brings it 4 m in front of you, or spawns it (host only). Off by default: `EnableSpawnKey = true` in the config.

## Configuration
`BepInEx/config/maxime.repo.mannequin.cfg`: every number above.

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Mannequin | Mannequin | Gliederpuppe | Maniquí | Manichino | Manequim | Манекен | Manekin | マネキン | 마네킹 | 木头人 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Mannequin**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
