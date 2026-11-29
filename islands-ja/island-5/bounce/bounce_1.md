### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# ジャンプ

```customts
namespace blocks {
    /**
    * 指定した場所の下に、そのブロックがあるか調べます。
    */
    //% block="ブロック %block が %pos の下にある"
    //% block.defl=SLIME_BLOCK
    export function isUnder(block: Block, pos: Position): boolean {
        for (let y = 0; y < 10; y++) {
            const yPos = pos.getValue(Axis.Y) - y
            const checkPos = world(pos.getValue(Axis.X), yPos, pos.getValue(Axis.Z))
            if (blocks.testForBlock(block, checkPos)){
                return true
            }
        }
        return false
    }
}
```

## 望遠鏡を完成させよう @showdialog

望遠鏡が組み上がったよ。最後にビーコンを取りつける必要があります。ジャンプして上まで届けられるかな？

はねるたびに少し高く飛べるよう、「浮遊」の効果を使ってみよう！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-5/bounce/cover.jpg)

## ステップ1

まず、はねたときに動く `on_player_bounced()` という関数を作ろう。

**`on_player_bounced()` という関数を作ってね。**

```python
def on_player_bounced():
    # あとでここにコードを書こう
    pass
```

## ステップ2

関数が呼ばれたときの場所を調べよう。変数 `loc` に ``||player:player.position()||`` を入れます。

```python
def on_player_bounced():
    loc = player.position()
```

## ステップ3

スライムブロックではねたときだけ助けたいので、``||blocks:blocks.is_under()||`` を使おう。1つ目に `SLIME_BLOCK` のようなブロックの種類、2つ目に調べる場所を渡します。

**変数 `block_under` を作り、``||blocks:blocks.is_under(SLIME_BLOCK, loc)||`` の結果を入れよう。**

```python
def on_player_bounced():
    loc = player.position()
    block_under = blocks.is_under(SLIME_BLOCK, loc)
```

## ステップ4

次は ``||logic:if||`` で、`block_under` が `True` か調べよう。

**`block_under` が `True` のときに動く ``||logic:if||`` を作ろう。**

```python
def on_player_bounced():
    loc = player.position()
    block_under = blocks.is_under(SLIME_BLOCK, loc)
    if block_under == True:
        # 次のステップでここにコードを加えます
```

## ステップ5

条件に合うとき、浮遊の効果をつける相手を変数 `target` に入れよう。

``||mobs:mobs.target(NEAREST_PLAYER)||`` で、いちばん近いプレイヤー（自分）を選べます。

**変数 `target` に ``||mobs:mobs.target(NEAREST_PLAYER)||`` を入れよう。**

```python
def on_player_bounced():
    loc = player.position()
    block_under = blocks.is_under(SLIME_BLOCK, loc)
    if block_under == True:
        target = mobs.target(NEAREST_PLAYER)
```

## ステップ6

相手が決まったら、``||mobs:mobs.apply_effect()||`` で効果をつけよう。

渡す値は4つです。効果の `LEVITATION`（浮遊）、相手の `target`、続く時間の `1` 秒、そして効果の強さです。

**条件が `True` のときに ``||mobs:mobs.apply_effect()||`` を実行するようにしよう。**

```python
def on_player_bounced():
    loc = player.position()
    block_under = blocks.is_under(SLIME_BLOCK, loc)
    if block_under == True:
        target = mobs.target(NEAREST_PLAYER)
        mobs.apply_effect(LEVITATION, target, 1, 10)
```

## ステップ7

最後に、はねたときに関数を呼ぶ設定をしよう。``||player:player.on_travelled()||`` に、移動方法の `BOUNCE` と関数の名前を渡します。

**関数の外側、コードの最後に ``||player:player.on_travelled(BOUNCE, on_player_bounced)||`` を加えよう。**

## ビーコンを置こう！

コードができたね。動かして、アンテナまで登り、ビーコンを置いてみよう！

*うまく登れないときは、`LEVITATION` の時間や強さを変えてみてね。*

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-5/bounce/bounce_path.jpg)

*上の写真の道順で、はねて進んでみよう。*

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
