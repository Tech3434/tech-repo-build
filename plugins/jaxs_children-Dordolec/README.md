# Dordolec – the evil-eye doll

A new **tier 3** enemy for R.E.P.O. In Albania a *dordolec* is the stuffed doll people hang on unfinished houses to catch the evil eye (*syri i keq*). This one was hung from a stake by a noose, and it has been watching for a long time. It's a lumpy grain sack stitched into a man, with straw coming out of its belly, wrists and torn mouth. Rusty nails go through its head. One eye is a black button. The other is a blue nazar charm that glows.

## How he behaves
- **He steals your eyes.** When his nazar sees you within about 15 m, your camera is torn out of your robot and into his eye. You see your own robot from where he stands, through a grey fog, with the edges of the screen sewn shut. You still steer your own body, so you have to escape while watching yourself from his eye.
- **Slowed and burning.** While he holds your eyes you move at 70% speed and his gaze starts to build: his head cocks and trembles and his arm rises to point at you. After 2 seconds of him seeing you it peaks and burns for 5 damage every second he can see you. Get out of his sight before it peaks and it costs you nothing.
- **Silent.** Unlike the other monsters, he makes no sound when he walks. Listen for his whispering and the creak of his rope instead.
- **He comes for you.** He glides toward you on the tips of his toes, a little faster than your slowed walking speed, so walking away slowly loses ground. Sprint, or get out of his sight, and do it properly: a quick duck behind a pillar is not enough, and once he loses you he hunts the spot where he last saw you. If he reaches you he tears his mouth open and claws you for **50 damage**, then lets go.
- **Getting your eyes back.** Your eyes come back when you break his line of sight (a wall, a door, a corner), stun him, hurt him, or he dies. After he lets go he needs about 4 seconds before he can steal again. He only holds one player at a time, and if there are two of him, they never hold the same player.
- **Hiding is hard.** He spots crouching and crawling players much better than other enemies. Hide under a table and his eye loses you, but within about 4 m he finds you anyway: he creeps over, crouches beside you with his head hung low and twisted to peer in, and reaches under with his hand.
- **Tough.** He has as much health as the game's Hunter. Touching him is a bad idea: grabbing him lets him take your eyes.
- **Speaks Albanian** in a slow, many-voiced whisper: "Të shoh." (I see you), "Sytë e tu janë të mitë." (Your eyes are mine), "Mos u kthe." (Don't turn around), "Ku shkove?" (Where did you go?), "Kush më vari këtu?" (Who hung me here?).
- He can be stunned, hurt and killed like other enemies, and drops orbs on death.

Your camera is always given back when he lets go, dies or despawns, when you die, when a cutscene starts and when the level ends.

## Multiplayer
Everyone in the lobby needs the mod. The host runs his AI and all damage. Only the held player's own camera moves; everyone else sees his eye burn bright blue while he holds someone.

## Configuration
`BepInEx/config/dordolec.evileye.cfg`

| Setting | Default | Notes |
|---|---|---|
| Health | -1 | -1 = the same as the Hunter |
| GazeDamagePerSecond | 5 | While he holds your eyes and can see you |
| GazeDelay | 2 | Seconds of sight before his gaze starts to burn |
| GrabDamage | 50 | When he reaches you |
| GrabRange | 1.5 | Metres |
| StealRange | 15 | How far his gaze reaches (m) |
| SlowMultiplier | 0.7 | Your speed while held |
| StalkSpeed | -1 | -1 = automatic: your slowed walking speed × StalkSpeedBonus |
| StalkSpeedBonus | 1.2 | How much faster than your slowed walk he is |
| GraceTime | 4 | Seconds before he can steal again |
| FogDistance | 11 | How far you can see through his eye (m) |
| CloseSenseRange | 4 | Within this distance he finds players under tables and low cover |
| WalkSpeed | 0.75 | Roaming speed (1.7× this when hunting) |
| VoiceVolume | 0.6 | |
| OnlyDordolecSpawns | false | Testing only: every enemy becomes Dordolec |

The voice is generated with Microsoft's Albanian neural voices and processed. The model, textures, animations and sound effects are all original.
