## 1.0.2
- Fixed: its blows went through tables and furniture (only the distance was checked). A table, a door or heavy furniture (4 kg or more) between you and it now blocks them, crouched or crawling included, and after 3 s unable to reach you it gives up.
- Fixed: its sight and its gaze went through walls (its own body shares the walls' layer, and masking it out masked the walls out too).

## 1.0.1
- Fixed: its own sound effects did not load in 1.0.0 (only the game's sounds played). They are back.
- Rebalanced: it no longer senses everyone through walls. It sees you in front of it (110°, 16 m) and hears footsteps through walls (sprinting 12 m, walking 6 m, crouched 2 m, standing still = silent). It loses you after 6 s out of sight and silent (it checks the last place it noticed you first).
- Rebalanced: the frost gauge fills only while it looks at you (70° cone, 7 m, was 10 m in any direction) and empties in 3 s (was 5 s).
- The name shown when you grab it is still translated, but its internal name no longer changes with the language: spawn managers (e.g. Enemy and Valuable Spawn Manager) always list it as **Wendigo**, so disabling it keeps working when the game language changes.
- Checked against the R.E.P.O. update of 23 November 2026.

## 1.0.0
- First release.
