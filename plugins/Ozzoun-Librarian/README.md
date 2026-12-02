# Librarian (La Bibliothécaire)

A new monster for R.E.P.O.: a hunched librarian robot in a mustard cardigan and tweed skirt, half-moon glasses on a chain, a bun with a pencil through it and two brass ear trumpets. She pushes a squeaky book cart through the quiet parts of the level: you hear her coming.

> 💬 **Feedback, bugs, ideas?** Come tell us on Discord: [discord.gg/fNMz8DH83Z](https://discord.gg/fNMz8DH83Z)

- **Hearing**: she hears ONLY voice chat, through walls, within 20 m. The threshold is 60 dB (the level at which vanilla monsters start to hear a standing player). Whispering is safe.
- **First offence**: "Chhhut..." heard by everyone, finger on her lips, ear trumpets turned toward you.
- **Again within 10 s**: she charges at 7 m/s, cart first, eyes turning red, and gags you: dictionary slam (40 damage), muted for everyone for 60 s, tape cross on your face.
- **She forgets** her target when it has not spoken loud for 15 s.
- **Distraction**: a noisy object falling within 15 m makes her go and tidy it: she puts it on her cart (0.60 x 1.05 m top; objects shrink to 80 % of their size while on it and get it back as soon as they leave it; laid out by size and stacked when a row is full; 5 by default, up to 8) and ignores voices for 8 s. Objects leaving the cart (taken back, put down when it is full, dropped when she dies or disappears) stay unbreakable for 2 s. An object too big for the cart (at 80 %: longest side over 1.1 m, or second side over 0.75 m, or third over 1 m): she tries to lift it, gives up with a disapproving "tss tss", shakes her head and leaves it; that object no longer distracts her for 20 s. It still buys you the 8 s of distraction. Within 8 m it even interrupts a charge. Objects on her cart can be taken back... quietly.
- **Weak spot**: a hit in the face knocks her glasses off: dazed for 6 s.
- **Numbers**: 120 HP, 1.8 m/s patrol, 7 m/s charge.
- **No running in the library**: sprinting within 8 m of her counts as 64 dB and landing a jump within 10 m as 68 dB (walking and crouching stay silent), same warning then charge as a loud voice.
- **Don't grab her**: grabbing her with the beam: she breaks free, rushes the grabber and gags them, then keeps hunting them at 4 m/s (15 damage per hit) until shaken off: 5 s out of her sight (tables and heavy furniture count) or 25 m away (60 s max). Hidden where she can't reach you (under a table, behind a heavy crate) for 3 s, she gives up.
- **Spawning**: it is part of the game's normal monster draw: it takes the place of a vanilla monster, never adds one, and is as likely as a standard vanilla monster (config `PoolWeight`, 100; 0 = never). An optional extra copy on top of the level's monsters exists (`BonusChance`, off by default).

Model, textures, animations and her "Chhhut" are generated in code: no asset bundle. Everyone in the lobby needs the mod. Requires REPOLib.

## Config (BepInEx/config/maxime.repo.bibliothecaire.cfg)
PoolWeight (normal draw), BonusChance (extra copy), tier, hearing range, dB threshold, warning window, forget time, health, gag damage, mute duration, speeds, daze, distraction range/time, cart capacity (1-8), shrink on the cart, protection after the cart, maximum object size.
Debug: the host presses **F12** in a level to bring her 4 m in front of them (or spawn her). Anyone can **hold F9** to count as talking at 70 dB, to test without a microphone. Off by default: set `EnableDebugKeys = true` in the config to use them.

## Languages
The name shown when you grab it and its on-screen messages follow the game's language, in all 21 languages of R.E.P.O. (English otherwise). Config `[Language] Language` (`Auto` by default) forces one: en, fr, de, es, es-419, it, pt, pt-BR, ru, uk, pl, tr, ja, ko, zh-Hans, zh-Hant, ar, da, fi, sv, th.

| EN | FR | DE | ES | IT | PT | RU | PL | JA | KO | ZH |
|---|---|---|---|---|---|---|---|---|---|---|
| Librarian | Bibliothécaire | Bibliothekarin | Bibliotecaria | Bibliotecaria | Bibliotecária | Библиотекарша | Bibliotekarka | 司書 | 사서 | 图书管理员 |

Spawn managers (e.g. Enemy and Valuable Spawn Manager) list it under its fixed name **Bibliothecaire**, whatever the language.

Translations were made with AI: corrections from native speakers are welcome on the [Discord](https://discord.gg/fNMz8DH83Z).

## Made with AI

This mod was created with the help of an AI assistant (**Claude, by Anthropic**): the C# code, the 3D model, textures and animations (all generated in code, no asset bundle, no game files redistributed), the sound effects (synthesized in code; a few of the game's own sounds are also reused at runtime) and this description. The ideas, design choices, balancing and playtesting are mine (Ozzoun) and my friends'. Uploaded with Thunderstore's **AI Generated** category.

Part of the [Monster Collection](https://thunderstore.io/c/repo/p/Ozzoun/MonsterCollection/): 10 new monsters in one install.
