## 1.7.1
- Crucifix: removed the leftover glowing frame, hint now shows in the game's own item text ("[E] RAISE THE CROSS").
- Cleaner exorcism sound: angelic sweep, soft chains, one screech, low rumble, choir at the end.

## 1.7.0
- The Locust cannot be killed. Thrown or swung objects only make it flinch and turn on whoever hit it.
- New shop item: the Sacred Crucifix. Hold it and press E near The Locust (within 9 m in sight, or 4 m): a golden magic circle opens under it, chains of light bind it and it is dragged screaming into the floor. Gone for the rest of the level.
- New CC0 sounds for the exorcism (chains, screech, howl, earthquake, angelic sweep and choir).
- Host chat `locust cross` spawns a crucifix in front of you (testing).

## 1.6.0
- Prop mimicry: at level start it collects the sounds of this map's own valuables and traps (clown nose squeak, radio, music boxes, potions ...). Synthetic music box, radio beep, chime and squeak if the map has too few.
- Splits groups: when players stay within 10 m of each other it sneaks into a dark spot 12-22 m away and plays one of those sounds, as if a teammate just touched a valuable there. The first time it sounds real; every later one is slower, crushed and muffled like a dying tape.
- Host chat `locust lure` plays a lure right away (testing).

## 1.5.0
- Much faster: glides at 9.5-12 m/s while nobody watches, scuttles over walls and ceilings at 8.5 m/s, strikes at 13.5 m/s. Snappy acceleration.
- Vertical stalking: clings inside pit and shaft walls just below the ledge, and watches from balconies and stair landings above you.
- Eye contact: a faint static shimmer creeps in from the screen edges while you and it look at each other.
- Fix: it no longer flips between watching and moving every second. Voice carries further (audible up to 35 m).

## 1.4.0
- Full-map scan at level start: every corner, door jamb, high ceiling and tall wall is mapped and rated for darkness and cover.
- Picks the darkest, best-covered spot 10-28 m ahead of where you are walking, never one you are looking at.
- Hangs from ceilings above your route and clings head-down high on walls. Walk under it at the wrong moment and it drops on you.
- Caught in cover: it tucks back behind the obstacle after 0.4 s and peeks out again from higher up.
- Voice: fixed lines never being spoken (timer reset on every respawn). Log shows every line. Chat `locust say` makes it talk now (host, for testing).

## 1.3.1
- Follows you: no more running across the map. It backs off only when you are right on top of it, then hides again close by. After vanishing it comes back near its target within seconds.
- Mimicry: calls out through the game's chat voice (TTS) in a teammate's voice, from where it hides. Harmless lines first, wrong ones later.
- Hides under beds, tables and shelves, lying flat and watching. Come too close and it is gone, or it comes out for you.
- Fix: it now always spawns (failed first spawn retried, NavMesh agent created with the right agent type).
- Spawn chance 0.8, delay 30 s.

## 1.3.0
- Predator AI: path prediction, cover spots with at least 60 % of the torso hidden, ambush ahead of your path.
- Stare-down: spotted, it freezes with a 90° head snap and slips away the moment you look away.
- Peripheral slip into blind spots, tactical retreat from two or more flashlights (ceiling or next room), back ~15 s later.
- Doors close behind you or creak open a crack; lure clicks and whispers split up groups.
- Aggression score: strikes only on a straggler, turned backs, a dead flashlight in the dark, panic, or while another monster chases someone.
- Dead silent: no drone or screams, only foley within a few metres. New CC0 door creaks and clicks.
- Stronger VHS kill overlay (rolling CRT bar, torn crimson static).

## 1.2.0
- Fix: the model and sounds now load when a mod manager flattens the package folders (1.1.0 showed a placeholder body and synthetic sounds).
- Soft, drifting smoke instead of square particles.
- Uses the game's own enemy on-screen test (screen check plus a ray back to your camera).
- You can look at it for 3 s or more before it dissolves. Walk towards it and it backs off and disappears.
- It now hides at door frames, walls and props and leans out to watch, instead of standing in open rooms.

## 1.1.0
- New rig skinning: no more torn or twisted limbs; body renders fully (two-sided).
- Feet stay planted: walk and run speed match the animation; shorter strides, smooth turning.
- New behaviour: it watches you from the dark and vanishes after ~1 s of eye contact. Charges are rarer, start with a scream and are slower.
- Lights only waver and stutter now; EMF static is faint.
- Real recorded sound effects (CC0) instead of synthesised ones.

## 1.0.0
- First release: The Locust stalker with lurk, door-frame peek, shadow stalk, ceiling ambush, frenzy and instant-kill jumpscare.
