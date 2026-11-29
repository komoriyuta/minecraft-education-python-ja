### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

```customts
agent.teleport(world(935,150,627), WEST)
```

# 橋
```template

while(== AIR) {
    agent.move()
}

player.say("端まで来たよ")
```

## while を使ってみよう @showdialog

島3では `||loops:for||` を学んだね。この島では、もう1つのくりかえし `||loops:while||` を使おう。何回くりかえすかわからないときにも使えるよ。



`||loops:while||` の例を見てみよう。

```python

while condition_1 == condition_2:

    player.say("condition_1 と condition_2 は同じです")

```

このコードは、条件が成り立つ **間ずっと** 動きます。`||logic:if||` と同じように条件を書き、くりかえしを続けるか決めます。

## 霧の向こうへ橋をかけよう @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-4/bridge/blind.jpg)


**鉱山の責任者**：「*霧の向こうへ橋をかけて、何があるか調べてくれるかな？*」

まず while を使い、別の島に着いたか確かめながら進むようにしよう。
前のブロックが `AIR`（空気）なら、`||loops:while||` の中で前へ進めます。
島に着くと、前は `AIR` ではなくなるので止まれます。

## ステップ1
`||loops:while||` の条件に `||agent:agent.inspect||` を使おう。

前（`FORWARD`）のブロックが空気か調べるように、`||agent:agent.inspect||` を入れて while を完成させよう。

```python-ignore
while (agent.inspect(AgentInspection.BLOCK, FORWARD) == AIR):
    agent.move()
```

## ステップ2

次は `||agent:agent.move||` を変え、毎回 `FORWARD` に1ブロックずつ進むようにしよう。

```python
while (agent.inspect(AgentInspection.BLOCK, FORWARD) == AIR):
    agent.move(FORWARD 1)
```


## 霧の向こうへ橋をかけよう @showdialog

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-4/bridge/blind.jpg)

**鉱山の責任者**：「*スロット1に **石** を入れておいたよ。下に置いて橋を作り、前が空気でなくなるところまで進めるかな？*」


## ステップ3
くりかえして進めるようになったら、下にブロックを置いて橋をつなごう。

`||agent:agent.set_slot||` で持ち物を選び、`||agent:agent.place||` で置けるよ。

笛でエージェントを呼び戻せば、完成したコードを最初から試せます。

**スロット1の石を `DOWN`（下）に置こう。橋ができたら、向こうの島を調べてね！**


```python
agent.set_slot(slot_id)
agent.place(DIRECTION)
```

- `slot_id`：選びたい持ち物のスロット番号です。ここからブロックを置きます。

- `DIRECTION`：ブロックを置く方向です。FORWARD（前）、BACK（後ろ）、LEFT（左）、RIGHT（右）、UP（上）、DOWN（下）が使えます。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
