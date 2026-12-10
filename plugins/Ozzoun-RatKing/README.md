# Rat King (Le Roi des rats)

A new monster for R.E.P.O.: two dozen sewer rats whose tails are knotted into one filthy tangle, the biggest one on top wearing a tiny tarnished crown. Red beady eyes, whiskers, bared yellow teeth. It lives inside the walls: invisible and untouchable most of the time. You hear it scratch and squeak.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

## The waves
- Inside the walls it only creeps after players it hears within **20 m**; it goes to where it last heard someone and forgets them after **8 s**, otherwise it roams. Config `NoticeRange`, `ForgetTime`.
- A wave starts only when a player is within **15 m** of the king, never within **20 m of the truck**, at most every **60 to 90 s** (first one at least 20 s after it appears).
- **Warning**: **4 s** of squealing inside the walls.
- The king bursts out of the nearest wall and a **wave of rats** runs about **25 m** at **4.5 m/s**, from the king towards the nearest player and beyond.
- Inside the wave: **5 damage per second**, at most **25 per wave** and per player, and **40% slower**.
- The rats ignore objects (nothing gets pushed or broken).

## Counterplay
- The king stays **out of its wall during the wave and 6 s after it**: the only moment it can be hit.
- While it is out, **one player can grab and carry it** with the beam (it is small). Held, it cannot get back into its wall; it wriggles free after **5 s** (longer when several players hold it).
- **Slam it**, even bare-handed: smash it into the floor, a wall or furniture while you hold it (or right after throwing it). A heavy hit does **40 damage**, a medium hit **20** (120 HP: 3 heavy slams), using the game's own impact detection, the one that breaks a vase. Let go or thrown, it drops like a weight, doesn't bounce, and lies dazed **1.2 s** (a slam in that window counts too) before scurrying off to a wall from where it landed.
- When its time out is over, or as soon as it is let go, it **scurries to the nearest wall and burrows into it** (into the floor if there is no wall around).
- **120 HP**, tier 2. Killed, no more waves until it comes back like any monster.

## Spawning
Part of the game's normal monster draw (config `PoolWeight`, 100 = as likely as a vanilla monster, 0 = never). Optional extra copy on top (`BonusChance`, off by default).

## Debug
`F2` brings it 4 m in front of you, or spawns it (host only), with a first wave 3 s later. Off by default: `EnableSpawnKey = true` in the config.

## Configuration
`BepInEx/config/maxime.repo.roidesrats.cfg`: every number above (and the number of rats drawn).

## Languages
The name shown when you grab it follows the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Rat King | Roi des rats | Rattenkönig | Rey de las ratas | Re dei ratti | Rei dos Ratos | Крысиный король | Szczurzy król | 鼠の王 | 쥐의 왕 | 鼠王 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Roi des rats**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
