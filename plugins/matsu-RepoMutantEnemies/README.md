# R.E.P.O. Mutant Enemies 2.1.2

日本語の説明は英語のあとにあります。

Familiar enemies can spawn as mutants with new attacks, traps, and ways to hunt your crew. Look for their colored auras and pay attention to the windups. A Clown can pull you into a kick, an Animal can leave a web across your escape route, and the teammate helping with the cart might be a decoy.

**2.1.2 keeps standard mutant orb prices at `1.5×` and sets Big Bang's raid boss orb to `2.5×`.** **2.1.1 expands the roster to 32 mutants with Gravekeeper (a stealth Headgrabber that monitors player sightlines, ambushes from behind, vanishes in soul-smoke, and steals dropped enemy orbs to resurrect fallen monsters), completely remakes Big Bang into a Dreadnought raid boss (`3.4×` playable scale that clears standard doorways, 750 solo HP + 300/player, unliftable 45 kg mass even while stunned, super-armor phases, wall-crash self-damage + `1.75×` Exposed Core punish windows, jumpable shockwaves, and thermobaric fissure novae), reworks Switchblade (Chef) into an Iai flash-dash / wall-ricochet / Crimson X-Wave duelist with light-hit parry, removes pull from Ringmaster's final barrage in favor of rapid cover-blocked laser salvos, buffs Fusebell, Railgun, Rupture, and Hijacker, caps `>= 350` base-HP mutants at `1.25×`, slightly tones down Skullblaster, fixes edge-case mutant facing bugs, eliminates first-time Threadwraith/Singularity stutters, and keeps deeper-level loading fast.** **2.1.0 completes the roster: every base enemy now has a mutant. It adds Ambush Bug (an Upscream that hides invisibly above doorways and on walls, then leaps out and screams; idea by FaltineLord) and Dullahan (a Headman circled by four of the game's own Sunstone Valley animatronic heads that see in every direction and are fired at you in a chase; idea by FaltineLord), renames Reverb to Ricochet and Statues to Pickpocket, and makes several mutants fairer and easier to read and reduces stutter: Threadwraith (Robe) is capped at two shadows with a warning before each one, Pickpocket (Shadow Child) is rebuilt as a loot thief that only moves while nobody is looking, Ricochet (Huntsman) is down to its ricochet shot, Fenrir (Elsa) leaves a wider, truly slippery ice trail, Wrangler (Pony) rides players on a lasso and strings tripwires, Switchblade (Chef) gains a landing spin, Rupture (Trudge) hits land reliably, and Ringmaster (Clown), Rupture (Trudge) and several shared systems do far less work per frame.** **2.0.8 adds Broodspitter (a second Spewer mutant that spawns live McJannek larvae and infects latched players), Mindward (a Mentalist mutant shielded by a constant knockback-only force field that expands with its telekinesis dome and shatters on stun), a major rework/buff to Quackback (active walking quack shockwaves, wider monster alerts, cart/loot shoves, close-range bystander tumble, `2.25×` total HP, and Apex Predator rage shockwaves), and a built-in Settings -> MUTANTS in-game toggle panel (accessible from the Main Menu, Lobby, or Pause menu, with per-mutant `[Mutants]` toggles synced two-way with `DisabledMutants` and compatible with `REPOConfig`).** **2.0.7 added the Skullblaster (Spewer mutant), turned the Abductor into a fast low-damage transporter, and stopped mutant kills from flooding orbs when another mod raises the enemy orb limit.** 2.0.6 fixes Necromancer disguises inheriting a dead player's red flash, prevents mutant traps/dolls/webs from losing meshes or materials across level transitions, and prewarms mutant models, shaders, and audio to eliminate first-attack stutters. Since 2.0.3, the default mutation chance starts at 5% on level 1 and gains 5 percentage points per displayed level, up to 50%. The 2.1.1 overhaul features 32 mutants covering every base enemy (with second variants for Spewer and Headgrab), including Quackback, Fusebell, Pickpocket, Switchblade, Skullblaster, Broodspitter, Mindward, Gravekeeper, Dullahan, and Ambush Bug. The original 1.x versions of the retired mutants are excluded from natural spawns and the House Edge wheel. Wesley's Enemies integration is unavailable.

## Send me a mutant idea

I'm looking for ideas for the next mutants. Pick a base enemy and tell me what you want it to do. A one-line idea is plenty, and you can leave a name for credits if you like. The form opens without an account. **[Submit a mutant idea](https://docs.google.com/forms/d/e/1FAIpQLScYAr475ggIn5U0tJoI60s2wt0xXZdOShS8bCSTTinbksLmlA/viewform)**

If you're reporting a bug or suggesting a change to an existing feature, use the separate feedback form. Include the game version, mod version, affected mutant, and what happened just before the issue if you can. [Bug reports and feedback](https://docs.google.com/forms/d/e/1FAIpQLSfl7f-oNiwjXjd7mUkfQoqBIhbJhQhhfV-ZmovjJVQ9orwuYQ/viewform)

## Included Mutants (32)

| Base enemy | Mutant | What to watch for |
| --- | --- | --- |
| Apex Predator (Duck) | **Quackback** | Actively fires 9.5m sonic shockwaves (`2.25×` total HP = 338 base) while following you that alert monsters within 16m, slam bystanders backward (ragdolling close players), and scatter loose valuables and carts. The followed player is exempt from normal quacks and sprint alarms, which charge faster (`1.65s`) unless you crouch. When Quackback transforms into Apex Predator mode, it unleashes crimson rage shockwaves every 2.6s (20m alert) that hit everyone without exemption. |
| Bella | **Fusebell** | Reads your route, tosses up to `6` timed cross charges (`2.6 s` fast / `5.9 s` relay fuses, `34` blast damage), and rings its bell (`0.78 s` warn) to ignite a charge when you enter its lanes, triggering chain ignitions (`0.52 s` warn) and aggressive post-blast / retaliation rushes. Step out of the marked lanes and watch for the rush. |
| Shadow Child | **Pickpocket** | A loot thief that only moves while nobody is looking at it. Looked at, it freezes. Unwatched, it creeps toward a valuable in short blinks (it prefers expensive items and cart cargo). When it gets close, the targeted valuable glows violet and it giggles with every blink. If it reaches the valuable unseen, it snatches it and both vanish to a far room. The item loses a quarter of its value (the thief's cut) and is marked by a violet light and pillar for 12 seconds. Stare at it for 7 seconds and it gives up and leaves. It never attacks players. Rule: keep eyes on it, or on your loot. |
| Chef | **Switchblade** | Reworked forged-blade duelist: charges a `0.62 s` red-gold Iai Draw into a `15.5 m/s` flash-dash slash (`28` dmg), rebounds off walls/doors with a `0.38 s` Reversal Cut (`26` dmg), launches twin **Crimson X-Waves** (`0.48 s` tell, `7.2 m`, `24` dmg) on landing/combo finishes alongside a `2.85 m` whirlwind (`20` dmg), and parries light hits (`<= 30` dmg -> `0.50` DR + riposte). |
| Animal | **Silkweaver** | Webs slow you, reveal your position, speed up the Animal, and stay after it dies. It spits sticky silk and can pull players in a white cocoon. Cocoons on fallen heads stay wrapped until torn open by a weapon or hard impact. On its own web, it can tear up the web to shorten a stun. |
| Clown | **Ringmaster** | Throws chains that pull targets into a kick or propel the Clown toward a wall. Its full-circle beam pulls targets and sends more chains from wall anchors. Bear traps remain after death, and its `2.85 s` final collapse fires a non-pulling 5-ray 3-layer rapid laser barrage (`22` dmg per hit, blocked by solid cover). |
| Robe | **Threadwraith** | Leaves breakable dolls along routes. An armed doll turns its glowing face toward you; stand in its glare for about a second and the Robe trades places with it, leaving a black shadow behind. A long chase (about 20 s) also builds one shadow, announced by a smoke puff and an unravel sound. Rules: at most 2 shadows at once, shadows last 12–15 s and move at normal speed, the Robe is 1.35× fast only while it has no shadows out, stunning it snaps all its shadows away, and killing it makes its dolls fall apart. |
| Banger | **Big Bang** | A `3.4×` Dreadnought raid boss (`750` solo HP + `300` per extra player) that cannot be lifted (`45 kg`), clears standard doorways, and fights across 3 phases with jumpable shockwaves, fissure novae, armor states, and `1.75×` Exposed Core windows after wall crashes or ultimates. Drops a `2.5×` value orb after its finale. |
| Gambit | **House Edge** | The roulette uses a different color for each available mutant and summons the selected enemy nearby. Defeating House Edge sets off its interrupt blast. |
| Tick | **Power Leech** | Blue links drain batteries within 5m by default. A wall breaks the connection. An orange line and a 1.7-second warning mark where it will shock. Sidestep or take cover. Its remaining charge drops as a usable crystal. |
| Peeper | **Deathgaze** | Sustained eye contact charges a Clown-style beam. Defeating it drops a Duct Taped Grenade from above. |
| Elsa | **Fenrir** | Freezes the floor as it moves. The ice makes players, enemies, valuables and carts slide, and Fenrir runs faster over it. Traffic and fire can clear it. |
| Pony | **Wrangler** | Throws three lassos (10 m). A caught player tumbles and is dragged for 2.8 s while the Pony gallops away from their team, then flung. Hit the Pony or cut the rope to free them. While roaming it strings shin-height cables across corridors; walking into one trips you, and the Pony sprints straight at you. Jump over cables or cut them. |
| Upscream | **Ambush Bug** | Hides instead of roaming, usually on the ceiling above a doorway or on a wall, and turns invisible. Listen for a quiet twitching noise, watch for trickling dust and a faint aura. Within 6.5 m in its sight (less if you crouch or crawl) it flickers into view for 0.55 s, then leaps at you (12 damage) and screams once, which keeps you down for 2.6 s and alerts monsters nearby, before running off to hide again. Idea by FaltineLord. |
| Headman | **Dullahan** | Four of the game's own animatronic heads circle it and watch every direction; a head that spots you turns its eyes on you first. Break line of sight, stay out of range, or crouch. In a chase it fires the heads one by one: a glowing, chattering head and an orange aim line give 0.6 seconds of warning, then the head flies straight (14 damage and a tumble). Side-step after it launches. Once all four are out it is blind behind until they return. Stunning it drops the heads. Idea by FaltineLord. |
| Gnomes | **Hooligan** | Each Gnome uses Rugrat behavior. They pick up valuables ahead of time and throw what they're carrying when they find a target. |
| Oogly | **Abductor** | Hunts by sound as well as sight. Deals reduced wrestle damage and rapidly carries caught players along accurate routes, dropping them beside another enemy, right by a pit edge, or far from teammates. |
| Spewer | **Skullblaster** | A larger, armored cyber-skull with `3.1×` extra mutant health and `4×` weight that hovers and fires three warned plasma beams (`52` damage) from flanking angles to cut off your escape. Sidestep the windup, then break line of sight behind solid cover. |
| Spewer | **Broodspitter** | A larger, brood-sac-covered mutant (2× mutant HP) that drips live McJannek larvae along its patrol path and vomits extra larvae in combat. If it latches onto a teammate's face, they remain infected with pulsing cysts and keep shedding live larvae for 16 seconds after detach. |
| Mentalist | **Mindward** | Surrounded by a constant psychic force field that blocks grabs and deflects bullets, melee hits, explosions, and thrown objects with zero non-pit damage while still taking knockback so you can push it into pits. When it charges its telekinesis attack, the force field expands over the whole gravity dome: players caught inside can grab and damage it normally, while shots and grabs from outside still cannot touch anything inside. Stunning Mindward shatters the shield completely. |
| Heart Hugger | **Heartbreak** | Grows flowers and vines. Its gas can give valuables, carts, and tools wings and pull them in for a bite. Cut the vines to stop affected flowers. |
| Headgrab | **Necromancer** | Fog mutes nearby in-game voice chat and hides decoys that look like your crew. They can help carry loot, then turn on you. They copy appearances and use game sounds. |
| Headgrab | **Gravekeeper** | Stealth necromancer that avoids player sightlines, silences footsteps/aura while unrevealed, steals dropped `EnemyValuable` orbs (`1.65 m` reach) to carry to secluded rooms, and channels an interruptible `4.5 s` ritual to resurrect the orb's original fallen enemy — normal or mutant — with a buff (`1.20×` speed for `18 s`, `2.5 s` initial stun immunity; deal `>= 25` damage, stun it, or grab the orb back to interrupt). Also lures with sound decoys, ambushes from behind (`26` dmg), and vanishes in soul-smoke (`6.5 m/s` sprint). |
| Rugrat | **Railgun** | Unarmed near players (`<= 13 m`), sprints away at `7.2 m/s` while scavenging valuables, weapons, carts/vehicles, or **already-detached doors** within `18 m` (also preloads when roaming). Uses held items as a physical shield and throws projectiles that track early in flight. |
| Loom | **Mirrorbound** | Seals an exit while occupying a room with multiple entrances. The mirror projects a translucent copy that mirrors Loom's movements and can hit players. |
| Hidden | **Hijacker** | **Phantom Cloak** hides its aura while unrevealed and not hauling a cart. Kidnaps a player (`25` dmg) beside another monster or drags carts away, teleports to cover on hurt (**Shadow-Slip**, `0.60` DR), and shocks/blinks away if grabbed unstunned (`12` dmg). |
| Huntsman | **Ricochet** | Fires a visible ricochet shot that bounces up to 10 times. A thick orange line then shows the bounce path for 0.8 seconds before a glowing round retraces it. Step off the line. |
| Trudge | **Rupture** | Sweeps the ground with shockwaves, leaps into a `0.30` DR slam, shoves objects with wall cascades, resists long/repeated stuns (`0.55×`, max `2.0 s` / `1.25 s`), and wakes from stuns with `7 s` **Seismic Poise** (stun immunity + `0.25` DR) and a `3.8 m`, `20` dmg **Rebound Shockwave**. |
| Birthday Boy | **Boomday Boy** | Sets more balloons and warns before throwing grenades while hostile. Defeating it gives a short warning before the balloon chain and scatters eight grenades on staggered fuses. |
| Cleanup Crew | **Blast Crew** | Throws a volley of explosive heads and produces three heads on defeat. |
| Reaper | **Ronin** | Uses samurai-inspired windups, slash effects, and afterimages. |
| Bowtie | **Singularity** | Its yell is a gravity field that pulls in players and loose loot, burns anyone dragged into its core (6 damage every 0.6 s) and ends in an outward burst (15 damage and a fling within 4.5 m) that also fires the caught loot at you. Its death burst scatters everything nearby. |

Quackback's quack shockwaves, Broodspitter's larva infection, Mindward's force-field mechanics, Dullahan's orbiting, fired animatronic heads, and Ambush Bug's hide-and-pounce were suggested by **FaltineLord**.

## Spawns, rewards, and settings

- On normal levels, each eligible enemy or group rolls once at the displayed level times `ChancePerLevel` (default **0.05**), capped at `MaxChance` (default **0.5**). That gives **5% on level 1, 20% on level 4, 45% on level 9, and 50% on level 11**. Hosts can set either value between 0 and 0.5. Every fifth level is a surge with guaranteed rolls. The disabled-mutant list and default limit of **six mutant bodies per level** apply to surge levels too.
- Most mutants start at **1.5×** their base enemy's health; heavier enemies with `>= 350` base HP scale at **1.25×**. Big Bang scales separately as a raid boss. Dropped mutant orbs sell for **1.5×** their original rolled value (**2.5×** for Big Bang's raid boss orb) and have a visual effect unique to the mutant.
- The lobby host's spawn chance, surge interval, cap, and list of mutants excluded from natural spawns apply to everyone. The configuration file is `BepInEx/config/com.matsu.repomutations.cfg`.
- **In-game & per-mutant toggles:** Open **Settings -> MUTANTS** from the Main Menu, Lobby, or Pause (`ESC`) menu to toggle any of the 32 mutants ON or OFF with localized names, base enemy labels, aura colors, and `[ALL ON]` / `[ALL OFF]` buttons—no extra UI mod required. All 32 `[Mutants]` `true/false` settings are also exposed to `REPOConfig` and `r2modman`'s Config Editor, stay in live two-way sync with `[Mutation] DisabledMutants`, and update the room immediately when changed by the lobby host.
- **Updating backs up the previous Mutant Enemies configuration and restores defaults on the first launch of the new build.** Look in `BepInEx/config/com.matsu.repomutations.backups/` for the previous settings.
- The file contains settings used by the current build, including `PowerLeech`, `Ronin`, and `BlastCrew`. Orb price multipliers are fixed at `1.5×` (standard mutants) and `2.5×` (Big Bang).
- Mutant names and Battery Crystal text follow the in-game English or Japanese language setting.

## Installing and playing together

1. Update `matsu-RepoMutantEnemies` in your R.E.P.O. mod manager profile. The package requires BepInExPack and REPOLib 4.5.1. [REPOLib 4.5.1](https://thunderstore.io/c/repo/p/Zehs/REPOLib/v/4.5.1/)
2. Update every player in the lobby to the same build and launch with **Modded**. For manual installs, put `Matsu.MutantEnemies.dll` in that profile's `BepInEx/plugins` folder and remove any older Mutant Enemies DLL from the profile.
3. To verify a manual install, look for `[Mutation Sync] Ready` in `BepInEx/LogOutput.log`. The host log also reports whether each participant announces the same build.

Release testing covered solo play, one authenticated host in a private room, and server-delivered events exercised with guest authority. A two-PC playtest is still pending.

## 日本語

おなじみのR.E.P.O.の敵が、専用の攻撃・罠・追跡AIを持つ変異体として出現します。変異体は色付きのオーラが目印です。ピエロは鎖で引き寄せて蹴り、アニマルは帰り道にクモの巣を張り、仲間のふりをした偽物がカートのそばに現れます。

**2.1.2では通常の変異体オーブ価格倍率を `1.5倍`（従来値）に維持し、ビッグバンのレイドボスオーブ倍率を `2.5倍` へ調整しました。** **2.1.1ではヘッドグラブの第2変異体「墓守（Gravekeeper）」の追加で全32種となり、さらにビッグバン（ドクロ）のドレッドノート型レイドボス全面リメイク（ドア通過可能な3.4倍サイズ、ソロ750HP＋人数加算、スタン中も45kg固定で持ち上げ即死不可、壁激突・大技後の炉心露出1.75倍弱点）、返し刃（カエルシェフ）の居合＆壁反射＆真紅X字斬撃波リワーク、座長（ピエロ）の引き寄せ廃止型高速ビーム乱射、4体の弱め変異体強化（ベラ・赤ん坊・トラッジ・透明人間）、元HP 350以上の大型敵の変異倍率 `1.25倍` 調整、スカルブラスター微弱体化、向きずれ修正、影縫い・特異点の初回ラグと高レベル時のロード遅延解消を行っています。** **2.1.0で、すべての敵に変異体がそろいました。アップスクリームの変異体「待ち伏せ虫」（原案：FaltineLord さん）は、ドアの上や壁に透明になって隠れ、近づくと飛びかかって叫びます。ヘッドマンの変異体「デュラハン」（原案：FaltineLord さん）は、周りを回る本編サンストーンバレーのアニマトロニクスの頭4つが全方向を見張り、追跡中はその頭を撃ち出してきます。リバーブは「跳弾」、だるまさんは「ネコババ」に名前を変えました。あわせて複数の変異体を公平で分かりやすくし、カクつきを減らしました。影縫い（ローブ）は分身が最大2体になり出現前に予告が出ます。ネコババ（シャドウチャイルド）は「見ていない間だけ動く貴重品泥棒」に作り直しました。跳弾（狩人）は反射弾だけに絞りました。フェンリル（エルサ）の氷は幅が広がりしっかり滑るようになりました。ラングラー（ポニー）は投げ縄で引きずり回し、通路にケーブル罠を張ります。返し刃（カエルシェフ）は着地の回転斬りを覚え、ラプチャー（トラッジ）の攻撃は確実に当たるようになりました。座長（ピエロ）・ラプチャー（トラッジ）と全変異体の共通処理は負荷を大きく減らしました。** **2.0.8ではスピューワーの第2変異体「宿り口（Broodspitter）」とメンタリストの変異体「念結界（Mindward）」を追加し、アヒル変異体「鳴き返し（Quackback）」も大幅に強化・改修しました（追従中も能動的に9.5m衝撃波を放って16m以内の敵を呼び、非追従プレイヤーと周囲の貴重品・カートを大きく吹き飛ばし、近距離では転倒させ、捕食者形態では無差別の怒号衝撃波を連発・体力も338HPへ強化）。また、外部MOD不要で各変異体を個別ON/OFFできるゲーム内画面「設定 -> 変異体設定（MUTANTS）」も追加しています（`[Mutants]` 個別設定は `DisabledMutants` と双方向同期し、`REPOConfig` からも操作可能）。** 2.0.7ではスカルブラスターを追加し、アブダクターを低ダメージ・高速運搬型に改修し、他MODのオーブ上限引き上げによるオーブ大量発生を修正しました。 2.0.3から、通常の変異率はレベル1で5%、表示レベルごとに5ポイント上がり、最大50%です。「鳴き返し」「導火鈴」「ネコババ」「返し刃」「スカルブラスター」「宿り口」「念結界」「墓守」「デュラハン」「待ち伏せ虫」を含む、全32種類が出現します。未改修の旧変異は通常出現とハウスエッジのルーレットの対象外です。Wesley’s Enemies連携は未対応です。

### 変異体の案を募集中！

「あの敵がこう動いたら面白そう」と思ったら、ぜひ送ってください。**元になる敵と、やってほしいことの2つだけ**で送れます。短い案も歓迎です。クレジット名は任意です。フォームはログインなしで開けます。 **[変異体案を送る](https://docs.google.com/forms/d/e/1FAIpQLScYAr475ggIn5U0tJoI60s2wt0xXZdOShS8bCSTTinbksLmlA/viewform)**

不具合や既存の仕様への要望は、別のフォームで受け付けています。ゲームとMODのバージョン、対象の変異体、直前の状況が分かると調べやすいです。 [不具合・要望フォーム](https://docs.google.com/forms/d/e/1FAIpQLSfl7f-oNiwjXjd7mUkfQoqBIhbJhQhhfV-ZmovjJVQ9orwuYQ/viewform)

### 収録変異体（全32種類）

| 元の敵 | 変異体 | 主な能力 |
| --- | --- | --- |
| アヒル | **鳴き返し** | 体力338へ強化。追従中も能動的に9.5mの3重ソニック衝撃波を放ち、16m以内の敵を呼び寄せながら追従相手以外のプレイヤーを強く吹き飛ばし（近距離は転倒）、置いてある貴重品やカートまで押し流します。ダッシュ警戒は1.65秒で蓄積し22.5m範囲へ仲間を呼びます（しゃがむと高速解除）。さらに捕食者形態へ変身すると追従免除なしの怒号衝撃波（8.5m／20m警戒）で周囲を一掃します。 |
| ベラ | **導火鈴** | 専用AIで先回りし、最大6個の十字爆弾を配置（即応2.6秒・連鎖5.9秒、威力34）。範囲に近づくとベル予告（0.78秒）から一斉起爆し、誘爆（0.52秒）や被弾後・爆破後の突進ラッシュを仕掛けます。 |
| シャドウチャイルド | **ネコババ（Pickpocket）** | 誰にも見られていない間だけ動く貴重品泥棒です。見られている間は止まります。見ていないと、貴重品（高価な物やカートの中身を優先）へ少しずつ瞬間移動で近づきます。近くまで来ると狙われた貴重品が紫に光り、移動のたびにくすくす笑います。見られずに貴重品へたどり着くと、それを奪って遠くの部屋へ一緒に消えます。盗まれた貴重品は価値が4分の1減り（盗人の取り分）、12秒間紫の光と柱で場所が分かります。7秒見つめ続けると諦めて去ります。プレイヤーは攻撃しません。ルール：だるまさんか積荷から目を離さないこと。 |
| カエルシェフ | **返し刃** | 居合剣士へ全面リワーク。赤金の居合構え（0.62秒）からの超高速フラッシュ斬り（15.5m/s・28ダメージ）、壁や扉への接触・コンボ中反転で発動する壁反射リバーサル斬り（予告0.38秒・26ダメージ）、飛翔する真紅X字斬撃波（予告0.48秒・射程7.2m・24ダメージ）＋着地回転斬り（2.85m・20ダメージ）、さらに30ダメージ以下の軽攻撃を半減して反撃するブレードパリィを持ちます。 |
| アニマル | **繭織り** | 地面に巣を張り、踏んだプレイヤーを減速させて位置を察知します。糸弾や白い繭で拘束し、倒れた仲間の頭も包みます。頭の繭は時間でほどけず、武器や強い衝撃で裂けます。巣は討伐後も残り、繭織りが巣の上でスタンした場合は巣を引き裂いて早く復帰します。 |
| ピエロ | **座長** | 鎖で引き寄せて蹴り、壁へ鎖を投げて高速移動します。360°ビームと壁からの追撃、討伐後も残るトラバサミを備え、最期の2.85秒間は引き寄せなしの5方向3層レーザー乱射（最大14連射・各22ダメージ・遮蔽物で防御可能）を行います。 |
| ローブ | **影縫い** | 通路などに壊せる人形を置きます。作動中の人形は光る顔を近くの人へ向けます。その視線の中に約1秒留まると、ローブが人形と入れ替わって現れ、元の場所に黒い分身を残します。約20秒追い続けたときも、煙と糸がほどける音の予告のあとに分身が1体出ます。ルール：分身は同時に最大2体、12〜15秒で消え、速さは通常どおり。ローブ本体は分身がいないときだけ1.35倍速。スタンさせると分身はすべて消え、倒すと人形も崩れます。 |
| ドクロ | **ビッグバン** | ドアを通れる3.4倍サイズ・専用ボスHUDと装甲を持つ単体レイドボス（ソロ750HP／人数加算、持ち上げ不可の45kg固定）。装甲状態と壁激突・大技後の炉心露出（被ダメ1.75倍）を持ち、撃破時は最後のあがき後に2.5倍価値のオーブを落とします。 |
| ギャンビット | **ハウスエッジ** | 色で分かれたルーレットで、出目に対応する変異体を召喚します。討伐時は中断時と同じ爆発が起きます。 |
| ダニ | **パワーリーチ** | 青い糸で標準5m以内の電池を吸電します。壁で遮れます。橙色の線と予告が出たら電撃まで1.7秒。横へ外れるか、壁の裏に隠れてください。残った電力は充電に使える結晶になります。 |
| のぞき魔 | **デスゲイズ** | 視線を受け続けると目からビームを放ち、倒されると天井側からダクトテープ付きグレネードを落とします。 |
| エルサ | **フェンリル** | 通った床を凍らせます。プレイヤー・敵・貴重品・カートが滑り、フェンリルは氷の上で加速します。 |
| ポニー | **ラングラー** | 投げ縄を3本投げます（射程10m）。捕まると転倒し、ポニーが仲間から離れる方向へ駆ける間2.8秒引きずられ、最後に投げ飛ばされます。ポニーを攻撃するか縄を切れば解放されます。徘徊中は通路にすねの高さのケーブルを張り、引っ掛かると転倒し、ポニーが爆速で駆けつけます。ジャンプで越えるか、切ってください。 |
| アップスクリーム | **待ち伏せ虫（Ambush Bug）** | うろつかずに、主にドアの真上の天井や壁に張り付いて透明になって隠れます。小さなカサカサ音、落ちてくるほこり、薄いオーラが手がかりです。視線の通る6.5m以内（しゃがみ・伏せでは短くなります）に近づくと0.55秒ちらついて姿を現し、飛びかかって（12ダメージ）1回叫び（2.6秒倒され、周りの敵も呼び寄せます）、そのあと逃げて別の場所に隠れます。原案：FaltineLord さん。 |
| ヘッドマン | **デュラハン（Dullahan）** | 周りを回る本編のアニマトロニクスの頭4つが全方向を見張り、見つけた頭は先に目をこちらへ向けます。視線を切る・距離を取る・しゃがむと見つかりにくくなります。追跡中は頭を1つずつ撃ち出します。光ってあごを鳴らす頭と橙色の照準線が0.6秒予告し、そのあと頭が一直線に飛びます（14ダメージ＋転倒）。発射を見てから横へよけてください。4つ撃ち終えると戻るまで背後は見えません。スタンさせると頭は落ちます。原案：FaltineLord さん。 |
| ノーム | **フーリガン** | 各個体が赤ん坊のように動きます。先に貴重品を拾って持ち歩き、相手を見つけたら投げます。 |
| ウーグリー | **アブダクター** | 音にも反応して素早く急襲し、拘束ダメージを低く抑える代わりに高速かつ的確なルートでプレイヤーを敵のそば・奈落の縁・仲間から離れた部屋へ運び去ります。 |
| ゲロ吐き（スピューワー） | **スカルブラスター** | 一回り大きく重い装甲頭蓋骨（追加体力3.1倍）。横へ回り込みながら予告つきのプラズマレーザー（威力52）を3連射して逃げ道をふさぎます。予告を見て横に避け、壁の裏へ隠れてください。 |
| ゲロ吐き（スピューワー） | **宿り口（Broodspitter）** | 背中や顎に緑色の幼虫嚢胞を宿した大型変異体（体力2倍）。移動経路にマクジャネックの本物の幼虫を落とし、嘔吐攻撃でも幼虫を噴射します。顔に張り付かれたプレイヤーは解除後も16秒間感染し続け、周囲に幼虫を落とし続けます。 |
| メンタリスト | **念結界（Mindward）** | 常にまとった念力結界で掴み・弾丸・武器攻撃・投擲物を弾き返し、奈落以外のあらゆるダメージを無効化します（ノックバックは受けるため奈落へ突き落とすことは可能）。念力攻撃を構えると結界が攻撃範囲全体へ広がり、結界の内側にいるプレイヤーだけは掴みや攻撃が通るようになります（外からの干渉は内部の味方や貴重品も含めて無効）。スタンさせると結界は消滅します。 |
| ハートハガー | **ハートブレイク** | ツタと花を育てます。ガスで貴重品・カート・道具にも羽が付いて引き寄せられ、噛みつきの対象になります。 |
| ヘッドグラブ | **ネクロマンサー** | 霧でゲーム内ボイスが遮られ、仲間の姿をした偽物が運搬を手伝うふりをします。 |
| ヘッドグラブ | **墓守（Gravekeeper）** | プレイヤーの視界コーンと射線を避けるステルスAIを持ち、未発覚中はオーラと足音を消して行動します。落ちている敵オーブ（1.65m範囲）を奪って人気のない場所へ運び、4.5秒の儀式でそのオーブを落とした元の敵（通常敵なら通常敵、変異体ならその変異体）を「18秒速度1.2倍＋初期スタン無効2.5秒」の強化付きで蘇生します（25ダメージ以上・スタン・オーブ奪還で中断）。偽音ルアー、ライト明滅つきの背後奇襲（26ダメージ）、煙ダッシュ逃走も使います。 |
| 赤ん坊 | **レールガン** | 何も持たずプレイヤーから13m以内に近づかれると7.2m/sの爆速で逃げながら周囲18mの貴重品・武器・カート/車両・**すでに外れている扉**を探して武装します（未所持の徘徊時は事前装填も実施）。持った物で攻撃を防ぎ、序盤追尾する投擲物を放ちます。 |
| ルーム | **ミラーバウンド** | 複数の入口がある部屋の出口を鏡で封鎖し、鏡越しに本体と連動する半透明の幻影が攻撃します。 |
| 透明人間 | **ハイジャッカー** | ファントム・クロークで未発覚かつカート運搬中以外はオーラを消します。誘拐ダメージを25へ強化し、被弾時は煙を出して遮蔽物へ反撃ワープ（被ダメ0.60軽減）、非スタン時に掴まれると電撃解除（12ダメージ＋即ワープ）を行います。 |
| 狩人 | **跳弾（Ricochet）** | 最大10回跳ね返る弾を撃ちます。その後、太い橙色の線で反射経路を0.8秒表示してから、光る弾が同じ経路をたどります。線の上から離れてください。 |
| トラッジ | **ラプチャー** | 前方衝撃波や0.30軽減付きの跳躍叩きつけで周囲と運搬物を吹き飛ばします。スタン時間が短縮され（0.55倍、初回最大2.0秒／連続1.25秒）、スタン復帰時に7秒の耐震ポイズ（スタン無効・被ダメ0.25軽減）と3.8m・20ダメージのリバウンド衝撃波を放ちます。 |
| バースデーボーイ | **爆誕ボーイ** | 爆発する風船を張り、戦闘中は予告を出してグレネードを投げます。討伐時は予告のあとに風船が順に爆発し、8方向に飛んだグレネードも時間差で爆発します。 |
| 清掃員 | **爆裂清掃員** | 爆発する頭をまとめて投げ、倒すと頭が3つ出ます。 |
| カカシ | **浪人** | 居合風の予告、斬撃、残像を使います。 |
| 蝶ネクタイ | **特異点** | 叫びが重力場になってプレイヤーや散らかった貴重品を引き寄せ、中心まで引き込まれると0.6秒ごとに6ダメージを受けます。叫びの終わりには外向きの衝撃波（4.5m以内に15ダメージと吹き飛ばし）が出て、捕まえた物も撃ち出してきます。討伐時は周囲の物をまとめて弾き飛ばします。 |

鳴き返しの鳴き声と衝撃波、宿り口の幼虫感染ギミック、念結界のバリア仕様、デュラハンの周回して撃ち出される頭、および待ち伏せ虫の隠れて飛びかかる動きの原案は **FaltineLord** さんです。

### 出現ルール・設定・導入

- 通常レベルでは、対象の敵・群れごとに「表示レベル × `ChancePerLevel`」で抽選し、`MaxChance` が上限になります。初期値はそれぞれ **0.05** と **0.5**。**レベル1で5%、4で20%、9で45%、11で50%** です。ホストは両方とも0～0.5の範囲で設定できます。5の倍数のレベルは確定抽選で、除外設定と**1フロア6体まで**の初期上限が適用されます。
- 通常の変異体は本編の敵の **1.5倍**（元HPが **350以上** の敵は **1.25倍**）の体力を持ちます。変異オーブの価格は通常 **元値の1.5倍**、ビッグバンのレイドボスオーブは **2.5倍** で、変異体ごとに異なる見た目です。ビッグバンの体力は生存人数で決まります。
- 全員が同じビルドを使用してください。出現率・上限・通常出現から除外する変異体はホストの設定が反映されます。`BepInEx/config/com.matsu.repomutations.cfg` で編集できます。
- **ゲーム内トグル（設定 -> 変異体設定）：** メインメニュー・ロビー・ポーズ（`ESC`）画面の **設定（Settings） -> 変異体設定（MUTANTS）** から、全32体の変異体を元の敵名・オーラ色つきで個別にON/OFFできます（`すべてON` / `すべてOFF` の一括ボタンつき・外部UI不要）。ロビー内でホストが切り替えると即座にルームへ反映されます。さらに `[Mutants]` セクションの個別32項目（`true/false`）として `REPOConfig` や `r2modman` の Config Editor からも操作でき、`[Mutation] DisabledMutants` とリアルタイムで双方向同期します。
- 更新後の初回起動時に、以前のMUTANT ENEMIES設定を `BepInEx/config/com.matsu.repomutations.backups/` に保存してから初期値へ戻します。
- 設定ファイルには現行版で使う項目が並びます。`PowerLeech`、`Ronin`、`BlastCrew` などを調整できます。オーブ価格は通常1.5倍・ビッグバン2.5倍固定です。
- 手動で導入するときはBepInExとREPOLibを入れ、使うプロファイルの `BepInEx/plugins` に `Matsu.MutantEnemies.dll` を1本置いて **Modded** で起動します。起動ログの `[Mutation Sync] Ready` で読み込みを確認できます。

ソロとホスト1人の非公開ルームで動作を検証し、サーバー経由のイベントを参加側の権限でも確認しています。別PC同士でのプレイは未確認です。
