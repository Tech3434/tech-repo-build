# RustyBots

**Your Semibot rusts, slows down, and can lose limbs.** Haul detached body parts for quota cash, recover teammates' heads to revive them, and keep the crew running with cleaning gear and the Shop Repair Station.

---

## What It Adds

### Progressive Corrosion (5 Independent Body Slots)
- **Left Arm, Right Arm, Left Leg, Right Leg, and Head** each corrode independently during active levels (corrosion pauses in the Main Menu, Lobby, and Shop).
- Visible per-part rust patina builds up as corrosion rises, synced across all players and saved alongside your run.
- **Rusty Legs** progressively reduce walk, sprint, and crouch speed.
- **Rusty Arms** progressively weaken grab strength and turning control.

### Detachable Limbs & Consequences
Monster hits, heavy thrown physics impacts, hard falls (legs), or **co-op teammates grabbing and yanking a limb** can tear parts clean off, leaving mechanical stumps and spawning physical `ValuableObject`s you can extract for cash:

| Missing Part | Gameplay Effect | Quota Value |
|---|---|---|
| **Left Arm** | Disables your built-in flashlight | `$3,000` + `$750–$1,500` per Arm upgrade |
| **Right Arm** | Disables your grabber and drops held items | `$3,000` + `$750–$1,500` per Arm upgrade |
| **1 Leg** | Walking becomes a limp — press **Jump** to hop forward | `$3,000` + `$750–$1,500` per Leg upgrade |
| **Both Legs** | Roll across the floor in controlled tumble physics | `$3,000` + `$750–$1,500` per Leg upgrade |
| **Head** | Instant death; drops one physical head teammates can extract or bring to the Truck Healer to revive you | `round((Arm + Leg) × 1.66)` (`$9,960` base+) |

*(Arm upgrades: Strength, Range, Tumble Launch. Leg upgrades: Stamina, Speed.)*

### Maintenance Items & Repair Station
- **Stainless Cleaner (`$5K` default):** Hold and press `[E]` to strip rust from your most corroded parts first and store leftover units as a whole-body anti-rust coat.
- **Rust Sandpaper (`$3K` default, co-op):** Hold near a teammate's attached limb and press `[E]` to scrub and coat that specific part (deals `2–3` HP scrape damage).
- **Semibot Repair Station (In-Shop Bay & Portable Repair Pod):** Scales with completed levels (`$4K + $2K × levels` default). Walk, hop, or roll onto the Shop bay pad and press `[E]` (works even with no arms or legs!) to reattach all missing limbs and remove all rust while keeping unused cleaner coating.

### Native R.E.P.O. HUD & In-Game Menu (`MenuLib`)
- **Corrosion HUD:** Compact native `HUDCanvas`/`SemiUI` diagnostics panel below the Health/Energy gauges showing per-part rust, active coatings, and speed/grab penalties (automatically hides when menus are open).
- **RustyBots Menu:** Accessible directly from the **Main Menu**, **Lobby**, **Pause (Esc) Menu**, and **Settings Menu**, featuring a live 3D Semibot preview, real-time squad status, and all **21 configurable settings** (host settings sync automatically to clients).

---

## Requirements & Installation

- **Game:** R.E.P.O. `v0.5.4`
- **Dependencies:**
  - `BepInEx-BepInExPack-5.4.2305` (or newer)
  - `Zehs-REPOLib-4.5.1` (or newer)
  - `REPOModding-MenuLib-2.6.2` (or newer)
- **Multiplayer:** Every player in the lobby should install the **same version** of `RustyBots`.
- **Install (r2modman / Gale):** Install from Thunderstore with dependencies, or import `Kisyndra-RustyBots-0.1.0.zip` via **Settings → Profile → Import local mod**.
- **Uninstall:** Disable or remove `RustyBots` in your mod manager. Vanilla `.es3` save files are never modified; RustyBots stores its sidecar snapshots in `BepInEx/config/RustyBots/saves/`. Logs are written to `BepInEx/LogOutput.log`.

---

## Commands & Test Lab (Host / Solo)

Open the built-in **Test Lab** with **`F10`** (or via the `RustyBots` menu) to try a disposable Practice Run, spawn a Local P2 companion, test items/severing, or inspect Photon room telemetry.

Chat (`T`) or console (`~`) commands using `/rb` or `/rusty`:
- `/rb help` — list all commands
- `/rb status` — print current rust, coatings, and detached parts
- `/rb rust [amount] [part]` — add rust to all parts or a specific part
- `/rb clean` / `/rb sand [part]` — apply Stainless Cleaner or Rust Sandpaper
- `/rb sever <leftarm|rightarm|leftleg|rightleg|head|arms|legs>` — detach parts into physical valuables
- `/rb spawn <all|stainless|sandpaper|pod>` — spawn custom items in front of you
- `/rb repair` — restore all limbs and clear all rust
- `/rb test` — toggle the Test Lab UI

---

## Credits & License

- **Frameworks:** [BepInEx 5](https://github.com/BepInEx/BepInEx), [HarmonyX](https://github.com/BepInEx/HarmonyX), [REPOLib](https://github.com/ZehsTeam/REPOLib) by ZehsTeam, [MenuLib](https://github.com/REPOModding/MenuLib) by REPOModding / nickklmao, and the [R.E.P.O. Modding Wiki](https://repomods.com/).
- **Assets:** Custom 3D item/station/stump models and textures created specifically for RustyBots; Semibot meshes are referenced at runtime from your own game install (no vanilla game assets are redistributed).
- **License:** MIT (`LICENSE`).
- *yeye i used some ai*
