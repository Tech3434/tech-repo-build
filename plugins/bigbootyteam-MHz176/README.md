# 1.76 MHz

Adds **T-06-27, 1.76 MHz** from Lobotomy Corporation as an enemy: a ball of static and glitching pixels that hangs in the air, murmuring to itself.

## How it works

- **It doesn't move.** It just floats there, asleep.
- **It wakes up once half the level's extraction points are done** (or 30 seconds in, if there's only one). Hitting it wakes it up right away.
- **Once it's awake, static spreads** to one more room every 20 seconds, starting with its own room and then the nearest ones. Standing in a room with static damages you.
- **To calm it down, grab it and hold on for 3 seconds.** If you let go, you have to start over. That gets rid of all the static, but it wakes up again 1.5–3 minutes later.

## Multiplayer

Everyone in the lobby needs 1.76 MHz.

## Config

`BepInEx/config/bigbootyteam.mhz176.cfg`:

| Section | Settings |
|---|---|
| 1.76 MHz | Health, when it wakes and wakes again, how fast the static spreads, its damage and how often it hurts, how long to hold it (`AppeaseSeconds`), static on your screen, volume |
| Spawning | Difficulty tier, rarity |
| Testing | `AlwaysSpawn`: 1.76 MHz in every level |

## Credits

Free. 1.76 MHz, its art and its sounds are Project Moon's, from Lobotomy Corporation; this is a fan mod.
