## 0.9.5
- If someone opens a door onto its hiding spot, it goes for them. It only moves to another spot if the door swung open with nobody there.

## 0.9.4
- No more flickering in and out of its crouch at doorways: if it crouches and then finds no clear line, it waits a moment before crouching again.
- It no longer stands where a door swings, so it doesn't end up wedged behind an open door. If someone opens a door onto its hiding spot, it finds another one.

## 0.9.3
- Spawns about as often as a vanilla enemy now. The default Rarity was 70, which the game's pick (everyone in the tier rolls up to their rarity, highest roll wins) turned into almost never; it's 100 now, and a saved 70 is raised to 100 once.
- Players that monsters can't notice (SCPItems' SCP-268 cap, or any mod that uses the game's own "no vision" list) are left alone: it doesn't hear, chase or claw them.

## 0.9.2
- It can now hurt the host: in a multiplayer lobby, its claws and lunge never hit the player hosting.
- Its claws hit harder: ClawDamage now defaults to 50 (was 30). If you already have a config file, change it there.

## 0.9.1
- Its lunge hits much harder: LungeDamage now defaults to 200 (was 50). If you already have a config file, change it there.
- New config LungeKills: makes its lunge always kill, whatever your health.

## 0.9.0
- First release (beta). Feedback welcome.
