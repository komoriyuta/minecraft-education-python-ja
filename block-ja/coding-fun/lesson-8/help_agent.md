### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @explicitHints 1


# 鉄を集めよう

## ステップ1
**下のブロックが鉄鉱石ではない間**、前へ進もう。前にブロックが **あれば、こわして** ね。鉄鉱石を見つけたら、**こわしてから集めよう**。

```ghost
player.onChat("4", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) != IRON_ORE) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
    player.say("鉄鉱石を見つけた！")
    agent.destroy(DOWN)
    agent.collectAll()
})
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.2.0
```
