# WebcamMasks

Your **live webcam on your robot's face**. Everyone in the lobby who has the mod sees everyone else's real reactions.

![WebcamMasks preview 1](https://raw.githubusercontent.com/roman-kalinin/repo-webcammasks/main/media/clip1.gif) ![WebcamMasks preview 2](https://raw.githubusercontent.com/roman-kalinin/repo-webcammasks/main/media/clip2.gif)

## Styles
- **Flat mask** - a face screen in front of the robot's face
- **Screen head** - the head gets taller and your face wraps around it like a curved screen
- **Head texture** - your face is painted right onto the robot's head

## Keys
- **F8** - open / close the setup window (works in menus and in game)
- **F9** - put the webcam mask on / take it off

## Setup window (F8)

Everything you change here is saved, and the other players see your face exactly the way you set it up.

**Your face** - what part of your webcam picture is used
| Setting | What it does |
|---|---|
| Auto-frame my face | Finds your face in the webcam and keeps it centered, even when you move or lean back |
| Face size / Face height | (Auto-frame on) how big your face is in the picture and how high it sits |
| Zoom / Left-Right / Down-Up | (Auto-frame off) frame your face by hand |
| Tilt | Rotate the picture if your camera is crooked |
| Brightness | Brighten a dark room or tone down a bright one |
| Mirror picture | Flip the picture left-right |
| Shape | Oval, Circle, Rounded or Square cut-out of your face |

**Placement on the mask** - where your face goes on the robot
| Setting | What it does |
|---|---|
| Style | Flat mask, Screen head or Head texture |
| Head length | (Screen head / Head texture) how much taller the head gets |
| Size | How big your face is on the robot |
| Left-Right / Down-Up | Move it on the head (Screen head: turns it around the head) |
| Forward-Back | Push it out of / into the head |

**Other**
| Setting | What it does |
|---|---|
| Wear the webcam mask (F9) | Mask on or off |
| Hide head cosmetics while wearing it | Hides hats, glasses, ears and custom head shapes so nothing covers your face |
| Webcam on | Turns the camera off completely |
| Camera | Switch between webcams if you have more than one |
| Reset face / Reset placement / Save & close | Back to defaults, or save and close the window |

The two previews in the window show what everyone sees on your mask and your full webcam picture (the yellow box is the part that is sent).

**Config file only** (r2modman > Config editor > webcammasks.repo): send rate (SendFps, default 10), picture size (Resolution, default 128), JPEG quality, and the F8 / F9 keys. Changes made there apply while the game runs.

## Good to know
- **Every player needs the mod** to send and see faces. Players without it just see normal robots.
- **Privacy**: the camera is only on while you wear the mask (or have F8 open). Video goes only to players in your lobby who have the mod. Nothing is recorded or uploaded anywhere else.
- Light on the network: about 5 KB per frame, 10 frames per second.

## Credits
Face detection: C# port of pico / picojs by Nenad Markus (MIT license).
