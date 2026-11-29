# 命令とブロックの日本語ヘルプ

コード画面で困ったら、このページを使ってね。命令名は英語のまま入力します。かっこの中には、方向・数・場所などを入れます。

## 最初の操作

1. ワールドで **C** キーを押して、コード画面を開きます。
2. 上の課題を読み、必要なら「ヒント」を開きます。
3. コードを書いたら実行ボタンを押し、ワールドで動きを見ます。
4. やり直すときは案内役に話しかけ、**「もう一度やってみる」** を選びます。

Pythonの行の先頭を右へずらすことを「字下げ（インデント）」といいます。`for`、`while`、`if`、`def` の中の処理は、字下げして書きます。`#` で始まる行は、人が読むためのコメントです。

## エージェントを動かす

| 命令 | できること | 例 |
|---|---|---|
| `agent.move(方向, 数)` | 向きを変えずに移動する | `agent.move(FORWARD, 3)`：前へ3ブロック |
| `agent.turn(向き)` | 左か右へ90度向く | `agent.turn(LEFT_TURN)`：左を向く |
| `agent.place(方向)` | 選んでいる持ち物を置く | `agent.place(DOWN)`：下に置く |
| `agent.destroy(方向)` | 隣のブロックをこわす | `agent.destroy(FORWARD)`：前をこわす |
| `agent.till(方向)` | 土や草ブロックを耕す | `agent.till(LEFT)`：左を耕す |
| `agent.collect_all()` | 近くに落ちている物をすべて拾う | ブロックをこわしたあとに使う |
| `agent.drop_all(方向)` | 持ち物をすべて落とす | `agent.drop_all(RIGHT)`：右へ落とす |
| `agent.set_slot(番号)` | 次に使う持ち物を選ぶ | `agent.set_slot(2)`：2番目を選ぶ |
| `agent.get_position()` | エージェントの位置を調べる | 位置に高さを足すと、頭の上の場所を求められる |

持ち物の番号は **1〜27** です。リストの番号（0から）とは違うので、気をつけてね。

| 方向の名前 | 意味 |
|---|---|
| `FORWARD` / `BACK` | エージェントの前 / 後ろ |
| `LEFT` / `RIGHT` | エージェントの左 / 右 |
| `UP` / `DOWN` | 上 / 下 |
| `LEFT_TURN` / `RIGHT_TURN` | 左を向く / 右を向く |

## まわりを調べる

`agent.detect(AgentDetection.BLOCK, LEFT)` は、「左にブロックがある？」と調べる命令です。あるときは **True**、ないときは **False** になります。

レッドストーンを調べたいときは、`AgentDetection.REDSTONE` を使います。

`agent.inspect(AgentInspection.BLOCK, DOWN)` は、下にあるブロックの種類を調べます。たとえば、次のように使います。

```python
if agent.inspect(AgentInspection.BLOCK, DOWN) == GRASS:
    player.say("下は草ブロックです")
```

`DIRECTION` や `BLOCK_TYPE` は、ヒントで使う仮の名前です。`DOWN` や `STONE` など、実際の方向・ブロック名に置きかえます。

## ブロック・生き物・場所

| 命令 | 意味 |
|---|---|
| `blocks.place(GRASS, pos(0, 0, 0))` | 自分の足もとの位置に草ブロックを置く |
| `blocks.test_for_block(GRASS, pos(0, -1, 0))` | 自分の1ブロック下が草ブロックか調べる |
| `blocks.block_with_data(ブロック, データ値)` | 階段の向きなどのデータを指定する |
| `mobs.spawn(動物, 場所)` | 指定した場所に動物などを出す |
| `pos(x, y, z)` | 自分から見た位置を表す |
| `world(x, y, z)` | ワールドの中で決まった座標を表す |
| `positions.add(位置1, 位置2)` | 2つの位置のx、y、zをそれぞれ足す |

表の「ブロック」「動物」「場所」は説明用のことばです。コードでは、定数名や変数名に置きかえてね。

**xは東西、yは上下、zは南北** です。プラスは東・上・南、マイナスは西・下・北を表します。たとえば `pos(0, 2, 0)` は、自分の足もとより2ブロック上です。

| 教材で使う定数 | 日本語 |
|---|---|
| `GRASS` / `GRASS_BLOCK` | 草ブロック（使える名前を入力候補で確かめます） |
| `STONE` / `AIR` | 石 / 空気 |
| `PUMPKIN` / `MELON_BLOCK` | カボチャ / スイカ |
| `REDSTONE_BLOCK` | レッドストーンブロック |
| `LIGHT_BLUE_CONCRETE` / `RED_CONCRETE` | 空色のコンクリート / 赤色のコンクリート |
| `BLUE_GLAZED_TERRACOTTA` / `PINK_GLAZED_TERRACOTTA` | 青色の彩釉テラコッタ / 桃色の彩釉テラコッタ |
| `FIREWORKS_ROCKET` | ロケット花火 |

## 表示と待ち時間

- `player.say("こんにちは")`：チャットに文字を表示します。
- `player.say(1 + 1)`：計算の答えを表示します。計算式は引用符で囲みません。
- `loops.pause(2000)`：2秒待ちます。1000ミリ秒が1秒です。
- `gameplay.title(mobs.target(NEAREST_PLAYER), "おめでとう！", "クリアです")`：近くのプレイヤーに見出しと小見出しを表示します。
- `player.execute("...")`：Minecraftのコマンドを動かします。教材の判定用コマンドは、そのまま使います。

## くり返しと条件

```python
for i in range(3):
    agent.move(FORWARD, 1)
```

この例では、前へ1ブロック進む動きを3回くり返します。

`while 条件:` は、条件が成り立つ間くり返します。`while True:` は、ずっとくり返します。止めたいときは停止ボタンを押します。

`if` は「もし」、`elif` は「そうでなく、もし」、`else` は「どれにも当てはまらなければ」という意味です。

| 記号・ことば | 意味 |
|---|---|
| `=` | 値を入れる |
| `==` | 同じか調べる |
| `<` / `>` | より小さい / より大きい |
| `<=` / `>=` | 以下 / 以上 |
| `and` | 両方とも成り立つ |
| `not` | 成り立たない |
| `and not` | 前は成り立ち、後ろは成り立たない |
| `+= 1` / `-= 1` | 1増やす / 1減らす |
| `+` / `-` / `*` / `/` | たす / ひく / かける / わる |

## 変数とリスト

変数は、値に名前をつけて覚えておく仕組みです。`apple = 10` は、`apple` という名前で10を覚えます。

リストは、いくつかの値を順番に並べたものです。番号は **0から** 始まります。

```python
fruits = ["apple", "melon", "berries"]
player.say(fruits[0])
```

表示されるのは、最初の `apple` です。

| 書き方 | できること |
|---|---|
| `リスト[番号]` | その番号の値を取り出す |
| `リスト[番号] = 値` | その番号の値を変える |
| `リスト.append(値)` | 末尾に値を足す |
| `リスト.pop(番号)` | その番号の項目を取りのぞく |
| `リスト.sort()` | ABC順などに並べる |
| `リスト.reverse()` | 順番を逆にする |

リストから項目を取りのぞくと、その後ろの項目の番号が一つずつ前にずれます。

## 関数

関数は、いくつかの動きに名前をつけて、まとめたものです。

```python
# 前へ進んで、近くの物を拾います。
def move_and_collect():
    agent.move(FORWARD, 1)
    agent.collect_all()

move_and_collect()
```

`def` で関数を作り、`move_and_collect()` で呼び出します。関数の中から共通の変数 `score` を変えるときは、関数の最初に `global score` と書きます。

## うまく動かないとき

- かっこ `()`、引用符 `""`、カンマ `,`、コロン `:`、ドット `.` がそろっているか見てみましょう。
- `for`、`while`、`if`、`def` の行の末尾にコロンがあるか確かめます。
- 内側の処理を字下げし、同じまとまりの行をそろえます。
- `My_list` と `my_list` のように、大文字と小文字が違うと別の名前になります。
- 引用符で囲まれた練習用コードは、課題の指示に合わせて外側の引用符を外します。
- チャットに表示された英単語は、問題の判定に使うことがあります。名前のつづりは変えずに使いましょう。

## ブロック入門で使う命令

| 命令 | 使い方 |
|---|---|
| `player.on_chat("1", 関数名)` | チャットで `1` と入力すると、その関数を動かします。ブロックでは「チャットで〜と入力したとき」を使います。 |
| `agent.set_item(OAK_PLANKS, 64, 1)` | スロット1にオークの板材を64個用意します。 |
| `agent.get_item_count(1)` | スロット1に何個あるか調べます。 |
| `agent.collect_all()` | 近くに落ちているアイテムを集めます。 |
| `agent.till(DOWN)` | 下の土を耕します。 |
| `agent.place(DOWN)` | 選んでいる持ち物を下に置きます。種なら、耕した土に植えられます。 |

「くりかえし」の中に、別の「くりかえし」を入れることを **入れ子** といいます。たとえば、1辺を作る処理を4回くりかえすと、四角い囲いを作れます。

## Pythonの島で使う命令

| 命令 | 使い方 |
|---|---|
| `agent.teleport(world(0, 64, 0), NORTH)` | 指定した座標へ動かし、北を向かせます。 |
| `agent.get_position()` | エージェントの今いる座標を調べます。 |
| `player.position()` | 自分の今いるワールド座標を調べます。 |
| `位置.get_value(Axis.Y)` | 座標から高さだけを取り出します。 |
| `player.on_travelled(WALK, 関数名)` | 歩くたびに、その関数を動かします。`BOUNCE` なら、はねたときです。 |
| `mobs.apply_effect(LEVITATION, mobs.target(NEAREST_PLAYER), 1, 1)` | いちばん近いプレイヤーに、1秒間、強さ1の浮遊をつけます。 |
| `blocks.replace(ICE, LAKE_WATER, pos(-1, -1, -1), pos(1, -1, 1))` | 足もとのまわりの湖の水を、氷に変えます。 |

次の特別な関数は、対応する課題の中だけで使えます。

| 課題 | 関数と意味 |
|---|---|
| 島2・農場 | `agent.approve()` は小麦として認める、`agent.reject()` はニンジンを取り除く。 |
| 島2・森 | `agent.is_nest()` は巣があるか調べる、`agent.harvest()` は木材を集める、`agent.next_location()` は次の枝へ進む。 |
| 島2・鉱山 | `agent.check_ground_unstable()` は危険なら `True`、安全なら `False`。危険なら `agent.alert()` で知らせる。 |
| 島2・かじ屋 | `blacksmith.purity(FORWARD)` で純度を調べ、`accept()` で使える印、`deny()` で使えない印をつける。 |
| 島3・図書館 | `agent.check_book_on_shelf(FORWARD)` で本を探し、`agent.mark_book(FORWARD)` で棚に印をつける。 |
| 島4・農場 | `agent.check_flower(DOWN)` で花の種類を調べる。 |
| 島4・鉱山 | `agent.check_ore(FORWARD)` で鉱石を調べ、`agent.mark_diamond()` か `agent.mark_bin()` で印をつける。 |
| 島5・塔 | `agent.draw_square(3)` で幅3の正方形を作る。`build_tower()` は自分で作る関数。 |
| 島5・信号 | `decode(info)` を自分で作り、a→1、b→2、c→3、d→4、それ以外→0を返す。 |
| 島5・配線 | `positions.correct_location(loc)` で置く場所を調整し、`agent.place_wire(DOWN)` で線を置く。 |
| 島6・化石 | `agent.is_fossil_below()` で化石を探し、座標のリストを `scientist.check(coordinates)` に渡す。 |
| 島6・植物 | `scientist.get_hydration(block)` は水分、`get_nutrition(block)` は栄養、`get_strength(block)` は丈夫さ。結果のリストを `scientist.submit(...)` に渡す。 |
| 島6・ロケット | `agent.accept()` で使える印、`agent.deny()` で修理の印をつける。 |
| 島6・滑走路 | `runway.get_runway_design()` で設計図を取り出し、`agent.return_agent()` で左端へ戻す。 |

## よく使うPythonの書き方

- `=` は値を入れる、`==` は同じか調べる記号です。
- `if` は条件に合うとき、`elif` は別の条件に合うとき、`else` はどれにも合わないときの処理です。
- `for i in range(3):` は、iを0、1、2と変えて3回くりかえします。最後の3は含みません。
- `while 条件:` は、条件が正しい間くりかえします。条件が変わらないと止まらないので、移動や数の更新を忘れずに。
- `def 名前():` は関数を作る書き方です。中の行は空白4つで右へずらします。
- `items = []` は空のリスト、`items.append(値)` は最後に追加、`値 in items` はリストにあるかの確認です。

赤い下線が出たら、大文字・小文字、かっこ、コロン、行のはじめの空白を見直してね。課題には、直すためにわざと未完成にしてあるコードもあります。

## 宇宙探検で使う命令と考え方

| 命令 | 使い方 |
|---|---|
| `agent.collect(GOLD_BLOCK)` | 近くに落ちている金ブロックを拾います。先にこわしてから使おう。 |
| `agent.transfer(1, 1, 2)` | 持ち物を1個、スロット1から2へ移します。 |
| `agent.inspect(AgentInspection.BLOCK, DOWN)` | 下にあるブロックの種類を調べます。石や氷などを見分けられます。 |
| `agent.detect(AgentDetection.BLOCK, FORWARD)` | 前にブロックがあるか調べます。種類ではなく、ある・ないを確かめます。 |

「ではない」は条件を反対にします。「または」はどちらか一方でも合えば正しい条件です。「条件が成り立つ間くりかえす」で道を進み、目印のブロックを見つけたら止まるコードを作れます。

レッスン3は、用意されたコードのまちがいを直す課題です。レッスン5は、動きを考えてからコードを選ぶ課題です。1回だけ試す場面では、実行前に進む方向や条件をよく読んでね。
