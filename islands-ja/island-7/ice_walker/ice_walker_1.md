### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0
### @explicitHints true

# 氷の道を作ろう

```customts
const LAKE_WATER = 9
```

## はじめに @showdialog

次の流れにそって、Pythonのプログラムを作ろう。

Minecraftには大きな湖や海があるね。次のように動くプログラムを作ろう。

- ずっとくりかえす。
- プレイヤーの足もとのまわりを、`LAKE_WATER`（湖の水）から `ICE`（氷）に変える。

> **処理の流れ**
>
> 1. ずっとくりかえす
> 2. 足もとのまわりの湖の水を氷に変える
> 3. くりかえしの先頭へ戻る


## 氷の道を作ろう

> **処理の流れ**
>
> 1. ずっとくりかえす
> 2. 足もとのまわりの湖の水を氷に変える
> 3. くりかえしの先頭へ戻る

真下だけでなく、まわりも氷にしてね。
`||positions:pos||` で、自分から見た位置を指定しよう。

**足もとを囲むように氷を作ろう。範囲の両端の座標に -1 と 1 を使います。replace に渡す2つの座標を変えてね。詳しくはヒントを見よう。**

### ~ tutorialhint
**こつ**
- replace に渡す順番は、新しいブロック `ICE`、置き換える前のブロック `LAKE_WATER` です。
- 座標に迷ったら、下の図を見てね。
> 座標は `(x, y, z)` の順です。足もとの範囲は `pos(-1, -1, -1)` から `pos(1, -1, 1)` で指定できます。

**はじめのコード**
```python
def on_forever():
    # ここにコードを書こう
    pass
loops.forever(on_forever)
```



```ghost
def on_forever():
    blocks.replace(ICE,
        blocks.block_by_id(LAKE_WATER),
        pos_camera(-1, -1, -1),
        pos_camera(1, -1, 1))
loops.forever(on_forever)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
