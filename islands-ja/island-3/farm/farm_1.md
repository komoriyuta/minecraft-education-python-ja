### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 農場

```ghost
agent.place(DOWN)
agent.destroy(FORWARD)
agent.move(FORWARD, 1)
const block = agent.inspect(AgentInspection.Block, DOWN)
if (block == WHEAT) {
    player.say("小麦だよ！")
}
```

```template
agent.
```

## 自動で収穫して植え直そう @showdialog

``||loops:for||`` のくりかえしを使って、エージェントに収穫と植え直しをしてもらおう！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-3/farm/cover.png)

## ステップ1

ピーターが、必要な数の種をエージェントに入れてくれたよ。

最初の作物を調べる前に、エージェントを前へ動かそう。

**前に1ブロック動かしてね！**

```spy
agent.move(FORWARD, 1)
```

## ステップ2

次は下のブロックを調べて、結果を変数に入れよう。

**`block` という変数を作り、エージェントが調べたブロックの値を入れよう。**

```spy
const block = agent.inspect(AgentInspection.Block, DOWN)
```

## ステップ3

変数に入れた値を ``||logic:if||`` で調べて、下のブロックに合った処理をしよう。

**``||logic:if||`` で、ブロックが `WHEAT` か調べよう。**

```spy
const block = agent.inspect(AgentInspection.Block, DOWN)
if(block == WHEAT){
    player.say("小麦だよ！")
}
```

## ステップ4

小麦なら、``||agent:agent.destroy()||`` で収穫し、``||agent:agent.place()||`` で種を植えよう。どちらも方向を指定してね。

```spy
const block = agent.inspect(AgentInspection.Block, DOWN)
if(block == WHEAT){
    agent.destroy(DOWN)
    agent.place(DOWN)
    player.say("小麦だよ！")
}
```

## ステップ5

``||logic:if||`` ができたら、``||logic:elif||`` を加えよう！

**ブロックが `AIR`（空気）のときに ``||agent:agent.place()||`` で種を植える ``||logic:elif||`` を加えよう。**

```spy
const block = agent.inspect(AgentInspection.Block, DOWN)
if(block == WHEAT){
    agent.destroy(DOWN)
    agent.place(DOWN)
    player.say("小麦だよ！")
}else if (block == AIR) {
    agent.place(DOWN)
    player.say("空気だよ！")
}
```

## ステップ6

できた処理を for でくりかえそう。毎回前に進むように、``||agent:agent.move()||`` も加えてね。

**``||loops:for||`` で、数が `0` から `8` になるまで9回くりかえそう。``||agent:agent.move()||`` で `FORWARD` に進むようにしてね。**

## 収穫を始めよう！

できたコードを動かそう。**笛でエージェントをダイヤモンドのブロックへ呼び戻して**、次の列も収穫してね。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
