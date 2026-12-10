## 1.0.2
- Removed the dark ring and dots around the edge of your screen while he looks through your eyes. The grey fog and the cold tint stay.
- Fixed the plastic, wet-looking shine on the model. Cloth, skin, wood and straw are now fully matte like the game's own monsters, and only eyes, teeth, nails and metal keep a small glint. (The game's enemy shader was reading every surface as fully glossy.)
- His gaze now builds up before it burns. When he steals your eyes it takes 2 seconds of him seeing you before it starts to hurt, then 5 damage every second as before. Breaking his line of sight in those 2 seconds costs you nothing. Everyone can see it build on the doll: his head cocks to one side and trembles harder and harder, his torn mouth opens wider, his right arm rises until it points straight at you, and his nazar eye swells and throbs faster. When it peaks he shudders and the eye flares on every burn. If you slip away for a moment and he catches you again within a few seconds, the build-up carries on where it left off. New setting: GazeDelay.
- No more on-screen hint ("IT IS LOOKING THROUGH YOUR EYES") when he steals your eyes. The ShowHint setting is gone.
- Fixed a short freeze when he steals your eyes: the game is now told the camera moved, and the stolen-eye view is prepared in advance when he appears.
- Fixed him getting stuck when you hide under a table: he no longer flicks between staring at you and reaching under without doing either. Once he crouches to reach in, he commits, and if the furniture keeps him from getting any closer his arm goes in anyway (up to 3.5 m).
- New body: he is now built on the Huntsman's tall body instead of the Rugrat's small one. He stands back up after being knocked over, handles stairs better and is as heavy to push around as a tall monster should be (still two players to lift).
- New walk, rebuilt from scratch: a hanged doll walked by an unseen hand. He hangs from the neck, lighter than he should be. His right leg is yanked up by the knee as if on a string, dangles, and is dropped; his left foot is never lifted, only dragged along on its toes in little catching jerks; for a beat between steps neither foot is on the floor. His dead arms swing on their own and his lolled head flops on every landing, with his neck wrenching once a step.
- He walks much slower: 0.75 m/s (was 1.5). Existing config files are updated once.
- New hunting walk when he goes to where he last saw someone: pitched far forward as if the noose were dragging him by the neck, head hanging, arms trailing, legs scrambling to keep up.
- While he holds your eyes he glides toward you upright and rigid on the very tips of his toes, little feet pattering under a body that doesn't bob, both twig hands reaching for your face.
- Feet stay planted on the floor: every walk plays at exactly the speed he moves (no more sliding or racing legs).
- Fixed "Enemy has no kill look at transform" error when he kills a player (the death camera now looks at him).

## 1.0.1
- Faster: while he holds your eyes he is 20% faster than your slowed walk, he roams faster and hunts the spot where he lost you faster.
- Harder to shake off: his line of sight must stay broken for 0.8 s (was 0.4 s).
- His gaze burns harder: 5 damage per second while he holds your eyes (was 2).
- Hiding under a table or low cover no longer leaves him standing there blind. Within 4 m he finds you from knee height, from any direction. His eye can't see you there, so there is no stolen view and no gaze damage: he creeps up, crouches beside your hiding place with his head hung low and twisted to peer in, and then reaches under with his hand.
- If furniture blocks him right next to the player he holds, he claws over it anyway.
- Sees crouching and crawling players much better than other enemies.
- Quieter: lower voice volume (0.6), his voice fades out sooner with distance, softer steal sting, hum and creaks.

## 1.0.0
- First release: Dordolec, the evil-eye doll (tier 3).
