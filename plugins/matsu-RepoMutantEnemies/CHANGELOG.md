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
