### @explicitHints true
# エージェント・インベーダー

```python
pos(0, 0, 0)
mobs.spawn(FIREWORKS_ROCKET, agent.get_position())
blocks.place()
blocks.test_for_block(GRASS, pos(0, 0, 0))
positions.add(pos(0, 0, 0), pos(0, 0, 0))
pos(0, 0, 0)
loops.pause(100)
agent.move(FORWARD, 5)
agent.get_position()
gameplay.title(mobs.target(NEAREST_PLAYER), "おめでとう！", "クリアです！")
mobs.target(NEAREST_PLAYER)
player.say("HI")
if True:
    pass
else:
    pass
elif:
    pass
while True:
    pass
```

## 手順1

**課題1：ゲームの操作**
操作用のブロックは、**青が左、赤が右** です。あなたが立った色に合わせて、エージェントを動かしましょう。決まった場所にブロックがあるか調べるには、`blocks.test_for_block()` を使います。`BLOCK_NAME` は調べたいブロックの定数名に置きかえます。

```python
blocks.test_for_block(BLOCK_NAME, pos(0, 0, 0))
```

### ~ tutorialhint

`while` の条件を **True** にすると、ずっとくり返します。コード画面に最初からあるコードは残したまま、必要な処理を足しましょう。

## 手順2

**課題2：発射の仕組み／パート1**
上にある金ブロックをねらう関数を作りましょう。`mobs.spawn()` で **FIREWORKS_ROCKET**（ロケット花火）を出し、当たった金ブロックを **AIR**（空気）に置きかえて消します。`agent.get_position()` でエージェントの位置を調べ、`positions.add()` でそこからの距離を足すと、ねらう場所を求められます。

```python
positions.add(agent.get_position(), pos(0, 0, 0))
```
## 手順3

**パート2：** `elif` の条件を足して、2段目の金ブロックもねらえるようにしましょう。

## 手順4

**課題3：点数を数える**
金ブロックに当たるたびに、変数 **score** に **1** を足しましょう。`while` の条件を変えて、**score が15以下** の間だけくり返すようにします。`gameplay.title()` で、ゲームの開始と終了のメッセージも表示しましょう。関数の中から共通の変数 **score** を変えるには、次の宣言を使います。

```
global score
```

### ~ tutorialhint

**<=** は「以下」です。`score <= 15` は「scoreが15以下」という意味です。

```template
// ここから下に、自分の関数を書こう
// 関数2を定義しよう｜課題 2 パート 1
// global scoreで共通の変数scoreを使おう｜課題 3
// ifで、エージェントの2ブロック上を調べよう｜課題 2 パート 1
// エージェントの場所にロケット花火を出そう｜課題 2 パート 1
// 100ミリ秒（0.1秒）待とう｜課題 2 パート 1
// エージェントの2ブロック上を空気にしよう｜課題 2 パート 1
// 変数scoreに1を足そう｜課題 3
// elifで、エージェントの3ブロック上を調べよう｜課題 2 パート 2
// エージェントの場所にロケット花火を出そう｜課題 2 パート 2
// 100ミリ秒（0.1秒）待とう｜課題 2 パート 2
// エージェントの3ブロック上を空気にしよう｜課題 2 パート 2
// 変数scoreに1を足そう｜課題 3
// 下の関数で何をするか、コメントを書こう｜課題 1
// 関数を定義しよう｜課題 1
// ifで空色のコンクリートを調べよう｜課題 1
// エージェントを右へ動かそう｜課題 1
// elifで赤のコンクリートを調べよう｜課題 1
// エージェントを左へ動かそう｜課題 1
// ここから下の案内を、自分のコードに置きかえよう
score = 0
// gameplay.titleで開始のメッセージを表示しよう｜課題 3
// scoreが15以下の間だけくり返す条件に変えよう｜課題 3
// Trueを条件にしたwhileのくり返しを書こう｜課題 1
// 関数を呼び出そう｜課題 1
// 関数2を呼び出そう｜課題 2 パート 1
// gameplay.titleで終了のメッセージを表示しよう｜課題 3
// エージェントの場所に雷を落とそう｜課題 3
if score > 15
player.execute("scoreboard players set @p score 15")
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
