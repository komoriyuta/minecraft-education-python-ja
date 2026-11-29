### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 工場
飛行船を直そう


## 船体を直そう @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-4/factory/cover.jpg)

飛行船工場で、新しい船の修理を手伝おう。エージェントで穴をふさいでね！


まずこの画面を閉じて、飛行船の中にいるエージェントを探そう。

## ステップ1
見つけたら前に1ブロック進め、最初の穴の上へ動かそう。

**エージェントを前へ動かすコードを書こう。**

```python
agent.move(FORWARD, 1)
```

## ステップ2
次は下へ進み、ドックの底に落ちたブロックを拾おう。

下が空気の間だけ、while で下へ進むようにします。

**`||loops:while||` と `||agent:agent.inspect||` を使い、`DOWN` が `AIR` でなくなるまで下へ進もう。**

```python
while agent.inspect(AgentInspection.BLOCK, DOWN) == AIR:
    agent.move(DOWN, 1)
```


## ステップ3
底に着いたら、こわれて落ちたブロックを集められるよ。飛行船の下の見学通路から、落ちている場所を見られます。
集める命令は `||agent:agent.collect_all()||` だよ。

**エージェントの近くのアイテムを全部集める処理を加えよう。**

```python
agent.collect_all()
```


## エージェントの位置を調べよう @showdialog
修理に使うブロックを拾えたね。置き直す場所までエージェントを戻そう。
工場の人によると、修理する高さは `y = 157` です。
エージェントの座標は、次の命令で調べられます。
```python
agent.get_position()
```
その座標から `y` の値を取り出すには、次のように書きます。
```python
agent.get_position().get_value(Axis.Y)
```

## ステップ4
`||loops:while||`、`||agent:agent.get_position()||`、`||positions:.get_value(Axis.Y)||` を使い、y座標が `157` になるまで `||agent:agent.move(UP, 1)||` で上へ進もう。


```python
while agent.get_position().get_value(Axis.Y) != 157:
    agent.move(UP, 1)
```

## ブロックを置こう @showdialog
正しい高さに戻れたね。`||agent:agent.set_slot||` と `||agent:agent.place||` で、拾ったブロックを置こう。

使い方をおさらいしよう。

```python
agent.set_slot(SLOT_NUMBER)
agent.place(DIRECTION)
```

- `SLOT_NUMBER`：置くブロックが入っているスロットの番号です。

- `DIRECTION`：置く方向です。FORWARD（前）、BACK（後ろ）、LEFT（左）、RIGHT（右）、UP（上）、DOWN（下）が使えます。

## ステップ5
`||agent:agent.set_slot||` と `||agent:agent.place||` を使い、スロット `1` のブロックを `DOWN` に置こう。


```python
agent.set_slot(1)
agent.place(DOWN)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
