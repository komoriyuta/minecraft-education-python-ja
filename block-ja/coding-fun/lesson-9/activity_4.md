### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# 探査車を直そう

## ステップ1
用意されたコードを直そう。**前のブロックが空気ではない間**、右へ動こう。前に **ラピスラズリブロック** を見つけたら、**右へ動き、左を向き、もう一度右へ動く** ようにしてね。最後に「こわれた場所を見つけた！」と表示し、**前にレッドストーンブロックを置こう**。



```template
player.onChat("repair", function () {
    while (agent.inspect(AgentInspection.Block, FORWARD) == AIR) {
        agent.move(RIGHT, 1)
        if (agent.inspect(AgentInspection.Block, FORWARD) == LAPIS_LAZULI_BLOCK) {
            agent.move(RIGHT, 1)
            agent.turn(RIGHT_TURN)
            agent.move(LEFT, 1)
        }
    }
    player.say("こわれた場所を見つけた！")
    agent.setItem(GRASS, 1, 1)
    agent.place(FORWARD)
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
