# 2.2.1

- **New mutant — Walking Cavern (Bowtie, ID 53):** A second natural Bowtie mutant based on an idea by **FaltineLord**, expanding the roster alongside Toxic Lover from 36 to **38** mutants.
  - **Blind cavern predator:** Vanilla visual locks and eye-tracking are completely suppressed; custom stone blindfolds, cavern mantle plates, roost arch, and stalactites/stalagmites give it a cave silhouette (zero colliders).
  - **Amplified acoustic scouting:** Orbiting official Halloween bats (`particleHalloweenBats`) listen across an amplified radius (up to `19.0 m`, `2.6×` radius, attenuated `0.65×` through walls) for sprinting, jumping/sliding, footsteps, crouching movement, and game noises (`EnemyDirector.SetInvestigate`). Uncovered noise dispatches a Scout Bat Sortie that deals light damage (`5`) and sticks pulsing 3D echolocation sonar rings (`8.5 s`) onto the player, guiding Walking Cavern to investigate.
  - **Bat swarm spew (replaces wind push):** Within `11.5 m` of a pinged uncovered player, it spews `2` large chaotic bat swarms (`3` during Final Extraction, up to `3` active, `11.5 s` duration) that climb vertically across rooms and high ledges, deal rapid bites (`4` dmg every `0.45 s`), and obscure vision with fluttering camera bats and a dark shroud.
  - **Cover & counterplay:** Hiding under solid overhead cover (`1.15 m` clearance while crouching/crawling) or inside hide furniture / vents (`HideTriggers`, `CrawlTrigger`) completely blocks acoustic scouting, swarm bites, and vision obstruction while accelerating ping decay (`2.5×`). Bats cannot be damaged directly, stunning Walking Cavern disperses all large swarms, and killing/despawning it removes every bat and sonar ping.
  - **Visuals & sync:** Official Halloween bat emitters + procedural fallback sprites, `11`-piece custom cavern/echolocation orb motif, EN/JA names (`Walking Cavern` / `歩く洞窟`), Bestiary page, and full host-authoritative multiplayer sync.
- **New mutant — Toxic Lover (Heart Hugger, ID 54):** A second natural Heart Hugger mutant based on an idea by **FaltineLord**.
  - **Briar thorns & venom glands:** Custom 3D briar base spikes, swaying stem thorn collars attached directly to `springLimbs`, head crown thorns, pulsing emerald venom sacs, and nectar blisters (zero colliders).
  - **Toxic gas cloud (no pull):** Replaces Heart Hugger's pull guider with toxic clouds that briefly tumble-stun (`0.85 s`, `5.5 s` immunity cooldown) and apply exposure-scaled DoT poison (`4.5 s` initial + `4.0 s` per cloud second up to `28 s`, dealing `2` dmg every `1.0 s`) alongside green eye flash, poison fumes, and a localized **TOXIC POISON / 猛毒状態** HUD timer.
  - **Full-HP cures & level-only emergency packs:** Health Packs and Swiftbroom green healing potions (`ValuableSmallPotion` → `EnemyTickHealAura`) cure poison **even when the player is at full HP**. At match start, if a Toxic Lover is present, `1` level-only Small Health Pack per player spawns in random non-Truck/non-Start rooms (`ToxicFieldHealthPack`); it does not decrement purchased stats on use and dissolves cleanly before leaving the level or entering the Truck.
  - **Proximity snap-bites & always-active thorns:** Approaching within `2.85 m` triggers fast `ChompGasp` -> `Chomp` bites (`0.55 s` windup, `2.2 s` cooldown), and dangerous thorns deal `8` initial + `6` recurring damage every `0.65 s` to anyone grabbing its body—**even while stunned**.
  - **Visuals & sync:** Emerald venom lights/particles, `11`-piece custom thorn/venom orb motif, EN/JA names (`Toxic Lover` / `トキシックラバー`), Bestiary page, and full multiplayer sync.
- **Settings -> MUTANTS & Bestiary** updated to **38** mutants (`Walking Cavern` and `Toxic Lover` each have `[Mutants]` toggles and bilingual Bestiary pages with live 3D orb previews), alongside full dual-variant split/isolation support on `Bowtie` (`Singularity` / `Walking Cavern`) and `Heart Hugger` (`Heartbreak` / `Toxic Lover`).
- **3D Mutant Orb & Bestiary Orb Overhaul:** Replaced stretched primitive orb attachments and uniform hot-pink vanilla glass across all 38 mutant orbs with a sculpted 14-mesh 3D motif kit (`orbmotifs.obj`), per-mutant outer glass / inner core / speckle / Fresnel recoloring, 2-tone solid/dark metallic relics + additive energy glow, physical grab & velocity tilt reactivity, viewer eye-tracking on ocular motifs, and clean native restoration when `[Visuals] MutantOrbEffects` is turned off. Also upgraded the **Mutant Bestiary** live 3D orb preview from an opaque sphere to a translucent native-shader glass soul-orb shell with an inner glowing nucleus and soft backlight halo (keeping undiscovered `???` entries as pure matte dark silhouettes).

# 2.2.0

- **New mutant — Banshee (Robe, ID 51):** A second natural Robe mutant based on an idea by **FaltineLord**, expanding the roster alongside Cerberus from 34 to **36** mutants.
  - **Never strikes, never dies:** All Robe attack states (swipe, stuck attack, look-under attacks) are blocked. Damage that would take it below `30%` HP is capped there and makes it flee at `2.1×` speed for `9 s`, untouchable, after which it heals to full and ignores players for `16 s`. Stuns and knockback still work. Falling into a pit bounces it back up and returns it to its last safe floor without harm.
  - **Keening:** When it spots a player it follows at `4.2 m` and cries every `6.5 s` (`15–23 s` while wandering). Each cry drains up to `42` stamina over `1.6 s` within `12.5 m` (radius cut to `55%` through walls; at least `40%` of the drain at the edge), is heard through every muffling effect, and sends all monsters within `16 m` to investigate. Expanding spectral rings show the cry's reach.
  - **Clinging mist:** It trails mist patches (`30 s`, up to `18`) that slow players to `62%` speed, darken and desaturate their view behind a drifting veil, and muffle all sound except the Banshee's cries. Stunning it disperses its mist.
  - **Final Extraction:** Faster (`1.35×`), follows at `2.6 m`, cries every `4.2 s` with a `15 m` radius and `58` stamina drain, pings monsters to the player within `24 m`, leaves longer-lasting mist, and seeks out the nearest player every `12 s`.
  - **Visuals & sync:** Seven orbiting veil wisps, a glowing mouth and trailing mist on the Robe, a custom 10-piece orb motif, EN/JA names (`Banshee` / `バンシー`) and full multiplayer sync.
- **New mutant — Cerberus (Elsa, ID 52):** A second natural Elsa mutant based on an idea by **FaltineLord**.
  - **Which one is real?** On sighting a player within `14 m` it vanishes in smoke and returns as three identical dogs that run between spots around the players, bark in unison and beg for pets. The real dog casts a shadow, leaves glowing paw prints and never flickers; the doubles cast none and flicker now and then.
  - **Pet the real one:** Pet the real dog `5` times (one pet counts every `0.45 s`) within `26 s` (`+4 s` per extra player, up to `38 s`). Each dog shows a pet counter and timer. The pack reshuffles with a whistle and smoke every second pet or every `9 s`. Grabbing at a double makes it fizzle (it re-forms after `3 s`) and costs `4 s`.
  - **Success:** The doubles fade away, the real Elsa trots off happy, and players within `8 m` heal `15` HP. It will not play again for `90 s`.
  - **Failure:** Running out of time or hurting any of the three (including a prop thrown into a double) turns them all into hellhounds. The real Elsa transforms as usual; each double telegraphs for `1 s`, lunges once (`15 m/s`, `30` damage, `1.2 s` tumble) and burns away. Doubles are visual only: they drop no orbs and never count as enemies.
  - **Visuals & sync:** Mirrored Elsa doubles, smoke/sparkle/hellfire puffs, paw prints, per-dog pet badges, a custom 9-piece orb motif, EN/JA names (`Cerberus` / `ケルベロス`) and host-validated fake-pet sync.
- The **Settings -> MUTANTS** grid now lists 36 mutants (`3×12`), and both new mutants have their own `[Mutants]` toggle. Disabling Threadwraith or Fenrir lets Banshee or Cerberus still roll on their base enemy.
- **New — Mutant Bestiary:** Open **Settings -> MUTANTS -> BESTIARY** (main menu, lobby or pause menu).
  - **All 36 mutants have a page**, in English and Japanese: summary, abilities, tells, counters and a short field note, plus base enemy, role, a `1–5` threat rating and idea credits.
  - **Live 3D preview:** each page renders the mutant's own orb motif turning in a small studio. Undiscovered mutants show as a black silhouette named `???`, with only their base enemy as a clue.
  - **Research levels (★☆☆ → ★★★):** meet a mutant to register it (summary and abilities). Meet it twice, or be killed by it, to unlock tells and counters. See one die, or meet it five times, to unlock the field note. A mutant counts as met when it is on your screen, within `24 m` and not behind a wall, or when it hurts you.
  - **Your records:** encounters, times you saw it defeated, times it killed you, and first/last meeting dates. Progress is saved per machine in `BepInEx/config/Matsu.MutantEnemies.bestiary.txt` and survives updates and config resets.
  - **Ranks and progress:** an overall research percentage and five ranks from Rookie Surveyor to Mutant Doctor. Sort the list by book order, threat, research or base enemy.
  - **In-game notices:** a toast slides in when a mutant is added or its research level goes up. `[Bestiary] Notifications` turns them off, and `[Bestiary] UnlockAll` shows every page fully researched without touching your saved progress.
- **New — Floor events:** from level 2, each level has a `25%` chance (`[FloorEvents] Chance`) of a random event, announced with a banner at the start and a tag in the top right corner:
  - **Mutant Night:** mutation chance doubled (at least `+15` points). Mutant orbs are worth `1.3×` more.
  - **Bounty:** one mutant gets a gold on-screen marker with its distance. Its orb is worth `2×` more, and everyone is told when it is claimed. Banshee, which cannot die, is never the bounty.
  - **Shrouded Floor:** mutant auras are hidden. Mutant orbs are worth `1.6×` more.
  - **Calm before the Storm:** no natural mutants on this floor, and the next floor is a **Storm**: every enemy mutates and mutant orbs are worth `1.25×` more.
  - The existing guaranteed surge every 5 levels is now announced as **Mutation Surge**. The host's event applies to everyone, and `[FloorEvents] Enabled` turns random events off.
- **Lighter:** the plugin DLL is down from `5.8 MB` to `2.3 MB` (model files are now compressed), and the package icon from `1.4 MB` to `90 KB`. Cerberus's hidden doubles no longer copy the real dog's pose, the Banshee's veil skips work while off screen or when no mist is out, and the new HUD and floor-event checks only update when something changes.
- **Fewer sudden stutters:** Snatcher (Hidden) no longer measures nav-mesh paths from every point of the level to every extraction every 0.4 s while a cart is near; the table is built once per level, a little each frame. Abductor (Oogly) builds its carry map gradually while it roams instead of all at once when it grabs someone (that was tens of thousands of ray casts in one frame), and only measures the nearest pits, enemies and sites. Robe dolls check one relocation at a time, and Necromancer, Heartbreak and Deadeye no longer create new lists every frame.
- **Stutter log:** when a frame takes longer than `80 ms`, one line in the BepInEx log says how much of it was this mod and which mutants (`[Debug] StutterLog`, `StutterThresholdMs`). If you still get hitches, sending that line helps a lot.

## 日本語

# 2.2.1

- **新変異体「歩く洞窟（Walking Cavern / ボウタイ・ID 53）」を追加：** **FaltineLord** さんの原案をもとに、ボウタイの第2自然出現変異体を追加しました。トキシックラバーとあわせて全36種から **全38種** になりました。
  - **盲目の洞窟棲み：** 通常の視覚検知や視線ロックを完全に無効化し、石の目隠し・洞窟外殻・止まり木アーチ・鍾乳石/石筍の専用3Dパーツ（当たり判定なし）を追加しています。
  - **高感度の音響索敵とエコーロケーション：** 本編のハロウィンイベント用コウモリ（`particleHalloweenBats`）が周囲を旋回し、最大 `19.0 m`（`2.6倍`・壁越し `0.65倍`）の音（ダッシュ・ジャンプ/スライディング・足音・しゃがみ移動・物音）を拾うと偵察コウモリを放ちます。遮蔽物に隠れていない相手に命中すると小ダメージ（`5`）を与え、`8.5秒` 間パルス発光する3Dエコーロケーション音波リングを貼り付けて本体を誘導します。
  - **コウモリの大群吐き出し（風吹き飛ばしを置換）：** 音波がついた未遮蔽のプレイヤーへ `11.5 m` 以内に近づくと、風のかわりに `2` 群（最終抽出中は `3` 群・同時最大 `3`・持続 `11.5秒`）の凶暴なコウモリ群を吐き出します。大群は別の部屋や高い足場（Y軸上昇）まで追いかけ、`0.45秒` ごとに `4` ダメージの連続噛みつきと、画面内を舞うコウモリ＋暗転による視界妨害を与えます。
  - **遮蔽物・通気口による完全対策と解除条件：** 家具の下・通気口（`HideTriggers` / `CrawlTrigger`）・低い天井の下でのしゃがみ/伏せで全コウモリの索敵・ダメージ・視界妨害を完全に防げ、音波の減衰も `2.5倍` 早まります。コウモリ自体にはダメージを与えられませんが、歩く洞窟をスタンさせると吐き出された大群が消滅し、撃破・消滅させると周囲のコウモリも音波もすべて消えます。
  - **見た目・同期：** 本編ハロウィンコウモリ粒子＋フォールバック描写、専用11パーツのオーブ造形、日英名（`Walking Cavern` / `歩く洞窟`）、変異体図鑑ページ、ホスト権威のマルチプレイ同期に対応しています。
- **新変異体「トキシックラバー（Toxic Lover / ハートハガー・ID 54）」を追加：** **FaltineLord** さんの原案をもとに、ハートハガーの第2自然出現変異体を追加しました。
  - **棘の蔓と脈打つ毒腺：** 根本の棘輪、`springLimbs` に追従する茎のトゲ首輪、頭部の棘冠・脈打つ毒腺・蜜胞の専用3Dパーツ（当たり判定なし）を追加しています。
  - **引き寄せない猛毒ガス：** 従来の引き寄せ（`EnemyHeartHuggerGasGuider`）をなくし、触れると短時間スタン（`0.85秒`・免疫 `5.5秒`）＋ガス滞在時間に比例して延びる継続毒（初期 `4.5秒`＋滞在1秒あたり `4.0秒`・最大 `28秒`・毎秒 `2` ダメ）を付与します。毒状態中は専用の緑煙エフェクトと **猛毒状態 / TOXIC POISON** HUD バーが表示されます。
  - **HP満タンでも解毒可能＆開始時の現地限定パック：** **HP満タン時でも** 回復パックおよびスウィフトブルームの緑回復ポーション（`ValuableSmallPotion` の回復オーラ）で毒を治療できます。トキシックラバー出現階の開始時には、トラックと初期部屋を除くランダムな部屋にプレイヤー人数分のスモール回復パックが自動配置されます（購入数統計を減らさず、レベル外やトラック内へ持ち出すと消滅します）。
  - **接近噛みつき＆常時有効な棘ダメージ：** `2.85 m` 以内に近づくと素早く噛みつき（`ChompGasp` `0.55秒` -> `Chomp`）、全身の棘は **スタン中を含め** 掴んだプレイヤーへ初回 `8`＋以降 `0.65秒` ごとに `6` ダメージを与えます。
  - **見た目・同期：** 毒緑発光粒子、専用11パーツのオーブ造形、日英名（`Toxic Lover` / `トキシックラバー`）、変異体図鑑ページ、マルチプレイ同期に対応しています。
- **設定 -> 変異体設定（MUTANTS）・変異体図鑑** を全 **38種** に対応（`[Mutants]` 個別トグル・日英図鑑ページ・3Dオーブプレビュー追加、ボウタイとハートハガーの第1/第2変異体個別無効化に対応）。
- **変異オーブ＆図鑑3Dプレビューの全面刷新：** 全38種の変異オーブで従来の引き伸ばし簡易パーツと共通のホットピンクガラスを廃止し、14種の専用3D造形メッシュ（`orbmotifs.obj`）、変異体ごとの外殻ガラス・内部核・浮遊斑点・フレネル縁取り色の個別着色、金属/黒鉄と加算発光の2トーン質感、掴み時・移動時の物理反応、目玉系モチーフの視線追従を実装しました（`[Visuals] MutantOrbEffects` をオフにするとバニラ見た目へ綺麗に復元されます）。あわせて **変異体図鑑** の3Dオーブプレビューも不透明な球体から半透明のガラス外殻＋内部発光核＋ソフトバックライトへと刷新しています（未発見 `???` はマットな黒シルエットを維持）。

# 2.2.0

- **新変異体「バンシー（Banshee / ローブ・ID 51）」を追加：** **FaltineLord** さんの原案をもとに、ローブの第2自然出現変異体を追加しました。ケルベロスとあわせて全34種から **全36種** になりました。
  - **攻撃せず、死なない：** ローブの攻撃（なぎ払い・詰まり時攻撃・のぞき込み攻撃）をすべて封じています。HPが `30%` を下回るダメージはそこで止まり、`9秒` 間 `2.1倍` の速さで逃げます（逃走中は無敵）。その後HPが全回復し、`16秒` はプレイヤーを無視します。スタンやノックバックは通常どおり効きます。奈落に落ちると跳ね戻り、最後にいた安全な床へ無傷で戻ります。
  - **泣き叫び：** プレイヤーを見つけると `4.2 m` 離れてついて回り、`6.5秒` ごと（うろつき中は `15〜23秒` ごと）に叫びます。叫びは `12.5 m` 以内（壁越しは `55%` に縮小、端でも `40%` は有効）のスタミナを `1.6秒` かけて最大 `42` 奪い、音がこもる効果の中でもはっきり聞こえ、`16 m` 以内のモンスターを呼び寄せます。叫びの届く範囲は広がる霊光の輪で見えます。
  - **まとわりつく霧：** 通った跡に霧（`30秒`、最大 `18` 個）を残します。中ではプレイヤーの移動速度が `62%` になり、視界が暗く色あせて霧のヴェールがかかり、バンシーの叫び以外の音がこもります。スタンさせると霧が晴れます。
  - **最終抽出：** 速度 `1.35倍`、追従距離 `2.6 m`、叫びは `4.2秒` ごと・半径 `15 m`・スタミナ `58` 減少になり、`24 m` 以内のモンスターをプレイヤーの位置へ呼び、霧も長く残ります。`12秒` ごとに一番近いプレイヤーを探しに来ます。
  - **見た目・同期：** ローブの周りを回る7つの霊気、光る口、たなびく霧、専用10パーツのオーブ、日英名（`Banshee` / `バンシー`）、マルチプレイ同期に対応しています。
- **新変異体「ケルベロス（Cerberus / エルサ・ID 52）」を追加：** **FaltineLord** さんの原案をもとに、エルサの第2自然出現変異体を追加しました。
  - **本物はどれ？** `14 m` 以内でプレイヤーを見つけると煙とともに消え、そっくりな3匹の犬になって戻ってきます。3匹はプレイヤーの周りを走り回り、そろって吠えてなでてほしがります。本物には影があり、光る足跡を残し、ちらつきません。偽物には影がなく、ときどきちらつきます。
  - **本物をなでる：** 制限時間 `26秒`（1人増えるごとに `+4秒`、最大 `38秒`）以内に本物を `5` 回なでます（`0.45秒` に1回カウント）。各犬の上に回数とタイマーが表示されます。2回なでるごと、または `9秒` ごとに口笛と煙で3匹の位置が入れ替わります。偽物をつかむと消えて（`3秒` 後に復活）残り時間が `4秒` 減ります。
  - **成功：** 偽物が消え、本物のエルサは満足して去り、`8 m` 以内のプレイヤーのHPが `15` 回復します。その後 `90秒` は再び現れません。
  - **失敗：** 時間切れ、またはどれか1匹でも傷つける（偽物に物を投げ当てるのも含む）と、3匹とも凶暴化します。本物のエルサは通常どおり変身し、偽物は `1秒` の予告のあと1回だけ飛びかかって（`15 m/s`・`30` ダメージ・`1.2秒` 転倒）燃え尽きます。偽物は見た目だけの存在で、オーブを落とさず、敵の数にも数えられません。
  - **見た目・同期：** エルサの姿を写した偽物、煙・きらめき・業火のエフェクト、足跡、犬ごとのなでカウンター、専用9パーツのオーブ、日英名（`Cerberus` / `ケルベロス`）、ホストが判定する偽物なでの同期に対応しています。
- **設定 -> 変異体設定（MUTANTS）** は全36種（`3×12`）になり、新しい2体にもそれぞれ `[Mutants]` の個別設定があります。影縫いやフェンリルをオフにしても、同じ元の敵にバンシーやケルベロスが出現します。
- **新機能「変異体図鑑」：** **設定 -> 変異体設定 -> 変異体図鑑** から開けます（メインメニュー・ロビー・ポーズ画面）。
  - **全36種のページ**を日本語と英語で収録しました。概要・能力・予兆・対策・調査メモに加え、元の敵、タイプ、`1〜5` の脅威度、原案者のクレジットを表示します。
  - **3Dプレビュー：** 各ページでその変異体専用のオーブ造形が回転表示されます。未発見の変異体は黒いシルエットと「？？？」で表示され、手がかりは元の敵だけです。
  - **研究レベル（★☆☆ → ★★★）：** 遭遇すると登録され、概要と能力が分かります。2回遭遇するか、その変異体にやられると予兆と対策が解放されます。倒されるところを見るか、5回遭遇すると調査メモが解放されます。画面に映っていて `24 m` 以内、かつ壁の向こうでないとき、またはダメージを受けたときに遭遇として数えます。
  - **自分の記録：** 遭遇数、討伐を目撃した数、やられた回数、初遭遇・最終遭遇の日時を記録します。進行状況は PC ごとに `BepInEx/config/Matsu.MutantEnemies.bestiary.txt` に保存され、アップデートや設定のリセットでも消えません。
  - **称号と研究度：** 全体の研究度（%）と、「新人調査員」から「変異体博士」までの5段階の称号があります。一覧は図鑑順・脅威度順・研究度順・元の敵順に並べ替えられます。
  - **ゲーム中の通知：** 変異体が登録されたときや研究レベルが上がったときに、右上に通知が出ます。`[Bestiary] Notifications` で通知をオフにでき、`[Bestiary] UnlockAll` で保存データはそのままに全ページを解明済みで表示できます。
- **新機能「階イベント」：** レベル2以降、各階に `25%`（`[FloorEvents] Chance`）の確率でランダムなイベントが起きます。開始時にバナーで告知し、右上にイベント名を表示します。
  - **変異の夜：** 変異率が2倍（最低でも `+15` ポイント）。変異体のオーブの価値が `1.3倍`。
  - **賞金首：** 1体の変異体に金色のマーカーと距離が表示されます。そのオーブの価値が `2倍` になり、討伐すると全員に告知されます。死なないバンシーは賞金首に選ばれません。
  - **擬態の階：** 変異体のオーラが見えなくなります。変異体のオーブの価値が `1.6倍`。
  - **嵐の前の静けさ：** この階には変異体が自然出現しません。その代わり次の階は **嵐** になり、すべての敵が変異し、変異体のオーブの価値が `1.25倍` になります。
  - これまでの5レベルごとの確定抽選も **変異の大潮** として告知するようにしました。イベントはホストの抽選が全員に適用され、`[FloorEvents] Enabled` でランダムイベントをオフにできます。
- **軽量化：** モデルデータを圧縮して DLL を `5.8 MB` から `2.3 MB` に、パッケージのアイコンを `1.4 MB` から `90 KB` にしました。見えていないケルベロスの分身は本物の姿を写さなくなり、バンシーの霧の演出は画面外や霧がないときに処理を省きます。新しい HUD と階イベントの確認も、変化があるときだけ更新します。
- **急なカクつきを減らしました：** スナッチャー（ヒドゥン）は、近くにカートがあると0.4秒ごとに「マップ中の全地点から全納品所までの経路」を計算し直していました。これを、階ごとに1回、少しずつ計算して使い回すようにしました。アブダクター（ウーグリー）は、プレイヤーを掴んだ瞬間に運び先の地図をまとめて作っていました（1フレームで数万回のレイ判定）。これを、徘徊中に少しずつ作るようにし、近くの穴・敵・地点だけを調べるようにしました。ローブの人形は移設の判定を1体ずつ行い、ネクロマンサー・ハートブレイク・デッドアイは毎フレームの新しいリスト作成をやめました。
- **カクつきログ：** 1フレームが `80 ms` を超えたとき、BepInEx のログに「そのうちこのMODが何msで、どの変異体か」を1行書きます（`[Debug] StutterLog`、`StutterThresholdMs`）。まだカクつく場合は、その行を送ってもらえると原因をすぐ特定できます。

# 2.1.3

- **New mutant — Eye-Stalker (Peeper, ID 49):** Added a second natural Peeper mutant inspired by **FaltineLord**, expanding the roster alongside Hercules from 32 to **34** mutants (`3×12` **Settings -> MUTANTS** grid).
  - **Silent stalking & posture-aware vision:** Replaces vanilla Peeper gaze lock and stare/twitch audio loops with silent ceiling observation (`18.0 m` standing / `11.5 m` crouched / `7.5 m` crawling). The **Stalk** meter builds at `8.5%/s` for 1 visible player and accelerates by `+7.0%/s` per additional visible player (up to `36.0%/s`), decays slowly (`-3.5%/s`) after losing sight for `4.0 s`, hides its aura below `60%` Stalk, and gives subtle violet vignette/whisper cues at `>= 65%`. Heavy hits offer counterplay (`>= 20` dmg sheds `-35%` Stalk; `>= 40` cumulative dmg forces relocation).
  - **Sealed extraction ambush:** At `100%` Stalk, Eye-Stalker sounds a brief alert and teleports to a random Extraction Room ceiling (preferring incomplete/empty rooms near the extraction tube), snapping its custom 3D **6-petal obsidian shutter** shut until a player enters or attacks it. It then telegraphs with a floor sigil and vertical tether (`0.75 s`) before unleashing **3** cover-respecting expanding psychic energy waves (`8.5 m` radius, `14.5 m/s`, `1.85 s` interval) that deal `12` damage, tumble players (`1.15 s`), and knock back players, carts, and valuables (interrupted cleanly by stuns) before warping away and resetting Stalk.
  - **Final Extraction climax:** Protected from StartRoom despawn sweeps once all extraction points finish (`allExtractionPointsCompleted`); Stalk auto-fills (`38.0%/s`), Eye-Stalker teleports above the Truck room (or nearest foyer ceiling in open-sky StartRooms), and triggers an intensified **4-wave** crimson-violet ambush.
  - **Custom 3D model, orb & sync:** Sculpted 3-part 3D rig (`SocketRing`, 6 hinged `IrisPetal` shutters, 4 orbiting `FocusLens` prisms), custom 10-piece orb motif, EN/JA localization (`Eye-Stalker` / `アイストーカー`), and full multiplayer RPC sync.
- **New mutant — Hercules (Rugrat, ID 50):** Added a second natural Rugrat mutant inspired by **FaltineLord** (`1.35×` base HP).
  - **Monster-hurling ambush:** Ignores valuables and scans within `15.0 m` for throwable monsters (excluding Peeper, Oogly, Shadow Child, Big Bang, shielded Mindward, hidden Ambush Bug, and Robe echoes), hoists the target overhead with a golden trajectory arc windup, and hurls it ballistically at players (`16` damage + `1.15 s` tumble on hit). Thrown monsters take zero throw/impact damage (except DeathPits), skip mid-air stun, wake up ready to act immediately upon landing, and drop gently to a safe floor spot if Hercules is stunned mid-carry.
  - **Tracking Leap Slam fallback:** When no throwable monster is nearby (`2.2–13.5 m`), deploys a bronze-gold double target floor ring and launches a mid-air tracking leap that crashes down with a `2.85 m` cover-respecting shockwave (`22` damage, `0.95 s` tumble, and prop knockback).
  - **Custom 3D armor, orb & sync:** Sculpted 4-part bronze-gold armor rig (`LaurelCrown`, `TitanPauldron`, `PowerGauntlet`, `HeroBelt`), custom 9-piece orb motif, EN/JA localization (`Hercules` / `ヘラクレス`), and full multiplayer RPC sync.
- **Dual-mutant config isolation fix:** Fixed natural selection fallback mapping for **Gravekeeper** (`Headgrab` slot 2), **Eye-Stalker** (`Peeper` slot 2), and **Hercules** (`Rugrat` slot 2) so disabling only the first mutant of a shared base enemy cleanly rolls the enabled second mutant.

# 2.1.2

- **Orb price multiplier adjustment:** Kept standard mutant orbs at **1.5×** original value (unchanged from 2.1.0) and set **Big Bang**'s raid boss orb multiplier to **2.5×** (replacing 2.1.1's `2.5×` / `4.0×` values).
- Restored the Thunderstore `manifest.json` summary line linking users to the mutant idea submission form (`Send ideas via the README form! 日本語対応・変異体案も募集中！`).

## 日本語

# 2.1.3

- **新変異体「アイストーカー（Eye-Stalker / のぞき魔・ID 49）」を追加：** **FaltineLord** さんの投稿案をベースに、のぞき魔（Peeper）の第2自然出現変異体を追加し、ヘラクレスとあわせて収録変異体を全32種から **全34種** へ拡張しました（**設定 -> 変異体設定（MUTANTS）** は `3×12` グリッドに対応）。
  - **サイレント監視＆姿勢別視界：** 通常の Peeper の強制視線ロックや注視・けいれんループ音を無効化し、天井から静かに監視します（視認距離：立ち `18.0 m` / しゃがみ `11.5 m` / 伏せ `7.5 m`）。見ているプレイヤー人数に応じて **Stalk** ゲージが加速蓄積し（1人 `8.5%/s`・追加1人ごとに `+7.0%/s`・上限 `36.0%/s`、視界外 `4.0秒` 後 `-3.5%/s` 減衰）、`60%` 未満はオーラを隠してステルス化、`65%` 以上で紫の監視ビネットと囁きキューを出します。大ダメージによる対抗策（`20` ダメ以上で `-35%`、`40` 累積ダメで強制的につけ回し先を変更）も備えています。
  - **封印待機＆抽出部屋での奇襲：** **Stalk** が `100%` に達すると短い警報音とともにランダムな抽出部屋（未完了・無人・抽出チューブ付近を優先）の天井へ転移し、専用3Dの **6枚黒曜石シャッター** を閉じてプレイヤーの侵入（または攻撃）まで待機します。発動時は地面の魔法陣と垂直テザー（`0.75秒`）の予告後、遮蔽物で防げる拡張サイキック波動（半径 `8.5 m`・速度 `14.5 m/s`・`1.85秒` 間隔）を **3連発** 放ち、`12` ダメージ＋`1.15秒` 転倒とプレイヤー・カート・貴重品への放射状ノックバックを与えてからゲージをリセットし別場所へ転移します（スタンで即中断）。
  - **最終抽出フェーズ（トラック部屋）追撃：** すべての抽出完了後（`allExtractionPointsCompleted`）はバニラ `EnemyDirector` のスタート部屋デスポーン対象から保護され、視線不要で Stalk を高速自動充填（`38.0%/s`）、トラック部屋（屋外スタート部屋では最寄りの屋内フォワイエ天井）へ転移して真紅紫色の強化 **4連波動** を仕掛けます。
  - **専用3Dモデル・オーブ・マルチ同期：** 造形済み3パーツ立体リグ（`SocketRing`・可動式6枚 `IrisPetal` シャッター・公転する4基の `FocusLens` プリズム）、専用10パーツオーブ造形、日英ローカライズ（`Eye-Stalker` / `アイストーカー`）、全クライアント RPC 同期を実装しました。
- **新変異体「ヘラクレス（Hercules / 赤ん坊・ID 50）」を追加：** **FaltineLord** さんの投稿案をベースに、赤ん坊（Rugrat）の第2自然出現変異体を追加しました（体力 `1.35倍`）。
  - **他モンスター抱え上げ＆放物線投擲：** 貴重品を拾わず周囲（`15.0 m` 以内）の投げられる他モンスターを探して頭上へ担ぎ上げ（のぞき魔・ウーグリー・シャドウチャイルド・ビッグバン・バリア中念結界・隠密状態待ち伏せ虫・影縫い分身などは除外）、黄金色の放物線予告からプレイヤーへ放り投げます（命中 `16` ダメージ＋`1.15秒` 転倒）。投げられた敵は奈落（DeathPit）以外の投擲・衝突ダメージを受けず、空中スタンも無効化され、着地した瞬間にそのまま戦闘を再開します（運搬中にヘラクレスがスタンすると足元へ安全に落下）。
  - **追尾リープスラム：** 周囲に投げられる他モンスターがいない場合（`2.2〜13.5 m`）はブロンズゴールドの二重ターゲットリングを展開して跳躍し、空中追尾しながら着地時に壁・遮蔽物を考慮した衝撃波（半径 `2.85 m`・`22` ダメージ＋`0.95秒` 転倒＋周囲の物も吹き飛ばし）を放ちます。
  - **専用3D防具・オーブ・マルチ同期：** 造形済み4パーツの青銅黄金アーマーリグ（`LaurelCrown`・`TitanPauldron`・`PowerGauntlet`・`HeroBelt`）、専用9パーツオーブ造形、日英ローカライズ（`Hercules` / `ヘラクレス`）、全クライアント RPC 同期を実装しました。
- **第2変異体の設定分離修正：** **墓守（Gravekeeper）**（Headgrab 第2枠）・**アイストーカー（Eye-Stalker）**（Peeper 第2枠）・**ヘラクレス（Hercules）**（Rugrat 第2枠）について、第1変異体側（ネクロマンサー／デスゲイズ／レールガン）だけを無効にした場合に有効な第2変異体へ正しく抽選フォールバックするよう修正しました。

# 2.1.2

- **変異体オーブの価格倍率を見直し：** 通常の変異体オーブの価格倍率を **1.5倍**（2.1.0 以前と同じ値）に戻し、レイドボス「ビッグバン」のオーブ倍率を **2.5倍** へ調整しました（2.1.1 の 2.5倍／4.0倍 から変更）。
- Thunderstore の `manifest.json` 説明文に、README の変異体案募集フォーム案内（`Send ideas via the README form! 日本語対応・変異体案も募集中！`）を戻しました。

# 2.1.1

- **Added Gravekeeper (`墓守`, ID 48), a second Headgrab mutant (`32` total natural mutants):**
  - Uses dedicated stealth AI that actively monitors living players' gaze cones and line of sight, muting its footsteps, stinger, audio, and mutant aura while unrevealed and routing through covered waypoints.
  - Hunts down dropped `EnemyValuable` orbs (`1.65 m` grab reach), carries them to secluded spots away from players (`>= 10 m`), and channels an interruptible `4.5 s` resurrection ritual (`14 s` cooldown) to revive the orb's original fallen enemy (normal enemies return as normal, mutants return as that mutant) with `GravekeeperRisenBuff` (`1.20×` speed for `18 s`, `2.5 s` initial stun immunity). Dealing `>= 25` damage, stunning Gravekeeper, or grabbing the orb back interrupts the carry/ritual.
  - Also uses Phantom Lure sound decoys (`9.5 s` cooldown), Light-Snuff Backstab Ambush (`26` damage when striking from behind within `3.25 m`, `8.0 s` cooldown), and Soul-Smoke Vanish (`6.5 m/s` sprint for `2.4 s`, `10 s` cooldown) when caught at close range, complete with custom 3D spectral hood/lantern/tombstone visuals and orb motif.
- **Reworked Switchblade (Chef, ID 42):**
  - Replaced the conditional environment-hook mechanic with an aggressive Iai duel kit: a red-gold **Iai Draw** tell (`0.62 s`) into a blazing `15.5 m/s` flash-dash slash (`28` damage, `2.4–7.4 m` span), automatic **Wall-Ricochet & Reversal Cut** (`0.38 s` tell, `26` damage) when striking walls/doors or rebounding mid-combo, **Crimson X-Wave** twin slash projectiles (`0.48 s` tell, `11.5 m/s`, `7.2 m` range, `24` damage) alongside a `20` damage `2.85 m` landing whirlwind, **Blade Parry** against light attacks (`<= 30` damage -> `0.50` resistance & rapid riposte, `4.5 s` cooldown), and custom 3D forged cleaver / crest / crescent slash art.
- **Reworked Ringmaster (Clown) final beam barrage (`ClownDeath`):**
  - Completely removed all inward pull forces from its death throes and replaced it with a lethal cover-respecting 5-ray 3-layer rapid laser barrage (`22` damage per hit across up to `14` volleys over its `2.85 s` collapse).
- **Buffed four underperforming mutants:**
  - **Fusebell (Bella):** Up to `6` active cross bombs (`2.6 s` fast / `5.9 s` relay fuses, `34` cross damage, `0.78 s` bell / `0.52 s` chain warnings), aggressive retaliation and post-blast rushes, and sharper fuse-relay zoning.
  - **Railgun (Rugrat):** When unarmed near living players (`<= 13.0 m`), aggressively sprints away (`7.2 m/s`) while scanning within `18.0 m` to scavenge valuables, weapons, carts/vehicles, or **already-detached doors** (intact hinged doors remain untouched).
  - **Rupture (Trudge):** Clamps incoming stuns (`0.55×` duration, max `2.0 s` first / `1.25 s` repeat within `14.0 s`), gains `7.0 s` **Seismic Poise** stun immunity (`0.25` damage resistance) plus a `3.8 m` (`20` damage) **Rebound Shockwave** on stun recovery, and gains `0.30` resistance during leap slams.
  - **Hijacker (Hidden):** **Phantom Cloak** suppresses its mutant aura while unrevealed and not hauling a cart; **Shadow-Slip Counter-Blink** teleports to cover on hurt with `0.60` resistance (`0.75 s`) and flashlight flicker; **Grab-Breakaway Jolt** deals `12` damage (`4.2 m` knockback + instant blink) when grabbed unstunned (`6.5 s` cooldown); snatch damage increased to `25`.
- **HP balance tweak for heavy enemies (`MutantHealthRules`):** Mutants on base enemies with `>= 350` base HP now scale at **1.25×** instead of `1.5×` (lighter enemies remain `1.5×`, and Big Bang keeps its raid formula).
- **Big Bang (Banger) full Dreadnought raid boss remake:**
  - **Playable raid size (`3.4×` scale) & doorway/stair navigation:** Scaled down from `6×` (~3.7 m tall, too wide/tall to pass many rooms) to `3.4×` (~2.09 m tall, ~0.53 m radius) and fitted with step-tolerant slide checks + obstacle smashing so it moves smoothly through standard doorways, corridors, and stairs while keeping its Dreadnought armor rig (crown, ram brow, dorsal reactor with dual spinning core rings, twin mortar pods, jaw guard, mouth plasma core, ember particles, and live uGUI boss HUD).
  - **No longer an unrewarding HP sponge, and can no longer be lifted and killed:** HP is tuned to **750 solo** (`+300` per additional living player) with faster, tighter attack cadences and anti-cheese close-range headbutts/scatter. Mass is locked at **45 kg** (`grabForceNeeded = 999`, `stunMassOverride = false`, `impactHurt = false`) and re-enforced in `FixedUpdate` even while stunned so players cannot pick it up and slam/drop it to death.
  - **Wall-Crash & Exposed Core risk-reward combat:** Gains three escalating phases, super-armor (`0.45` damage resistance) during Phase Shift / Supernova chant, jumpable expanding shockwaves, thermobaric fissure novae, Phase-1 BreachLeap gap-closer, and **Core Exposed (`1.75×` damage taken)** punish windows triggered for `3.5 s` whenever Big Bang crashes into a wall (`75` self-damage + stagger) or overheats after Nova / Supernova (`2.2 s` / `3.2 s`).
- **Higher Mutant Orb rewards:** Increased the mutant orb price multiplier from **1.5×** to **2.5×** for all standard mutants, and gave **Big Bang** a dedicated **4.0×** raid boss orb multiplier.
- **Slight Skullblaster nerf:** Reduced extra health multiplier (`3.85×` -> `3.10×`), beam damage (`65` -> `52`), beam radius (`0.48 m` -> `0.42 m`), snap speed (`12.6` -> `11.0 m/s`), and slightly lengthened windups (`0.65/0.46 s` -> `0.76/0.56 s`) and salvo cooldown (`1.10 s` -> `1.55 s`).
- **Mutant orientation/facing fixes:** Added safe planar facing helpers (`World.SafeLook` / `World.FlatLook`) and fixed edge-case backward/twisted/upended rotations across Ronin, Redline Samurai, Ringmaster, Ambush Bug, Pickpocket, Rupture, Trickster, Silkweaver, Singularity, Broodspitter, Mindward, and Dullahan. Also fixed a 1-frame delay on `RobeHaunt` solo-speed synchronization.
- **Eliminated first-time encounter/death stutter on Threadwraith (Robe) and Singularity (Bowtie):** Prewarmed Threadwraith doll models/audio/shaders on spawn, trimmed `RobePlacement` shortlists & cached room queries, and prewarmed `PonyDeathProjection` assets/reflection/clips on Singularity & Ringmaster spawn. Replaced blind `PrefabRef.Prefab` iteration across `NativeSounds`, `MutationCatalog`, `MutationSelection`, `DeadeyeArt`, `NativeTell`, `BatteryCrystal`, `MeltdownDeathHeads`, `BigBangPopulation`, `NativeElectricVisual`, and legacy helpers with cached targeted lookups.
- **Faster level loading at higher levels:** Removed unconditional per-scene boss/complex warmups and unused desert animatronic scans from scene load, deduplicated procedural shader warmup to once per process, made `FenrirIce` `Physics.ContactModifyEvent` subscription active only while ice tiles exist, and pruned static collections on `sceneUnloaded`.

## 日本語

# 2.1.1

- **新規ヘッドグラブ第2変異体「墓守（Gravekeeper / ID 48）」を追加（自然出現全32種）：**
  - 生存プレイヤーの視界コーンと射線を常に監視して回避する専用ステルスAIを搭載し、未発覚中は足音・出現音・オーラを消して遮蔽物沿いに移動します。
  - 落ちている敵のオーブ（`EnemyValuable`、取得距離 `1.65 m`）を奪ってプレイヤーから離れた場所（`10 m` 以上）へ運び、中断可能な `4.5 秒` の蘇生儀式（CT `14 秒`）で、そのオーブを落とした元の敵（通常敵なら通常敵、変異体ならその変異体）を「`GravekeeperRisenBuff`（`18 秒` 間速度 `1.20 倍`・開始 `2.5 秒` スタン無効）」付きで蘇生させます。運搬・儀式中に `25` 以上のダメージを与える・スタンさせる・オーブを掴み返すと中断できます。
  - 偽の物音で誘導するファントムルアー（CT `9.5 秒`）、ライト明滅付きの背後奇襲バックスタブ（背後 `3.25 m` 以内・`26` ダメージ・CT `8.0 秒`）、近距離で見つかった際のソウル・スモーク逃走（`6.5 m/s` ダッシュ `2.4 秒`）に加え、フード・ランタン・墓石などの専用3D造形と専用オーブを備えています。
- **返し刃（カエルシェフ / ID 42）を全面リワーク：**
  - 柱や扉への依存を廃し、スタイリッシュな居合剣士仕様へ刷新。赤金の納刀構え（`0.62 秒`）からの超高速 **居合フラッシュ斬り**（`15.5 m/s`・`28` ダメージ）、壁や扉への衝突・斬り返しで跳ねる **壁反射＆リバーサル斬り**（予告 `0.38 秒`・`26` ダメージ）、通常着地の回転斬り（`2.85 m`・`20` ダメージ）に加えて飛ぶ **真紅X字斬撃波**（予告 `0.48 秒`・射程 `7.2 m`・`24` ダメージ）、軽攻撃を受け流す **ブレードパリィ**（`30` ダメージ以下を `0.50` 軽減＋即時カウンター）と専用3D鍛造包丁リグを実装しました。
- **座長（ピエロ）の最期ビーム乱射を調整：**
  - 倒される際のビーム乱射から **引き寄せ効果を完全に撤廃** し、代わりに射線遮蔽が効く高密度の5方向3層レーザー乱射（最大 `14` 連射・各ヒット `22` ダメージ）へ作り直しました。
- **弱め・対処されやすかった4体の変異体を大幅強化：**
  - **導火鈴（ベラ）：** 十字爆弾の最大設置数を `6` 個へ増やし（通常導火線 `5.9 秒`／即応 `2.6 秒`・ベル予告 `0.78 秒`・連鎖予告 `0.52 秒`・威力 `34`）、被弾時・爆破後の突進ラッシュを追加しました。
  - **レールガン（赤ん坊）：** 何も持っていない状態でプレイヤーから `13.0 m` 以内に近づかれると爆速（`7.2 m/s`）で逃げ回りながら周囲 `18.0 m` の貴重品・武器・カート/車両・**すでに外れている扉**（まだ蝶番が付いている扉は対象外）を探して回収・武装します。
  - **ラプチャー（トラッジ）：** スタン時間短縮（`0.55 倍`・初回最大 `2.0 秒`／`14 秒` 以内の連続は最大 `1.25 秒`）を追加。スタン復帰時に `7.0 秒` の **耐震ポイズ（スタン無効・被ダメ `0.25` 軽減）** と **リバウンド衝撃波**（`3.8 m`・`20` ダメージ＋吹き飛ばし）を放ち、跳躍叩きつけ中も被ダメ `0.30` 軽減が付きます。
  - **ハイジャッカー（透明人間）：** **ファントム・クローク** により未発覚かつカート運搬中以外は変異オーラを完全消去。掴み誘拐ダメージを `25` へ強化しつつ、被弾時は煙を残して遮蔽物へ瞬間移動する **シャドウ・スリップ反撃ワープ**（`0.60` 軽減・ライト明滅）、非スタン状態で掴まれると電撃ショックで振り払う **グラブ・ブレイクアウェイ**（`4.2 m`・`12` ダメージ＋即座にワープ・CT `6.5 秒`）を獲得しました。
- **元HP 350以上の大型敵の倍率を調整：** 素の体力が `350` 以上の重い敵が変異した場合、従来の `1.5 倍` ではなく **`1.25 倍`** に抑える調整を入れました（`350` 未満は従来どおり `1.5 倍`、ビッグバンはレイドボス専用式）。
- **ビッグバン（ドクロ）レイドボスをドレッドノート仕様へ全面リメイク：**
  - **動ける3.4倍サイズとドア・段差通過の実装：** これまでの6倍サイズ（高さ約3.7mで多くの扉や廊下に引っかかっていた問題）を見直し、**3.4倍**（高さ約2.09m・半径約0.53m）へ再調整。段差・扉枠許容のスライド判定、プロップ/扉破壊、引っかかり時のブリーチ跳躍を加え、ドレッドノート装甲・背面リアクター・迫撃砲・専用ボスHUDの迫力はそのままに標準ドアを問題なく通れるようにしました。
  - **ダラダラ硬いだけのHPを適正化し、持ち上げ即死を完全に禁止：** HPを **ソロ750**（生存者1人追加ごとに+300）へ調整する代わりに攻撃テンポを改善。さらに質量を **45kg** 固定、`grabForceNeeded = 999`、`stunMassOverride = false`、`impactHurt = false` とし、スタン中も含めて `FixedUpdate` で毎ステップ強制維持するため、持ち上げて地面へ叩きつけて倒すことはできなくなりました。
  - **装甲＆炉心露出（弱点1.75倍）の新ギミック：** 3段階フェーズ進行、フェーズ移行・大技中のスーパーアーマー（被ダメ軽減 `0.45`）、ジャンプ回避可能なリング衝撃波、熱圧亀裂ノヴァ、フェーズ1からのブリーチ跳躍、壁激突による **75自爆ダメージ＋3.5秒の炉心露出（被ダメージ1.75倍）** および大技後のオーバーヒート隙を導入しました。
- **変異体オーブの価格倍率を大幅アップ：** 通常の変異体オーブの価格倍率を **1.5倍 -> 2.5倍** に引き上げ、レイドボス「ビッグバン」のオーブは **4.0倍** に設定しました。
- **スカルブラスターをほんの少しだけ弱体化：** 追加体力倍率を `3.85倍 -> 3.10倍`、ビーム威力を `65 -> 52`、ビーム太さを `0.48m -> 0.42m`、移動速度を `12.6 -> 11.0 m/s` に抑え、構え（`0.65/0.46秒 -> 0.76/0.56秒`）と3連射後の隙（`1.10秒 -> 1.55秒`）を少しだけ長くしました。
- **変異体の向き・回転不具合を修正：** 安全な水平基準の回転ヘルパー（`World.SafeLook` / `World.FlatLook`）を導入し、浪人・座長・待ち伏せ虫・ネコババ・ラプチャー・フーリガン・繭織り・特異点・宿り口・念結界・デュラハン等の向きずれや不自然な傾きを修正しました。あわせて影縫い（ローブ）のソロ加速が1フレーム遅れていた問題も修正しています。
- **影縫い（ローブ）人形検知や特異点（ボウタイ）死亡演出の初回ラグ・重さを解消：** 影縫いの出現時事前ウォームアップ・空間候補のキャッシュ短縮と、特異点・座長の死亡投影処理（リフレクション・シェーダー・音声）の出現時事前ロードを実装しました。さらに各種サウンド／カタログ検索で不要な全敵・全アイテムPrefabs走査を廃止しました。
- **高レベル到達時のレベルロード遅延を解消：** シーン読み込みごとの重いボス／複雑シェーダー・砂漠ギミックの一括ウォームアップを撤廃し、シェーダーコンパイルをプロセス初回のみに限定、フェンリル氷の物理接触フックを氷存在時のみに遅延購読化し、シーン切り替え時に静的参照を解放するようにしました。

# 2.1.0

2.1.0 is the release that was being prepared as 2.0.9; with Ambush Bug every base enemy now has a mutant.

- Added **Ambush Bug** (**待ち伏せ虫**, ID 47), an Upscream mutant from an idea by **FaltineLord**. With it, every base enemy in the game now has a mutant. It does not roam: it walks to a hiding place, preferring the ceiling right above a doorway, then a low ceiling or a wall at head height, and turns invisible there. Hidden, it makes a quiet constant twitching noise, dust trickles from where it clings, and its aura is dimmed rather than gone. Come within 6.5 m in its line of sight (3.8 m crouched, 2.6 m crawling; 2 m through anything) and it flickers into view and hisses for 0.55 s, then leaps at you. Landing beside you, the pounce itself hits for 12 damage, then it does the Upscream scream attack once, which keeps you down for 2.6 s (a normal Upscream: 1.5 s) and alerts monsters within 18 m, then it always runs far away and hides somewhere else. If the leap misses it gives a short chase. Grabbing or hurting it in its hiding place makes it spring out at once; stunning it knocks it out of hiding and makes it visible.
- **Two mutants renamed:** Reverb (Huntsman) is now **Ricochet** (**跳弾**), and Statues (Shadow Child), which no longer plays the statue game, is now **Pickpocket** (**ネコババ**). Settings that disabled the old names (in `DisabledMutants`, by English or Japanese name) keep applying to the new ones.
- **Railgun (Rugrat) arms itself in advance, like Hooligan.** While roaming it picks up a nearby loose valuable and patrols carrying it. When it spots you it aims and throws that item right away instead of first searching for something to throw.
- **Fixed Hooligan sometimes stunning itself when throwing.** The item it threw could clip its own body as it left its hands, knocking the Hooligan down for two seconds and sending the item off course.
- **Abductor (Oogly) carries faster and holds on to the end.** Carry speed is up from 6.2 to 8.8 m/s and the sound-hunt approach from 6.8 to 9.0 m/s. A held player who trails behind on a corner or gets knocked is now pulled back in: Abductor eases off until they catch up and only lets go if they stay more than 2.6 m away for 0.8 s (or are torn more than 4.5 m away). It also no longer gives up after a short stall: a blocked route is re-planned up to five times, switching to another drop site when the first one is sealed off, and a tumble that drops for a moment is restored. Stuns, death and real walls between the two still free the player.
- **Three weaker mutants buffed.** **Pickpocket:** a stolen item now loses a quarter of its value (the thief's cut) and its violet pillar lasts 12 s instead of 30. **Singularity:** its yell no longer needs loose loot to hurt you: the core (2.4 m) burns a player the pull drags in (6 damage every 0.6 s), and the release bursts outward, hurting (15) and flinging anyone within 4.5 m. **Hijacker:** a snatched player takes 15 damage and is dropped beside another monster far away, which comes to investigate; with no other monster around it still drops them at a random safe spot.
- Added **Dullahan** (**デュラハン**, ID 46), a Headman mutant from an idea by **FaltineLord**. Four of the game's own Sunstone Valley animatronic heads (a miner, a cowboy and two performers, borrowed from the game's level props while it runs; original mascot heads stand in if they cannot be found) circle the Headman and each one watches outward, giving it 360-degree sight: standing in view of any head for about 0.6 s (1.2 s crouched, 2 s crawling; 9 m, 5.5 m and 3 m range) starts the native chase, and a head that has spotted you turns its eyes onto you first. Cover blocks each head like a normal eye. In a chase it fires the heads one at a time: the head swings out, its eyes heat up, it chatters and an orange aim line shows the shot for 0.6 s, then it flies in a straight line (14 damage and a 1.4 s tumble on a hit; side-step after it launches). Heads also stun and hurt other enemies they hit and knock loose objects aside. Missed heads clatter to the floor; once all four are out it has no 360-degree sight until they fly back about 2.4 s later. Stunning it drops every head to the floor until it recovers.
- **Threadwraith (Robe) nerf and clearer rules.** At most 2 shadows can exist at once, from any source. A chase now needs about 20 s (was 10 s) to build a shadow, and a smoke puff plus an unravel sound warn about 5 s ahead. Stunning the Robe no longer builds a shadow: it snaps every shadow away and resets the charge. Killing the Robe makes its dolls fall apart, so a doll can no longer bring a killed Robe straight back. Shadows last 12 s (chase) / 15 s (doll) instead of 18 / 23 s and move at native speed. The Robe is 1.35× fast (was 1.5×) only while it has no shadows out. Armed dolls now turn a glowing face toward the nearest player in range; standing in that glare for 1.1 s (was 0.45 s) triggers a swap, at most once every 6 s (was 1.4 s), and a used doll rearms after 10 s (was 7 s).
- **Pickpocket (formerly Statues, Shadow Child) fully reworked into a loot thief that only moves while unwatched.** The knocks, the turn and the tendril grab are gone. It picks a valuable (expensive items and cart cargo first) and blinks toward it in short steps, but only while no living player is looking at it; looked at, it freezes and the native tentacle attack never starts. From far away it reappears out of sight a few metres from the item. Once within 9 m the targeted valuable glows violet and it giggles with each blink. Reaching the item unseen, it pulls it out of any hands and both vanish to a far room; the item loses a quarter of its value (2.1.0) and gets a violet light and pillar for 12 s (or until someone picks it up). Stared at for 7 s straight, it gives up and teleports away. Stunning it makes it drop its plan. It never damages or grabs players.
- **Ricochet (formerly Reverb, Huntsman) simplified to its ricochet shot.** Shots still bounce up to 10 times with the same 0.8 s warning, but the bounce-path line is drawn 1.5× thicker. Noise mines are no longer dropped, and moving an object marked by an echo pin no longer makes noise.
- **Rupture (Trudge) encounter stutter fixed.** A forward strike plans up to ~145 floor tiles and a landing slam up to 190, but only 112 floor / 56 wall segments were pooled, so the first real attacks built the rest (three GameObjects each) mid-fight. The pools now top up to 240 / 96 a few segments per frame after spawn. Tile glow is only re-uploaded when it changes, and the per-frame LINQ and closure allocations in its wave logic are gone.
- **Fenrir (Elsa) ice is actually slippery now.** Its trail used to be a single 0.84 m tile wide, so players crossed it in a fraction of a second. It now freezes a strip three tiles wide (about 2.5 m). Player grip on ice drops to 7% of normal (was 14%), and the slide carries on for 0.45 s after leaving the ice. Ice meshes are rebuilt at most about 12 times a second with tiles bucketed in one pass, instead of rescanning every tile for each changed chunk while Elsa walks.
- **Wrangler (Pony) reworked: rodeo lasso and tripwires.** It now throws three lassos instead of a six-cable fan, with a 10 m reach. A caught player tumbles and is dragged for 2.8 s while the Pony gallops away from their teammates, then is flung (8 damage on the catch, 12 on the fling). Teammates free them by hitting the Pony or cutting the rope with a melee weapon. Ceiling casts keep the old short pull. While roaming, the Pony also strings shin-height cables wall to wall across corridors (up to 14 per Pony, 48 per level). Walking into one snaps it: the player tumbles and takes 5 damage, and the Pony answers with a crack and sprints straight at them for 6 s (about twice its chase speed), throwing its lasso as soon as they are in reach. Jump over a cable, or cut it with a melee weapon. All wires share one mesh, have no colliders, and are checked with plain maths ten times a second.
- **Switchblade (Chef) is a real threat in the open.** Before, it only did something special when a pillar, table edge or open door was on your escape route, so most of the time it was the plain Chef. Now every normal jump ends in a landing spin: an orange ring warns for 0.55 s, then both cleavers sweep a 2.5 m circle for 18 damage (cover blocks it, and stunning the Chef cancels it; at most every 3.2 s). The pivot slash now deals 28 damage (was 22) and can be used again after 2.5 s (was 3.5 s). Its fairness check no longer drops the hit for players with high ping.
- **Rupture (Trudge) hits no longer go missing.** Only the host checked the wave, using its delayed copy of other players, and the hit then had to travel back over the network; a client whose wave had already finished ignored it. Each player's own game now checks them against the wave too, and a hit reported by the host always counts.
- **Ronin (Reaper) can no longer start or keep its dash while the native Reaper is spawning, leaving, despawning or looking under furniture.** Taking over its movement and animation during those native animations is the most likely cause of reports of an invisible Reaper. This is a likely fix that has not been confirmed in game.
- **Ringmaster (Clown) performance.** Same behavior with much less work per frame: its collision mask is resolved once instead of allocating on every chain/beam trace, its muzzle position is resolved once per frame/physics step, still chains no longer rebuild their mesh every frame (up to 1,900 vertices each) or re-trace every frame, and trap/wall-anchor checks no longer use LINQ.
- **Wrangler (Pony) follow-up fixes.** A rider's own tumble hit box no longer cuts the lasso it is tied to, which ended most rodeos after a split second. Riders released early stand up quickly instead of lying down for the full tumble. Tripwires now stay strung when the Pony is stunned, despawns or respawns (they are removed when it dies).
- **Necromancer disguises no longer freeze while carrying some valuables.** Valuables with a collider on the default layer read as a wall right in front of the disguise, so the delivery stalled.
- **Less stutter across all mutants.** Every `LayerMask.GetMask` call in mutant code (dozens, several of them inside per-frame physics queries) is resolved once and cached, including the stock phys-grab mask. In singleplayer, looking up a missing object (a sold or destroyed cart/valuable, a Ricochet echo pin on a destroyed prop) no longer scans every physics object in the scene each frame. Enemy state names are cached instead of allocating a new string per mutant per frame.

## 日本語

2.1.0は2.0.9として準備していた版です。待ち伏せ虫の追加で、すべての敵に変異体がそろいました。

- **FaltineLord** さんの原案をもとに、アップスクリームの変異体「**待ち伏せ虫（Ambush Bug）**」（ID 47）を追加しました。これでゲーム内のすべての敵に変異体がそろいました。うろつかずに隠れ場所へ向かい、ドアの真上の天井を最優先に、低い天井や頭の高さの壁に張り付いて透明になります。隠れている間も小さなカサカサ音が鳴り続け、張り付いた場所からほこりが落ち、オーラも消えずに薄く残ります。視線の通る6.5m以内（しゃがみ3.8m・伏せ2.6m、2m以内は壁越しでも）に近づくと、0.55秒ちらつきながら姿を現してシャーッと鳴き、そのあと飛びかかってきます。着地した時点で12ダメージを与え、続けてアップスクリームの叫び攻撃を1回行います。この叫びで倒れている時間は2.6秒（通常のアップスクリームは1.5秒）と長く、18m以内の敵も呼び寄せます。そのあと必ず遠くへ逃げて別の場所に隠れます。飛びかかりが外れると少しだけ追いかけてきます。隠れているところをつかんだり攻撃したりするとすぐ飛び出し、スタンさせると隠れ場所から落ちて姿が見えるようになります。
- **2体の名前を変えました。** リバーブ（狩人）は「**跳弾（Ricochet）**」に、だるまさん遊びをしなくなっただるまさん（シャドウチャイルド）は「**ネコババ（Pickpocket）**」になりました。旧名（英語・日本語）で `DisabledMutants` に入れていた無効化設定は新しい名前にもそのまま効きます。
- **レールガン（赤ん坊）がフーリガンと同じように先に貴重品を持つようになりました。** うろついている間に近くの貴重品を拾って持ち歩き、見つかるとまず投げる物を探すことなく、持っている物をすぐ狙って投げてきます。
- **フーリガンが投げた瞬間に自分をスタンさせることがある不具合を修正しました。** 手から離れた物が自分の体に当たり、2秒間倒れたうえに狙いもそれていました。
- **アブダクター（ウーグリー）が速くなり、最後まで運び切るようにしました。** 運搬速度を 6.2 → 8.8 m/s、物音を追う速度を 6.8 → 9.0 m/s に上げました。角や衝撃で運ばれている人が遅れても、追いつくまで速度を落として引き戻します。2.6 m 以上離れた状態が 0.8 秒続くか、4.5 m 以上引き離された場合だけ手放します。道がふさがったときは最大5回ルートを引き直し、目的地が閉ざされていれば別の降ろし先に切り替えます。転倒状態が一瞬途切れても戻すようにしました。スタン・撃破・2人の間の壁では、これまでどおり解放されます。
- **弱めだった3体を強化しました。** **ネコババ：**盗まれた貴重品は価値が4分の1減り（盗人の取り分）、紫の柱が出ている時間は30秒から12秒になりました。**特異点：**叫びで散らかった物がなくてもダメージを与えるようになりました。中心（2.4m）まで引き寄せられたプレイヤーは0.6秒ごとに6ダメージを受け、叫びの終わりには外向きの衝撃波が出て、4.5m以内のプレイヤーに15ダメージを与えて吹き飛ばします。**ハイジャッカー：**さらわれたプレイヤーは15ダメージを受け、遠くにいる別の敵のすぐそばに落とされます（その敵は様子を見に来ます）。ほかに敵がいなければ、これまでどおり安全なランダムの場所に落とされます。
- **FaltineLord** さんの原案をもとに、ヘッドマンの変異体「**デュラハン（Dullahan）**」（ID 46）を追加しました。ゲーム本編のサンストーンバレーにいるアニマトロニクスの頭4つ（鉱夫・カウボーイ・女性パフォーマー2種。ゲーム内のステージ小道具から実行時に借りて表示し、見つからない場合はオリジナル造形の頭で代用）がヘッドマンの周りを回り、それぞれ外側を見張るため死角がありません。どれかの頭に約0.6秒（しゃがみ1.2秒・伏せ2秒、距離は9m・5.5m・3m）見られると本編の追跡が始まり、見つけた頭は先に目をこちらへ向けます。遮蔽物は通常の目と同じく各頭の視線をさえぎります。追跡中は頭を1つずつ撃ち出します。頭が前へ出て目が赤熱し、カタカタ鳴り、橙色の照準線で0.6秒予告したあと一直線に飛びます（命中で14ダメージ＋1.4秒転倒。発射を見てから横へよければ当たりません）。頭は当たった他の敵もスタンさせ、置いてある物も弾き飛ばします。外れた頭は床に転がり、4つすべて撃ち終えると約2.4秒後に戻ってくるまで死角なしの視界は失われます。スタンさせると頭はすべて床に落ち、回復まで戻りません。
- **影縫い（ローブ）を弱体化し、ルールを分かりやすくしました。** 分身は出し方を問わず同時に最大2体です。追跡で分身を出すには約20秒（従来10秒）かかり、約5秒前に煙と糸がほどける音で予告します。スタンでは分身が溜まらなくなり、逆にすべての分身が消えて溜まった力もリセットされます。ローブを倒すと人形が崩れるため、倒したローブが人形からすぐ復活することはなくなりました。分身の持続は12秒（追跡）／15秒（人形）（従来18／23秒）で、速さは通常どおりです。ローブ本体の加速は1.35倍（従来1.5倍）で、分身がいないときだけ有効です。作動中の人形は近くの人へ光る顔を向け、その視線に1.1秒（従来0.45秒）留まると入れ替わりが起きます。入れ替わりは最短6秒（従来1.4秒）ごと、使われた人形の再作動は10秒（従来7秒）です。
- **ネコババ（旧だるまさん、シャドウチャイルド）を「見ていない間だけ動く貴重品泥棒」に全面リワークしました。** ノック・振り返り・触手の掴みは廃止しました。貴重品（高価な物やカートの中身を優先）を1つ選び、誰にも見られていない間だけ短い瞬間移動で近づきます。見られている間は止まり、本編の触手攻撃も始めません。遠くからは貴重品の数メートル先の見えない場所へ現れます。9m以内に近づくと狙った貴重品が紫に光り、移動のたびにくすくす笑います。見られずにたどり着くと、手に持たれていても奪い取って遠くの部屋へ一緒に消えます。貴重品の価値は4分の1減り（2.1.0）、12秒間（誰かが拾うまで）紫の光と柱で場所が示されます。7秒見つめ続けると諦めてテレポートで去ります。スタンさせると計画を中断します。プレイヤーへのダメージや掴みはありません。
- **跳弾（旧リバーブ、狩人）を反射弾に絞りました。** 反射は従来どおり最大10回、予告も0.8秒のままで、反射経路の線を1.5倍の太さにしました。音響地雷は置かなくなり、反響ピンの付いた物を動かしても音は出なくなりました。
- **ラプチャー（トラッジ）の遭遇時のカクつきを修正しました。** 正面攻撃は最大約145枚、着地の衝撃波は最大190枚の床タイルを使うのに、事前に用意していたのは床112・壁56個だけで、最初の攻撃中に不足分（1個につきオブジェクト3つ）をその場で生成していました。出現後に1フレーム数個ずつ床240・壁96個まで補充するようにしました。あわせてタイルの発光は変化したときだけ更新し、毎フレームのLINQやクロージャ割り当てもなくしました。
- **フェンリル（エルサ）の氷がちゃんと滑るようにしました。** これまで氷の跡は幅0.84mの1マス分しかなく、一瞬で渡り切ってしまうためほとんど滑りませんでした。幅3マス（約2.5m）の帯で凍らせるようにし、氷の上での踏ん張りを通常の7%（従来14%）に下げ、氷から出ても0.45秒は滑り続けるようにしました。あわせて、エルサが歩くたびに全タイルを走査していた氷メッシュの再生成を、1回の走査で済ませ毎秒約12回までに抑えました。
- **ラングラー（ポニー）を作り直しました：ロデオ投げ縄とケーブル罠。** 6本のケーブルの扇状発射をやめ、射程10mの投げ縄3本にしました。捕まったプレイヤーは転倒し、ポニーが仲間から離れる方向へ駆ける間2.8秒引きずられ、最後に投げ飛ばされます（捕獲8、投げ12ダメージ）。仲間がポニーを攻撃するか、近接武器で縄を切れば解放されます。天井からの投げ縄は従来どおり短く引き寄せるだけです。さらに徘徊中、通路の壁から壁へすねの高さのケーブルを張ります（ポニー1体につき最大14本、1レベル最大48本）。引っ掛かるとケーブルが切れ、転倒して5ダメージを受けます。ポニーは鞭の音で応え、6秒間（追跡時の約2倍の速さで）その人へ一直線に駆けつけ、届いた瞬間に投げ縄を投げます。ジャンプで越えるか、近接武器で切ってください。ケーブルはすべて1つのメッシュを共有し、当たり判定のオブジェクトは持たず、毎秒10回の簡単な計算だけで判定します。
- **返し刃（カエルシェフ）を広い場所でも脅威にしました。** これまでは逃げ道に柱やテーブルの縁、開いた扉があるときしか特別な行動をせず、ほとんど普通のシェフでした。通常の跳びかかりの着地で必ず回転斬りをするようにしました。橙色の輪で0.55秒予告したあと、半径2.5mを両方の包丁で薙ぎ払い18ダメージです（遮蔽物があれば当たらず、スタンさせると中止、最短3.2秒ごと）。支点を使う斬り返しは28ダメージ（従来22）、再使用は2.5秒（従来3.5秒）にしました。通信の遅いプレイヤーに当たりが無効になる判定も緩めました。
- **ラプチャー（トラッジ）の攻撃が当たらないことがある問題を修正しました。** 判定はホストだけが行い、ホスト側では他プレイヤーの位置が遅れて見えるうえ、当たりの通知も通信で戻ってくる必要がありました。さらに手元で衝撃波が終わっていると通知が無視されていました。各プレイヤーのゲームでも自分の当たりを判定するようにし、ホストからの当たり通知は必ず反映するようにしました。
- **浪人（カカシ）は、本編の出現・退場・消滅・家具の下をのぞく動作の最中に突進を始めたり続けたりしなくなりました。** これらの本編アニメーション中に移動とアニメーションを乗っ取ることが、カカシが透明になるという報告のいちばん有力な原因です。有力な修正ですが、ゲーム内では確認できていません。
- **座長（ピエロ）を軽量化しました。** 動きはそのままです。鎖やビームの判定のたびに発生していたレイヤーマスクの割り当てをなくし、発射口の位置計算を1フレーム（物理更新）に1回へまとめ、静止している鎖のメッシュ再生成（1本最大1,900頂点）と毎フレームの再判定をやめ、トラバサミや壁アンカーの判定からLINQを除きました。
- **ラングラー（ポニー）の追加修正。** 引きずられている人自身の転倒用当たり判定が投げ縄を切ってしまい、ロデオがほぼ一瞬で終わっていた問題を修正しました。途中で解放された人はすぐ起き上がります。ケーブル罠はポニーがスタン・消滅・再出現しても残り、倒されたときに消えます。
- **ネクロマンサーの偽者が一部の貴重品を運ぶ途中で止まる問題を修正しました。** 当たり判定が通常レイヤーにある貴重品を、目の前の壁と誤認して運搬が止まっていました。
- **全変異体のカクつきを減らしました。** 変異体コード内の `LayerMask.GetMask`（毎フレームの物理判定内のものを含む数十か所）を初回だけ計算して使い回すようにしました。シングルプレイで、売却・破壊されたカートや貴重品、壊れた物に付いた跳弾の反響ピンなど、存在しない物体を探すたびに全物理オブジェクトを毎フレーム検索していた処理をなくしました。敵の状態名も、毎フレーム新しい文字列を作らずキャッシュするようにしました。

## 2.0.8

- Added **Broodspitter** (**宿り口**, ID 44), a second natural mutation for Spewer inspired by **FaltineLord**: a larger (1.38x), bile-tinted, brood-sac-covered Spewer with 2x mutant health (195 HP base) and 2.4x mass (min 2.2) that drips live McJannek larvae along its path (`6.2s` roam / `4.0s` hunt), vomits extra larvae during both free idle pukes and face-attached pukes, and infects latched players with pulsing host pustules so they continue shedding live larvae every `3.2s` for `16s` after detach.
- Added **Mindward** (**念結界**, ID 45), a reworked Mentalist mutant inspired by **FaltineLord**: maintains a constant geodesic psychic force field (`1.65m`) that blocks grabs and deflects bullets, melee hits, explosions, and thrown props with zero non-pit damage while still taking knockback impulse so players can push it into pits. When charging/casting its telekinesis attack, the barrier expands with the gravity field (`4.32m` + floor boundary ring): players caught inside the expanded dome can grab and damage Mindward normally, while players/shots/grabs outside still cannot affect anything inside. Stunning Mindward shatters the shield completely.
- Reworked & buffed **Quackback** (**鳴き返し**, ID 39, Apex Predator mutant inspired by **FaltineLord**): boosted total health to `2.25x` (`338 HP`), added active follow-cadence quacking (`3.8s` normal / `2.4s` when sprinting or near bystanders/carts) so shockwaves fire reliably while walking instead of only during rare idle breaks, widened monster alerts (`16m` normal quacks, `22.5m` sprint alarms, `20m` predator roars), upgraded 3-ring shockwaves (`9.5m`) that strongly launch bystanders (`4.0–11.2 m/s` + `0.80s` close-range tumble) and shove loose valuables/carts out of position while keeping the followed player exempt during follow mode, and added indiscriminate **Predator Rage Shockwaves** (`8.5m` burst on transform + `6.8m` pulses every `2.6s`) during Apex Predator chases.
- Added multi-mutant species selection (`MutationCatalog.Matches` & `MutationSelection`) so Spewer preserves its standard single species mutation probability while splitting naturally between `Skullblaster` and `Broodspitter`, respects per-mutant disabling individually or together, awards distinct orbs (`Broodspitter` and `Mindward` motifs), and expanded the House Edge wheel to 29 mutants.
- Added a built-in in-game **Settings -> MUTANTS** (`変異体設定`) toggle panel (accessible from the Main Menu, Lobby, and Pause Settings with zero external dependencies, localized EN/JP mutant & base-enemy labels, aura color swatches, and `ALL ON` / `ALL OFF` bulk controls), backed by 29 individual `[Mutants]` `true/false` config entries (`REPOConfig` & `r2modman` Config Editor compatible) kept in live two-way sync with `[Mutation] DisabledMutants` and live-published in lobbies when changed by the host.

## 日本語

- **FaltineLord** さんの原案をもとに、スピューワーの第2変異体「**宿り口（Broodspitter）**」（28体目）を追加しました。大型化（1.38倍）・通常変異比2倍の体力（基準195 HP）・重質量（2.4倍）に加え、背中や顎に脈動する幼虫嚢胞を持ち、巡回・追跡中に本物のマクジャネック幼虫を落とし、嘔吐攻撃や張り付き嘔吐でも幼虫を吐き出します。さらに顔面へ張り付かれたプレイヤーは専用嚢胞による感染状態になり、離脱後も16秒間にわたって3.2秒ごとに幼虫を落とし続けます。
- **FaltineLord** さんの原案をもとに、メンタリストの変異体「**念結界（Mindward）**」（29体目）を追加しました。普段は周囲に常時バリア（`1.65m`）を張り、掴み・銃弾・近接武器・爆発・投擲物を弾き返して奈落以外のダメージとスタンを無効化しつつ、物理ノックバックだけは受けるため奈落へ押し落とせます。念力攻撃（チャージ・浮遊・叩きつけ）に入るとバリアが床リング付きで攻撃範囲全体（`4.32m`）へ拡大し、結界の内側にいるプレイヤーだけは本体や内部への掴み・攻撃が通るようになります（結界の外側からは本体も内部のプレイヤー・貴重品も干渉不可）。スタンさせると結界が砕けて消滅します。
- アヒルの変異体「**鳴き返し（Quackback）**」（原案：**FaltineLord** さん）を他の2.0変異体並みの脅威度へ大幅強化・改修しました。総合体力を `2.25倍`（338 HP）へ引き上げ、待機アニメ依存だった鳴き声を追従中の能動周期発動（通常3.8秒／ダッシュや周囲にカート・仲間がいれば2.4秒）へ刷新して歩行中も確実に9.5mの3重ソニック衝撃波を放つようにしました。モンスター呼び寄せ範囲も通常16m／警報22.5mへ拡大し、非追従プレイヤーへの吹き飛ばし強化＋近距離転倒（`3.6m`以内）と貴重品・カートの押し出し効果を追加。さらに捕食者形態（変身後の追跡中）には免除なしの赤色怒号衝撃波（変身時8.5m／以後2.6秒ごとに6.8m・周囲20m警戒）を放つようになりました。
- 同一の敵種に複数の通常変異体を登録できる仕組み（`MutationCatalog.Matches` / `MutationSelection`）を導入し、スピューワーの通常変異確率を維持したまま「スカルブラスター」と「宿り口」へ均等分岐・個別無効化・専用変異オーブ（「宿り口」「念結界」）・ハウスエッジの29枠ルーレットに対応しました。
- 外部MOD不要のゲーム内UI「**設定 -> 変異体設定（MUTANTS）**」を追加しました（メインメニュー・ロビー・ESCポーズ画面から利用でき、日本語/英語の変異体名・元の敵名・オーラ色・`ALL ON` / `ALL OFF` 一括ボタンを表示）。あわせて `[Mutants]` セクションの個別29項目（`true/false`）を追加して `[Mutation] DisabledMutants` とリアルタイム双方向同期（`REPOConfig` や `r2modman` の Config Editor からも操作可能）し、ロビー内でホストが変更するとルームへ即座に反映されます。

## 2.0.7

- Added Skullblaster (Spewer mutant, 27th mutant): a 1.48x sculpted cyber-skull with 3.85x mutant health (375 HP base), 4x heavy mass (min 3.2) and medium grab resistance. Its rewritten AI fires a 3-shot angle-snapped flanking plasma salvo (65 beam damage + knockback, 22m range) with feathered volumetric laser VFX, official R.E.P.O. laser/charge audio cues, and level-load asset/shader/pool/audio prewarming.
- Fixed an orb flood when a mutant (seen with the Huntsman mutant and a shotgun) died while another mod such as REPOConomyPlus raised the enemy orb limit: repeated native despawn calls now drop at most one orb per death.
- Specialized Abductor (Oogly mutant) into a fast, accurate transporter with much lower wrestle damage: reduced per-hit damage below vanilla (`4 -> 1`), boosted carry speed (`3.5 -> 6.2 m/s`), sound-hunt speed (`6.8 m/s`) and dive acceleration (`1.35x`), tightened grip physics and waypoint lookahead/wall-sliding around corners, and improved drop accuracy at enemies, pit brinks and distant rooms with controlled release damping.

## 日本語

- スピューワー変異体「**スカルブラスター**」（27体目）を追加しました：専用造形の巨大頭蓋骨モデル（1.48倍サイズ、体力倍率3.85倍＝基準375 HP、重量4倍・最低質量3.2、中量級つかみ耐性）を備え、横へ回り込みながら予告つきのプラズマレーザーを3連射（各65ダメージ＋ノックバック、射程22m）します。公式R.E.P.O.の効果音・持続ループ音およびステージ読込時のモデル／シェーダー／プール／音声プリウォームにも対応しています。
- REPOConomyPlus 等で敵オーブ上限が引き上げられた環境で、ハントマン変異体（ショットガン討伐時など）に `Despawn()` が複数回走ってオーブが大量発生する不具合を修正しました（1回の死亡につき最大1個、リスポーン分の上限は維持）。
- ウーグリー変異体（アブダクター）を低ダメージ・高速・高精度の運搬特化に改修しました。拘束中の打撃ダメージをバニラより小さく抑え（`4 -> 1`）、運搬速度（`3.5 -> 6.2 m/s`）・物音追跡速度（`6.8 m/s`）・急降下加速（`1.35倍`）を引き上げ、角抜けの先読み＆壁沿いスライド操舵、移動する敵への追従（`0.35秒`周期）、奈落の縁や目的地へのピンポイント減速落下を強化しました。

## 2.0.6

- Fixed Necromancer disguises sometimes inheriting the red hurt/death flash or empty red health bar when copying a dead or recently hit player.
- Fixed a brief hitch on Rupture's (Trudge mutant) first attack by prewarming its wave meshes, shader, dust particles and audio cues, and pooling wave segments.
- Fixed Ringmaster traps/chains, Threadwraith dolls, Silkweaver webs/cocoons, Switchblade slash glints, and legacy procedural effects losing cached meshes or materials (or throwing `MissingReferenceException`) after `Resources.UnloadUnusedAssets()` between levels.
- Prewarmed all remaining mutant OBJ/procedural models, materials, shaders, and Power Leech crystal textures, and cached Big Bang's HUD font so first encounters and crystal drops do not stall the frame or leak textures.
- Reduced per-frame/per-tick GC allocations and scene scans in Fenrir, Railgun, Power Leech, Necromancer, and weapon target checks, and hardened audio/event cleanup on enemy teardown.

## 日本語

- ネクロマンサーの偽者が、死亡時や被弾直後のプレイヤーをコピーした際に赤くなった見た目（被弾オーバーレイや0HP表示）を引き継いでしまうことがある不具合を修正しました。
- トラッジ変異体（ラプチャー）の初回攻撃時に少しカクつく現象を修正しました（モデル・シェーダー・土煙・効果音の事前読み込みと波動オブジェクトのプール化）。
- ステージ遷移時の未使用アセット解放（`UnloadUnusedAssets`）によって、座長のトラバサミ／鎖、影縫いの人形、繭織りの巣／繭、返し刃の斬撃エフェクトなどの共有メッシュやマテリアルが破棄され、2ステージ目以降に透明化や例外が発生する不具合を修正しました。
- 全変異体のモデル・マテリアル・シェーダーおよびパワーリーチの結晶テクスチャの事前キャッシュ化、ビッグバンHUDフォントの共有化を行い、初回攻撃・出現時のフレーム引っかかりとテクスチャリークを解消しました。
- フェンリル・レールガン・パワーリーチ・ネクロマンサー等の物理判定やオブジェクト探索の毎フレーム割り当てを削減し、破棄時のループ音・イベント解除漏れを修正しました。

## 2.0.5

- Made the Headgrab mutant's (Necromancer) fake player AI smarter. Disguises now explore rooms on their own, look around, open closed doors, and handle valuables and obstacles more naturally instead of standing idle behind a player.

## 日本語

- ヘッドグラバー変異体（ネクロマンサー）の偽プレイヤーAIを賢くしました。プレイヤーの後ろで棒立ちせず、自分で部屋を見回って探索したり、閉まったドアを開けたり、貴重品や障害物をより自然に扱うようになりました。

## 2.0.4

- Fixed Fenrir leaving no ice on real level floors. It measured its footing 0.4 m above the floor, so the trail never started.
- Abductor no longer pulls a player's camera or plays its "spotted" shriek through walls. A sound heard through cover starts a quiet approach. The camera pull still applies once Abductor can see you.
- Abductor no longer gives up partway through long carries. Its clearance check treated walls and door frames it was already brushing, and the held player's own body, as obstacles ahead, so it braked to a stop and let go.
- Necromancer disguises now finish loading valuables into the cart. They used to get stuck holding one. Their own Necromancer's body, the item in their hands, or the cart handle could pin them in place, and items let go while still swinging could miss the basket. Disguises now pass through their Necromancer and the item they carry. They lift the item in from where they stop and let go once it is still over the basket. They drop it after 15 seconds if it still won't go in.

## 日本語

- フェンリルが実際のステージで氷を残さない不具合を修正。足元を床より0.4m上で判定していたため、氷が出ていませんでした。
- アブダクターが壁越しに視点を引き寄せたり、発見の叫び声を上げたりしないようにしました。壁の向こうの物音には静かに近づきます。姿が見えたときの視点の引き寄せは従来どおりです。
- アブダクターが長い距離を運ぶ途中で手放してしまう不具合を修正。すでに触れている壁や扉の枠、運んでいるプレイヤー自身を前方の障害物と判定して止まっていました。
- ネクロマンサーの偽者が、貴重品を持ったままカートに入れられず止まってしまう不具合を修正。自分のネクロマンサーの体、手に持った品物、カートの持ち手に引っかかって動けなくなったり、揺れている品物を手放してカゴの外に落としたりしていました。偽者は自分のネクロマンサーと運んでいる品物をすり抜け、止まった位置から持ち上げて入れ、品物がカゴの上で止まってから手放すようにしました。15秒入れられなければ手放します。

## 2.0.3

- Normal mutation chance now starts at 5% on level 1 and rises by 5 percentage points per displayed level, up to 50%. `ChancePerLevel` defaults to 0.05 and `MaxChance` defaults to 0.5.
- Every fifth level gives guaranteed rolls by default. The six-body limit and disabled-mutant list also apply on surge levels.

## 日本語

- 通常の変異率はレベル1で5%、表示レベルごとに5ポイント上がり、最大50%になります。`ChancePerLevel` の初期値は0.05、`MaxChance` は0.5です。
- 初期設定では5の倍数のレベルは確定抽選です。確定抽選でも1フロア6体の上限と除外設定が適用されます。

## 2.0.2

- Added Quackback, an Apex Predator mutant with quack shockwaves and an alarm that draws enemies to a followed player's last sprint spot. Quack shockwave idea by FaltineLord.
- Added Fusebell, a Bella mutant with its own pursuit AI, directional timed charges, bell-triggered ignition, and a ram after the chain finishes. Walls and gaps cut off the marked blast lanes.
- Added Statues, a Shadow Child that knocks three times near your route. After it turns, a single tendril catches the most mobile visible target. You can brake the cart, break sight or throw a decoy.
- Added Switchblade. The Chef hooks one of its own cleavers into nearby scenery and swings around it with the other. Pushing the open door it grabbed redirects the slash. A wall collision stuns the Chef for 2.1 seconds.
- Power Leech drains within 5m by default and shares a 10-point-per-second budget across one player's tools. Orange warnings mark its locked shock path 1.7 seconds ahead of time. Shocks deal 25 HP within 9m and require a warning on the target's client.
- Boomday Boy warns before throws and throws at least four seconds apart. Contact balloons deal 32 damage. Death balloons warn for 1.25 seconds, then detonate in sequence. Eight death grenades keep their directions and detonate in four waves.
- Walls block Boomday explosions, and each player gets a short recovery window between damage from its blasts.
- Updated the config to list current settings. Renamed `Redline` and `MeltdownCrew` to `Ronin` and `BlastCrew`, and removed retired options.
- Increased the default normal mutation chance by 25%. It rises by 3.125 percentage points per displayed level, capped at 31.25%.

## 日本語

- アヒルの変異体「鳴き返し」を追加。鳴き声で衝撃波を放ち、追従相手がダッシュすると予告後にその地点へ敵を呼びます。鳴き声と衝撃波の原案はFaltineLordさんです。
- ベラの変異体「導火鈴」を追加。専用AIで進路に時限式の爆弾を置き、ベルで起爆を早め、誘爆後に突進します。十字型の爆風は壁や床の途切れで止まります。
- シャドウチャイルドの変異体「だるまさん」を追加。通り道の壁を3回ノックして振り返り、最も動いた相手を触手で捕まえます。カートの惰性を止める、遮蔽物に隠れる、物を投げて誘うといった対処ができます。
- カエルシェフの変異体「返し刃」を追加。柱や開いた扉に片方の包丁を刺し、金属音の0.7秒後に反対の刃で斬り返します。扉を押して軌道を変え、壁にぶつけると2.1秒スタンします。
- パワーリーチの吸電は標準5m、電池を複数持っていても1人あたり毎秒10ポイント。橙色の射線と予告が出た1.7秒後に電撃を放ちます。射程9m、ダメージ25。対象の画面に予告が届いた場合に当たります。
- 爆誕ボーイは予告してから投げ、投擲間隔は最短4秒。接触風船は32ダメージ。討伐後は1.25秒の予告から順に風船が爆発し、8個のグレネードは4回に分かれて爆発します。
- 爆誕ボーイの爆風は壁で遮れます。被弾直後の短い間は、同種の爆発ダメージの重複を抑えます。
- 廃止済みの設定項目を整理し、`Redline` と `MeltdownCrew` を現行名の `Ronin` と `BlastCrew` に変更しました。
- 通常レベルの変異率を1.25倍にしました。初期値は表示レベル×3.125%、上限31.25%です。

## 2.0.1

- Natural spawns and the House Edge wheel now use the 22 mutants rebuilt or updated in 2.0.
- Removed Poltergeist, Alpha, Belladonna, Flambé, Resonance, Contagion, Chatterjaw, and Parallax from both pools.
- Disabled Wesley's Enemies integration and its six roulette slots.

## 日本語

- 通常出現とハウスエッジのルーレットを、2.0で作り直した・改修した22種類に統一。
- ポルターガイスト、アルファ、ベラドンナ、フランベ、レゾナンス、コンテイジョン、チャタージョー、パララックスを出現対象から除外。
- Wesley’s Enemies連携と追加の6枠を無効化。

## 2.0.0

- Rebuilt 19 mutants, including Silkweaver, Ringmaster, Threadwraith, and the solo Big Bang raid boss. Kept a 30-variant built-in roster and six optional Wesley variants.
- Updated attack AI, windups, models, and sounds. Added visual effects for each mutant orb and standardized ordinary mutant health and orb prices at 1.5× the native values.
- Added English and Japanese display support, startup build identification, and lobby logging for player builds. Reused identical room settings to reduce per-frame allocations.
- Added an idea form for new mutants. It is separate from the bug and feedback form, and both are linked near the top of the README.
- Silkweaver's head cocoons stay wrapped until broken. Its floor webs remain after it dies.
- Back up the previous Mutant Enemies configuration and restore defaults on the first launch after an update.

### 日本語

- 19種類を作り直し、攻撃AI・予告・見た目・音を更新。通常30種類とWesley向けの追加6種類を収録。
- 変異体固有のオーブ演出、日本語表示、起動ログでのビルド照合を追加。毎フレームの同期設定の割り当てを削減。
- 繭織りの頭の繭は破壊するまで継続。クモの巣は討伐後も残る。
- 変異体案の専用フォームをREADMEへ追加。更新時は旧設定をバックアップしてから初期化する。
