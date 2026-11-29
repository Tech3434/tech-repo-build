# The Locust

**The Locust** is the creature from Doctor Nowhere's analog horror series, brought into R.E.P.O. as a stalker enemy: it watches, follows and waits for the moment you are alone.

**New:** the **Sacred Crucifix** in the shop, the only thing that can banish it.

## What it does

- **Predicts you.** It reads where you are walking and waits at a door frame or behind a shelf on your path, with most of its body in cover, leaning out to watch.
- **Stares back.** Catch it and it freezes, the head snapping sideways ninety degrees. Look away and it is gone. Stare too long and it dissolves into smoke.
- **Slips away.** Turn towards it and it sidesteps into a blind spot at the edge of your vision. Walk right up to it and it backs off, but it never stops following you.
- **Talks like your friends.** It calls out through the game's chat voice, in a teammate's voice: "Hey, over here!", "Can someone help me carry this?" Later: "I'm behind you."
- **Knows the whole map.** At level start it maps every dark corner, door frame, high ceiling, wall, pit and balcony. It hangs from ceilings above your route, clings inside pit walls below the ledge and watches from balconies above you.
- **Fast when unseen.** While nobody looks it glides at up to 12 m/s and is suddenly somewhere else.
- **Hides under furniture.** Lying flat under a bed or a table, watching you walk past.
- **Plays with doors.** Doors behind you close on their own, closed doors creak open a crack and it peers through.
- **Splits you up.** When the group sticks together, a sound from this map's own props (a clown's nose squeak, a radio, a music box) comes from a dark room 12-22 m away, as if a teammate just touched a valuable. The first time it sounds real. Later ones sound wrong. It is waiting there.
- **Picks its moment.** It strikes only when someone strays, every back is turned, a flashlight dies in the dark, a player panics, or another monster is already chasing someone. Then it comes silently from behind or drops from the ceiling.
- **Dead silent.** No music, no drone. Only quiet cracks, breathing and creaks, and only within a few metres.
- **Kills instantly.** Your camera is locked onto its face while a crimson VHS overlay tears across the screen. Then you are ash.
- **Messes with you.** Lights and flashlights waver and stutter within 18 m, faint EMF static creeps onto the screen, and motionless shadow copies of it appear in dark hallways.

## The Sacred Crucifix

Nothing kills The Locust. Bullets, bats and explosions only make it flinch, and it remembers who hit it.

Buy the **Sacred Crucifix** in the shop. Hold it, get within 9 m with a clear line of sight (or 4 m through anything) and press **E**. A golden circle opens under it, chains of light bind it and it is dragged into the floor. It does not come back that level.

## How to survive

- Stay together and keep watching each other's backs.
- Keep your flashlight charged. Two or more flashlights on it drive it away.
- While it charges, keep your flashlight **on it for about 1.6 seconds** to banish it into black smoke.

## Multiplayer

The host runs the AI. Every player needs the mod.

## Config (`BepInEx/config/ThomasPlays.TheLocust.cfg`)

| Setting | Default | Meaning |
|---|---|---|
| SpawnChance | 0.8 | Chance per level that it appears |
| SpawnDelaySeconds | 30 | Delay after level start before it can appear |
| CooldownSeconds | 50 | Time it stays gone after a kill or a banish |
| InstantKill | true | Off: it only scares you and vanishes |
| ShadowHallucinations | true | Shadow decoys in dark hallways |
| LightFlicker | true | Light and flashlight interference |
| Volume | 1.0 | Volume of its sounds |

Host chat commands (testing): `/locust` spawns it near the players right away, `/locust say` makes it talk, `/locust lure` plays a prop lure, `/locust cross` spawns a crucifix.

## Custom sounds

Drop `.wav` or `.ogg` files into the mod's `Sounds` folder using the prefixes `lurk_`, `tilt_`, `creak_`, `lure_` and `jumpscare_`.

## Credits

- Mod, rig and animation: ThomasPlays
- Sounds (CC0, freesound.org, trimmed and mixed): qubodup (chains), NaturesTemper (screech), Bananaboatman33 (howl), craigsmith (earthquake), .Andre_Onate, nemaavla, numerocuatro (angelic), zombyKlr, Breviceps, TheTVBunny (jumpscares), danielrutterfilms, samueleunimancer, rydra_wong (bone cracks), RaspberryTickle, lavik89, aFireInReims, georgisound, derjuli (whispers, voices, breathing), CastIronCarousel, Rudmer_Rotteveel, XPLOman, Ixwolf (door creaks), GameAudio, SignatureSoundsOrg (clicks)
- Inspired by *The Locust* from Doctor Nowhere's analog-horror series
- 3D model of The Locust: see the original Sketchfab model page (author and license)
- "Holy Cross (game ready asset)" by Pixel Life, CC BY 4.0: https://sketchfab.com/3d-models/holy-cross-game-ready-asset-ccb6e17a7fac41e5aaa0b92abf365985 (scaled, textures reduced)
- Magic circle and light beam textures from "Appearance effect light beam" by Yuki (SHLER), CC BY 4.0: https://sketchfab.com/3d-models/appearance-effect-light-beam-fd37b7bec4ca48a8b6539dc4048787cf (re-animated in code)
